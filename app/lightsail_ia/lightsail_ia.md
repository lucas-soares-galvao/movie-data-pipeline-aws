# lightsail_ia — Aplicativo de Recomendações (FilmBot)

## O que é

O FilmBot é uma interface web em Streamlit, hospedada numa instância AWS Lightsail. O usuário descreve em linguagem natural o que quer assistir; um agente de IA converte o pedido em SQL, consulta a tabela unificada da camada SPEC via Athena e devolve recomendações com pôster, sinopse, avaliação e onde assistir. O acesso é multiusuário: cadastro, aprovação manual por um admin e login com e-mail/senha (Cognito User Pool).

## Por que existe

Permite consumir os dados do pipeline sem escrever SQL. O agente faz a ponte entre o pedido em linguagem natural e a base estruturada.

## Como funciona

Três etapas encadeadas, mais uma etapa determinística de formatação entre a 2 e a 3.

### Etapa 1 — WHERE via LLM (Function Calling, com cache)

O LLM recebe o texto do usuário e o schema da tabela SPEC e, via *Function Calling*, devolve a cláusula WHERE e o `limit`:

```json
{ "where_clause": "media_type = 'movie' AND original_language = 'ko' AND lower(genre_names) LIKE '%terror%' AND vote_average >= 7.0", "limit": 8 }
```

WHERE livre evita mapear no código cada pergunta possível (idioma, duração, país, plataforma, elenco, diretor, em cartaz…).

- **Quantidade:** teto de 15; a descrição da tool orienta 6-9 por padrão (`_DEFAULT_RECOMMENDATION_COUNT = 9` se o LLM omitir). Motivo: a Etapa 3 gera um texto por título, geração é sequencial e é a parte mais lenta — menos títulos por padrão corta quase pela metade essa latência.
- **Schema em pt-BR:** `title_status`, `language_name`, `origin_country_name`, `production_countries`, `spoken_languages` e `collection_name` vêm em português da SPEC (fallback para o original quando não há tradução). O `_SYSTEM_PROMPT` exemplifica os valores em português — exemplo em inglês induzia filtros que nunca casam. Só `title_status` usa `=` (valores fixos do `CASE`); país/idioma usam `lower() + LIKE` ou códigos ISO, porque a tradução varia entre linhas.
- **Piso de nota:** o prompt inclui `vote_average >= 6.0` por padrão, **exceto** para lançamentos futuros (título não lançado não acumulou voto e seria excluído).
- **Destaque nas badges:** `_extract_highlighted_terms()` extrai da própria `where_clause` os valores de `genre_names`/`streaming_providers` (ignora `NOT LIKE`), sem chamada extra de LLM; `components.py::_prioritize()` os coloca primeiro no card.
- **Cache:** WHERE em memória, chave SHA-256 da preferência normalizada, TTL de 1 h (os dados SPEC são semanais), limpo ao reiniciar o processo. Só a WHERE é cacheada — os títulos e motivos não.
- **Degradação graciosa:** argumentos de tool call malformados (`JSONDecodeError`) ou LLM que não chama a tool viram "nenhum filtro" (`recommend()` retorna `[]`, a UI mostra "não encontramos nada"), com `logger.warning` para diagnóstico; a resposta malformada não é cacheada. Resultado vazio do Athena **não** é logado — é "não encontrou" legítimo.

### Etapa 2 — Consulta ao Athena

`_validate_where()` bloqueia SQL perigoso (DROP, DELETE, INSERT, subqueries) e a query roda em `tb_tmdb_discover_unified_{env}` (SPEC). Não há filtro fixo de `vote_count`: a relevância vem de `ORDER BY popularity DESC` e do sorteio abaixo, o que inclui de graça títulos futuros ("Em breve"). O LLM ainda pode usar `vote_count` na WHERE quando o pedido pedir títulos consagrados.

**Pool + sorteio:** a query busca `min(limit * 3, 30)` candidatos por popularidade e `search_titles_spec()` sorteia `limit` deles, preservando a ordem de popularidade. Sem isso, a mesma pergunta sempre devolveria o mesmo top-N (a ordenação fixa, não só o cache, causava a repetição). Os valores são conservadores de propósito: a instância de produção tem 1 GB de RAM (`micro_3_0`) e cada linha extra aumenta o payload do boto3 por busca.

### Etapa 2.5 — Formatação determinística (`formatting.py`)

`format_record()` converte cada linha bruta em campos prontos para o card, sem LLM: tipo/ano/gêneros/duração por extenso, pôster/backdrop, provedores de streaming e aluguel com logos (**posicionalmente alinhados** a `streaming_providers`), ficha técnica (elenco, diretor, roteiristas, compositor, produtores, fotografia, montagem), classificação, trailer, e os estados de cinema (`in_theaters`/`theater_end_date`, `next_episode_*`, `upcoming_date`).

- **Data adaptativa** (`_format_adaptive_date()`): `DD/MM` até 90 dias de hoje, "Mês de Ano" além disso — o dia exato só é confiável perto da data; datas distantes costumam ter só mês/ano confirmado no TMDB.
- **`upcoming_date`** só existe para data estritamente futura; prioriza `theatrical_release_date_br` (estreia teatral BR) e cai para `air_date`.
- `title_status`, `tagline`, `collection` e `networks` ficam no registro mas **não são renderizados** no card (status "Lançado/Encerrada" só confirmava o óbvio).

### Etapa 3 — Motivo e filtro de relevância (LLM)

O LLM recebe só os campos que justificam a recomendação (id, título, sinopse truncada a 400 caracteres, gêneros, ano, nota, diretor, elenco, streaming, classificação, keywords) e devolve JSON `{"titles": [{id, reason, relevant}]}`, mesclado por índice ao registro formatado. O merge é tolerante (id int/string, lista direta ou objeto) e degrada para `reason=""` — uma falha aqui nunca derruba a recomendação; os caminhos silenciosos (conteúdo vazio, JSON inválido/truncado, `reason` faltando) são logados com `finish_reason` e `model_used`.

**`relevant`:** a query só filtra por WHERE e popularidade, então um WHERE frouxo traria títulos sem relação com o pedido. O LLM marca `relevant=false` só para incompatibilidade clara e `_drop_irrelevant` descarta apenas o `False` literal (ausente/`null`/string mantém o título). Consequência: o número de cards pode ser menor que `limit`; se todos forem descartados, `recommend()` retorna `[]` e loga warning — sinal de WHERE ruim na Etapa 1.

Esta etapa roda em toda busca, mesmo com cache hit na Etapa 1: os títulos reais só existem após o Athena.

### Confiabilidade das chamadas LLM

As duas chamadas `litellm.completion()` (Etapas 1 e 3) usam:

- `num_retries=3`, adicionado após indisponibilidade real do provedor — não remover para ganhar latência.
- **OpenRouter** (`LLM_MODEL`, prefixo `openrouter/`) com `LLM_FALLBACK_MODELS` via `extra_body={"models": [...]}`: se o modelo principal falhar, o OpenRouter troca de modelo na mesma requisição. Complementa `num_retries` (um protege a rede, o outro o modelo fora do ar).
- `reasoning` desabilitado (`extra_body`): reasoning tokens são cobrados e, num incidente real, consumiram o `max_tokens` e cortaram o JSON da Etapa 3 (`finish_reason="length"`), zerando os motivos.
- `timeout` explícito (Etapa 1 = 60 s, Etapa 3 = 90 s) e `max_tokens` explícito (300 / 3000): rede de segurança contra travamento (o padrão do litellm é 600 s), generosos para não abortar respostas normais lentas.
- Latência por etapa logada (`_log_step_latency`: `step1_where`, `step2_athena`, `step3_reasons`) para validar mudanças com dado real.

### Entrada alternativa — Áudio (Whisper via litellm)

O usuário pode gravar o pedido pelo `st.audio_input`; `transcribe_preference()` (`agent.py`) transcreve com Whisper via litellm (`TRANSCRIPTION_MODEL`, padrão Groq Whisper Large v3 Turbo, `language="pt"`) e preenche o `st.text_area`, que continua editável antes de "Recomendar".

- **Confirmação automática:** o `st.audio_input` não permite cancelar uma gravação em andamento. Por isso existe uma etapa intermediária escondida via CSS ("Usar gravação"/"Cancelar") que `audio_cancel_recording.js` confirma sozinha, ou cancela se o ícone ✕ de descarte tiver sido acionado. `audio_widget_seq` troca a `key` do widget para esvaziá-lo.
- **Limite de duração:** `audio_timer.js` para a gravação ao atingir `_MAX_AUDIO_SECONDS` (hook não documentado do widget) e **Python revalida** a duração do WAV (`_audio_duration_seconds()`) antes de transcrever; `transcribe_preference()` valida de novo como segunda camada.
- **Limites:** 30 transcrições/hora por IP (histórico independente do de recomendações; Whisper é bem mais barato que LLM+Athena); transcrição truncada a 150 caracteres (`_MAX_PREFERENCE_CHARS`, o mesmo `max_chars` do `text_area`).
- **Degradação graciosa:** qualquer falha (provedor fora, sem API key, sem fala, áudio longo) nunca bloqueia o campo de texto. A transcrição roda em `ThreadPoolExecutor` + polling, com chaves de `session_state` próprias.
- **AWS Transcribe foi avaliado e descartado:** jobs batch levam 15-60+ s mesmo para áudios curtos, contra ~1-3 s do Whisper via Groq.

## Autenticação e administração (Cognito User Pool)

Todo o estado de usuário (identidade, senha, aprovação, grupo `admins`) mora no Cognito — não há tabela própria — e sobrevive ao ciclo de destruição/recriação da instância Lightsail. Recursos em `infra/lightsail_ia.tf`: user pool, app client **sem client secret** (todas as chamadas partem do backend via boto3) e o grupo `admins`. As telas (login, cadastro, esqueci a senha, perfil, admin) alternam dentro do mesmo `app.py` via `session_state` (`auth_view`/`current_view`), **nunca** multipage nativo — que vazaria a existência das telas de admin/perfil para quem ainda não logou.

- **Login** (`forms.py`): `infrastructure.authenticate()` (`AdminInitiateAuth`). Retorna `"pending"` tanto para e-mail não confirmado quanto para conta aguardando aprovação — a tela não distingue. O rate limit de tentativas é **por IP, não por conta** (as *Advanced Security Features* do Cognito são pagas e não foram adotadas).
- **Cadastro:** `SignUp` (a conta nasce `Enabled`) → o próprio Cognito envia o código (`auto_verified_attributes = ["email"]`) → `ConfirmSignUp` → **só então** `AdminDisableUser` e `notify_new_signup()` (SNS `filmbot_new_signup`) → tela de sucesso. Dois estados pendentes: *aguardando confirmar e-mail* (`UNCONFIRMED`; o Cognito já bloqueia login) e *aguardando aprovação* (`CONFIRMED`+`Disabled`). Desabilitar antes do `ConfirmSignUp` quebra a confirmação: o Cognito rejeita qualquer código, inclusive o certo, com `CodeMismatchException` numa conta `Disabled`.
- **Retomar cadastro abandonado:** link "perdi o código" (só e-mail) ou reenvio acidental do formulário (`UsernameExistsException`) caem em `_start_signup_resume()`, que reenvia o código se o usuário estiver `UNCONFIRMED` (respeitando o cooldown de 60 s). Nome e senha só são pedidos **depois** do código validado (`apply_resumed_signup()`): gravar a senha antes seria brecha de *account takeover* — qualquer pessoa que saiba o e-mail alheio pode disparar o reenvio, e a vítima ativaria a conta com a senha do atacante ao confirmar o código real. Isso só é possível porque `ConfirmSignUp` não exige senha, ao contrário de `ConfirmForgotPassword`.
- **Esqueci a senha:** e-mail → `user_exists()` → `ForgotPassword` (o código sai pelo Gmail via `CustomEmailSender`, ver `lambda_cognito_email_sender.md`) → código + nova senha numa única tela (`ConfirmForgotPassword` exige a senha no mesmo request) → tela de sucesso própria (uma mensagem injetada no login some no primeiro rerun). **Trade-off consciente:** `user_exists()` revela se o e-mail tem cadastro (*user enumeration*), decisão de UX explícita, consistente com o cadastro, que já revela `UsernameExistsException`; por isso "Enviar código" e "Reenviar" compartilham um rate limit de 60 s por IP, já que `ListUsers` não tem a cota nativa que protege `ForgotPassword`. Três `CodeMismatchException` em 60 s bloqueiam o botão.
- **Painel admin** (`admin.py`, só para membros de `admins`): tabela de usuários com Aprovar/Reprovar/Revogar, mais as seções "Perfil" e "Senha" do próprio admin. A tabela é um componente `st.components.v2` (`<table>` real em Shadow DOM, `admin_table.css/js`) — `st.dataframe` foi descartado porque o cabeçalho em canvas só segue `prefers-color-scheme`, nunca o tema do app, e `st.columns` por linha alinhava cabeçalho e linhas só por repetir os pesos. Ordenação (`admin_table_sort_key`, usada com `reverse=True`): pendentes no topo, depois ativos, depois não confirmados; dentro do grupo, último acesso mais recente.
  - **Estados:** `Novo` (`CONFIRMED`+`Disabled`) → Aprovar (`AdminEnableUser`) ou Reprovar; `Ativo` → Revogar; `Inativo` (`UNCONFIRMED`) → só Revogar (habilitar não destravaria o login). Reprovar e Revogar fazem `AdminDeleteUser` (sem histórico, decisão do projeto). Ação via modal de confirmação (`st.dialog`) com checkbox "Notificar por e-mail": marcado por padrão só em Aprovar; nos demais vem desmarcado, porque a instância é pública e notificar por padrão sinalizaria a estranhos que o e-mail existe.
  - **Colunas:** "Cadastrado em" = `UserCreateDate`; "Atualizado em" = atributo custom `custom:password_updated_at` (o `UserLastModifiedDate` nativo muda a cada login e ficaria igual a "Último acesso"); "Último acesso" = `custom:last_login`, gravado por `record_login()` com falha tolerada. Atributos custom não podem ser removidos do schema depois de criados.
  - **Limitação aceita:** conta ativa desabilitada manualmente fora do app aparece como `Novo`.
- **Meu Perfil** (`profile.py`, só não-admins; o admin edita nome/senha nas seções do próprio painel, que reaproveitam as mesmas funções públicas): nome editável, **e-mail somente leitura** por decisão (o Cognito só confirma o valor *novo* de um atributo; trocar e-mail exigiria OTP próprio + SES). `change_password()` reautentica com a senha atual e define a nova via `AdminSetUserPassword` (`Permanent=True`) — a única action desta feature que exige permissão IAM nova; 3 senhas atuais erradas em 60 s bloqueiam o botão.
- **Bootstrap do primeiro admin:** ninguém aprova o primeiro admin pela tela. Após o cadastro normal, promover uma única vez pela CLI:
  ```bash
  aws cognito-idp admin-confirm-sign-up --user-pool-id <COGNITO_USER_POOL_ID> --username <email>
  aws cognito-idp admin-update-user-attributes --user-pool-id <COGNITO_USER_POOL_ID> --username <email> --user-attributes Name=email_verified,Value=true
  aws cognito-idp admin-add-user-to-group --user-pool-id <COGNITO_USER_POOL_ID> --username <email> --group-name admins
  ```
- **E-mail de aprovação:** `notify_user_approved/rejected/revoked` enviam via SMTP de uma conta Gmail dedicada (senha de app), **não SES** — evita a verificação de identidade e o *production access* do SES. Credenciais vêm do `FILMBOT_SECRET_ARN` (fallback `GMAIL_*` no dev local). Fire-and-forget: falha só é logada, a ação no Cognito já aconteceu; o retorno `bool` alimenta o feedback exibido ao admin.
- **Nome na saudação:** o login grava `user_name`/`user_email`/`is_admin` em `session_state` (uma única chamada ao Cognito); "Meu Perfil" atualiza `user_name` ao salvar. O primeiro nome é sempre `nome_completo.split()[0]`.
- **Padrão de rate limit** (reutilizado em login, reenvio, código incorreto, senha atual e áudio): histórico por IP em dict de módulo + `events_in_window`/`seconds_until_available` de `infrastructure.py`, com cronômetro (`load_countdown_script`) ou `@st.fragment(run_every=1)` quando o botão precisa reabilitar sozinho.

## Interface e CSS

`app.py` só orquestra: bootstrap (`infrastructure.py`), login (`forms.py`, que usa `st.stop()` se não autenticado), cabeçalho ("Meu Perfil" ou "Painel Admin", nunca os dois), e então `recommendation.py` (formulário + busca assíncrona) e `cards.py` (resultados), ou `admin.py`/`profile.py` conforme `current_view`. `recommendation.py` escreve `titles`/`search_error`/`search_completed` em `session_state` e `cards.py` só lê — sem import entre os dois. `validate_password()` mora em `components.py` porque cadastro, esqueci senha e perfil usam a mesma política (a do Cognito mais um teto de 16 caracteres do app).

- **CSS dividido por tela:** `theme.css` (tokens), `base.css` (compartilhado por 2+ telas), `forms.css`, `app.css`, `recommendation.css`, `cards.css`, `admin.css`, `admin_table.css`, `profile.css`. `load_*_css()` injeta `theme.css` e `base.css` antes do CSS da tela: duas regras de botão têm especificidade empatada e dependem dessa ordem.
- **Tema claro/escuro em 3 níveis** (o último vence): escuro por padrão → `prefers-color-scheme` → botão sol/lua (`theme_toggle.js`, `localStorage` + `data-theme` em `<html>`, 100% client-side, sem `st.rerun()`). Todos os componentes consomem tokens `var()` de `theme.css`; só os acentos de validação são iguais nos dois temas.
- **Elementos nativos fora do alcance do tema** seguem o `prefers-color-scheme` do navegador (`.streamlit/config.toml` não fixa `[theme]`): `base.css` cobre placeholder e autofill, e esconde o header nativo do Streamlit, cujo z-index cobria o botão de tema.
- **Frágil por natureza:** o CSS/JS usa `data-testid`s internos e não documentados do Streamlit (`stTextAreaRootElement`, `stAudioInputWaveformTimeCode`…), por isso `streamlit` é **pinado** em `requirements.txt`; revisar o CSS/JS a cada upgrade.
- **Armadilha de JS vs. Python:** `contador_caracteres.js` roda um `setInterval` que sobrescreve `disabled` do botão "Recomendar"; por isso o botão é **removido do DOM** durante a busca (só "Cancelar" aparece), em vez de desabilitado.
- **Campo de e-mail do Perfil** é um `<div>` somente leitura (`.readonly-field`), não um `st.text_input(disabled=True)`: o estilo `:disabled`+autofill varia entre navegadores e resistiu a várias correções de CSS.
- **Layout:** `profile-shell` e `admin-shell` compartilham a mesma largura (640 px) para a barra de navegação não "pular" ao trocar de seção; a tabela de usuários rola horizontalmente em vez de alargar a caixa. A barra de seções usa `st.button` + ícone (Lucide) em colunas irmãs, com o destaque do item ativo em CSS via `:has()` — o label do `st.button` não renderiza SVG. Colunas lado a lado colapsam no mobile pelo comportamento nativo de `st.columns`.

## Entradas e saídas

| Entrada | Saída |
|---|---|
| Texto (≤150 caracteres) ou áudio com a preferência do usuário | Lista de cards (título, pôster, nota, onde assistir, motivo) ou mensagem "nada encontrado" |
| Tabela `tb_tmdb_discover_unified_{env}` (Athena, camada SPEC) | — |
| Segredos do `FILMBOT_SECRET_ARN` (chave de LLM, credenciais Gmail) e variáveis `LLM_MODEL`, `LLM_FALLBACK_MODELS`, `TRANSCRIPTION_MODEL` | — |
| Cognito User Pool e tópico SNS `filmbot_new_signup` | Estado de usuário e aviso de novo cadastro |

## Funções principais

| Arquivo | Responsabilidade |
|---|---|
| `agent.py` | `recommend()` (Etapas 1-3), `search_titles_spec()`, `_validate_where()`, `transcribe_preference()` |
| `formatting.py` | `format_record()` — registro bruto → campos do card, sem LLM |
| `recommendation.py` / `cards.py` | Formulário, áudio e busca assíncrona / renderização dos cards |
| `forms.py` | Login, cadastro, retomada de cadastro, esqueci a senha |
| `admin.py` / `profile.py` | Painel de usuários e seções "Perfil"/"Senha" (as de `profile.py` são públicas porque `admin.py` as reaproveita) |
| `infrastructure.py` | Bootstrap (Secrets Manager, logging CloudWatch), chamadas Cognito/SNS/Gmail, utilitários de rate limit |
| `components.py` | Helpers de UI compartilhados (ícones, `validate_password()`, injeção de CSS/JS) |

## Tecnologias

Streamlit (versão pinada), litellm + OpenRouter (LLM) e Groq Whisper (transcrição), AWS Athena, Cognito, SNS, Secrets Manager e CloudWatch (via `boto3`/`watchtower`), Gmail SMTP para e-mails transacionais, Caddy como proxy HTTPS. O `litellm` também é pinado (regressão upstream da 1.97.0 em Python 3.10/3.11 — ver comentário em `requirements.txt`).
