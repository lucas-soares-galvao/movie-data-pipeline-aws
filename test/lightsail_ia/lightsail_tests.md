# Testes — lightsail_ia

## O que é testado

O agente de recomendação (`agent.py`), a formatação determinística (`formatting.py`), os componentes HTML (`components.py`), o bootstrap e as chamadas Cognito/SNS (`infrastructure.py`) e as telas Streamlit (`app.py`, `forms.py`, `admin.py`, `profile.py`, `recommendation.py`, `cards.py`). Nenhum teste toca AWS, LLM ou rede: `boto3`, `litellm` e o Streamlit são mockados.

## Estrutura

```
test/lightsail_ia/
├── conftest.py               # variáveis de ambiente de teste e isolamento do cache
├── test_agent.py             # LLM, Athena, cache, validação SQL, transcrição
├── test_formatting.py        # funções puras de formatação do card
├── test_components.py        # HTML dos cards/grid/rodapés, loaders de CSS/JS, política de senha
├── test_infrastructure.py    # bootstrap, rate limiting e chamadas Cognito/SNS
├── test_forms.py             # telas de autenticação
├── test_admin.py             # painel administrativo
├── test_profile.py           # edição de nome/senha do próprio usuário
├── test_recommendation.py    # captura de preferência (texto/áudio) e busca assíncrona
├── test_cards.py             # exibição da grid de resultados
└── test_app.py               # entrypoint (`app.py`) via `AppTest`
```

## Setup (`conftest.py`)

- Define variáveis obrigatórias de teste com `setdefault` (chaves de LLM/transcrição, região, database/tabela SPEC, pool do Cognito, tópico SNS).
- **Força vazias** `FILMBOT_SECRET_ARN` e `CLOUDWATCH_LOG_GROUP`: `agent.py` chama `load_dotenv()`, que não sobrescreve variável já definida, e um `.env` de desenvolvimento preenchido fazia o `AppTest` instalar o handler real do CloudWatch, chamar o Secrets Manager e rebaixar o root logger para `ERROR`, quebrando os testes de log (`caplog`) de outras suítes só na máquina do desenvolvedor.
- Força credenciais AWS `"testing"` e remove `AWS_PROFILE`: uma chamada `boto3` sem mock falha em vez de usar chaves reais. O `test/conftest.py` raiz bloqueia conexões fora do loopback (`test/test_bloqueio_de_rede.py` cobre essa trava).
- Fixture `autouse` limpa o cache de WHERE entre testes.

## Notas de mock

- **`test_agent.py`:** `_setup_athena_mock` simula `start_query_execution` → polling → paginador; `_mock_litellm` devolve as duas respostas (Etapa 1 com tool call, Etapa 3 com os motivos) com `usage` mockado.
- **`test_forms.py` / `test_recommendation.py`:** `st.fragment(run_every=1)` não executa o corpo em modo bare, então é substituído por um decorator identidade; `st.rerun()` é no-op em modo bare, mas em produção aborta o script, então onde isso importa o teste usa `rerun_raises=True` (exceção sentinela). `st.text_input`/`st.button` devolvem valores fixos por `key`; os dicts `@st.cache_resource` de rate limit são limpos por fixture `autouse`. Em `test_recommendation.py` o `Future` vira `_FakeFuture` (sem threads reais) e `time.sleep` é mockado.
- **`test_admin.py`:** o componente `st.components.v2` é trocado por uma fábrica fake que expõe quais botões (`approve_<email>`/`revoke_<email>`) foram clicados; o `@st.dialog` é testado pela função original (`__wrapped__`).
- **`test_app.py`:** único uso de `streamlit.testing.v1.AppTest`, porque `app.py` executa tudo no nível de módulo. `render_admin_panel`/`render_profile_panel` precisam ser mockados: sem isso o app chama o Cognito real e, com credenciais ambiente configuradas, faz chamada de rede de verdade. `get_client_ip`/`load_filmbot_password`/`setup_cloudwatch_logging` **não** são mockados de propósito, porque o mecanismo de alias `src.*` do `conftest.py` global carrega `infrastructure` por outro caminho de import.

## Cobertura por área

### `test_agent.py`

| Área / classes | Comportamentos cobertos |
|---|---|
| `TestTool`, `TestValidateWhere` | Descrição da tool exposta ao LLM; bloqueio de SQL perigoso (DROP/DELETE/INSERT, subqueries) |
| `TestExtractHighlightedTerms` | Extração de gênero/provedor da WHERE por regex independentes (nenhum/um/vários, `NOT LIKE` ignorado, robustez do regex) |
| `TestSearchTitlesSpec` | Query montada (filtros de idioma, duração, temporadas, cartaz, plataforma, ano; **sem** filtro fixo de `vote_count`), pool = `limit * multiplicador` com teto, sorteio que preserva a ordem de popularidade, polling e estados terminais do Athena |
| `TestRecommend` | Fluxo das 3 etapas (2 chamadas ao LLM), repasse de `num_retries`/`timeout`/`max_tokens`/fallback de modelo, merge tolerante do motivo (id string, lista direta, JSON inválido), truncamento da sinopse no payload, destaques nas badges |
| `TestFiltroDeRelevanciaNoPasso3` | Só `relevant: False` literal descarta; todos descartados → `[]` + warning; prompts em pt-BR |
| `TestCacheWhere` | Chave normalizada, TTL, cache hit pula só a Etapa 1 e reproduz o destaque |
| `TestLogTokenUsage`, `TestLogStepLatency`, `TestRecommendLogaLatenciaPorPasso`, `TestLogsDeDiagnosticoDaBusca` | Logs de tokens, latência por etapa (3 em cache miss, 2 em hit) e diagnóstico WHERE × pool |
| `TestTranscribePreference`, `TestLoadApiKeys` | Whisper via litellm (modelo/idioma, sem fala, erro do provedor, sem API key, áudio acima do limite **sem** chamar a API); chave do secret × ambiente, campo opcional ausente → `None` |

### Demais arquivos

| Arquivo | Área / classes | Comportamentos cobertos |
|---|---|---|
| `test_formatting.py` | `TestFormat*`, `TestIsUpcoming`, `TestFormatRecord` | Tipo, gêneros, duração, data, **data adaptativa** (`DD/MM` até 90 dias, "Mês de Ano" além), "em breve", nota e o registro completo |
| `test_components.py` | `TestRenderCard*`, `TestRenderGrid`, `TestPrioritize`, `TestRenderProviderBadges`, `TestIcon` | Campos exibidos × ignorados no card, escape XSS, pôster com/sem fallback, badges de provedor (logo × texto) e reordenação por termo destacado |
| | `TestLoad*Script`, `TestLoadCssPorTela`, `TestRenderFeedback`, `TestValidatePassword`, rodapés | Injeção de CSS/JS por tela, caixa de mensagem padronizada, política de senha (Cognito + teto de 16), rodapés |
| `test_infrastructure.py` | Bootstrap, `TestGetClientIp`, `TestEventsInWindow`, `TestSecondsUntilAvailable` | Só os ramos de saída antecipada (o ramo que chama AWS não tem teste); janela deslizante de rate limit |
| | Classes de Cognito/SNS (`TestSignUp` … `TestNotifyUserRevoked`) | Chamada exata à API (`assert_called_once_with`), tratamento de erro, `TestAdminTableSortKey` (pendentes no topo, último acesso decrescente) e notificações por e-mail com falha não-propagante |
| `test_forms.py` | Funções puras (`TestValidate*`, `TestSignupErrorMessage`…) | Validação client-side e tradução de códigos de erro do Cognito |
| | `TestStartSignupResume`, `TestRender*` | Retomada de cadastro (`ok`/`not_pending`/`resend_failed`), dispatch de views, lockout de código e login, cooldown de reenvio via fragment, falhas não-propagantes de `record_*`, escape XSS do e-mail |
| `test_admin.py` | Funções puras (`TestStatusLabel`, `TestRevokeKind`…), `TestBuildTable*` | Rótulos e regras por status, montagem de linhas/HTML da tabela |
| | `TestRenderUsersTable`, `TestRenderConfirmDialog`, `TestRenderAdminPanel` | Clique → ação pendente, modal (Aprovar/Reprovar/Revogar × notificar), feedback único, dispatch entre as 3 seções |
| `test_profile.py` | `TestValidateNewPassword`, `TestRenderProfileTab`, `TestRenderPasswordTab` | Validação local, nome vazio/igual (no-op), troca de senha com reautenticação e bloqueio após 3 senhas erradas, barra de navegação |
| `test_recommendation.py` | Áudio, transcrição, busca | Captura/confirmação/descarte do áudio, polling da transcrição (vazia, truncada, longa, erro), botão "Recomendar" (limite de consultas, preferência vazia), busca em andamento/cancelada/concluída |
| `test_cards.py` | `TestRenderCards` | Exibição da grid a partir de `session_state` |
| `test_app.py` | Gate, dispatch, navegação | Sem login só aparece o formulário; usuário comum × admin veem o painel certo; barra de navegação |

## Como executar

```bash
pytest test/lightsail_ia/ -v
pytest test/lightsail_ia/ --cov=app/lightsail_ia --cov-report=term-missing
```

## Cobertura mínima

**100%**, via `--cov-fail-under=100` no `test.yml`. Nenhum módulo de `app/lightsail_ia/` está fora do gate: os casos mais difíceis de cada categoria (componente Shadow DOM e `@st.dialog` do admin, `@st.fragment(run_every=1)` aninhados, `st.rerun()` em todo ramo de `recommendation.py`, `app.py` via `AppTest`) têm teste automatizado. Para ver a interface de verdade: `cd app/lightsail_ia && streamlit run app.py`.
