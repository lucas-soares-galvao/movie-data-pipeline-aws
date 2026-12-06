# scripts — Backfills Manuais

## O que é

Scripts Python de backfill sob demanda: cada um reprocessa dados históricos de uma etapa do pipeline. Nenhum invoca a Lambda API nem os jobs Glue ETL/Details/AGG — a coleta do TMDB e a transformação equivalente rodam **no próprio processo** (`backfill.yml` ou máquina local). O único recurso gerenciado ainda acionado como job é o Glue Data Quality (fire-and-forget), que depende do motor Spark e não pode ser internalizado. Todo script, exceto `backfill_data_quality.py`, roda a lógica do Glue AGG em processo ao final, e todos notificam por e-mail quando terminam com sucesso total.

## Por que existe

O pipeline agendado processa apenas dados novos. Para reprocessar histórico (campos novos, correção de schema, tradução, validação), estes scripts orquestram as chamadas de forma controlada, com checkpoint e retomada.

## Scripts

| Script | Função |
|---|---|
| `backfill_discover.py` | Popula as tabelas discover de 2000 até o ano atual. Reprocessamento total: limpa as páginas do ano no SOR antes de coletar. Não chama LLM e não aciona o Details. Dispara o Data Quality uma vez ao final |
| `backfill_referencias.py` | Atualiza `genre`, `configuration` e `watch_providers_ref` (sem depender de ano; `configuration` traduz via LLM). Dispara o Data Quality por tabela gravada |
| `backfill_enriquecimento.py` | Re-busca details e watch providers (também para popular colunas novas em registros já gravados), traduzindo via LLM. Reprocessamento total: re-busca também os IDs da partição que saíram do discover. Dispara o Data Quality uma vez ao final |
| `backfill_traducao.py` | Traduz overview, tagline e keywords pendentes via LLM, sem API do TMDB. Não retraduz o que já está traduzido |
| `backfill_changes.py` | Dispara sob demanda o mesmo modo changes do cron de domingo (janela fixa `[domingo passado, sábado de ontem]`, não configurável); útil quando o cron falha ou é pulado |
| `backfill_data_quality.py` | Aciona a validação de todas as tabelas. Único que **não** roda o AGG (não escreve dado novo) |
| `backfill_historico.py` | Encadeia `backfill_discover` e `backfill_enriquecimento` chamando o `main()` de cada um no mesmo processo, simulando o encadeamento `discover → detalhes` do pipeline. Não adiciona variáveis nem lógica; com `reprocessar_tudo` insere o estágio `poda`. Falha soft no `discover` impede o `enriquecimento` |

`backfill_shared.py` é o módulo compartilhado (variáveis obrigatórias, logging, retry por exit 75, checkpoint, notificação, AGG local). `summarize_llm_usage.py` não é um backfill: lê o log do workflow pela entrada padrão (sem aceitar caminho, por Sonar S8707) e escreve no step summary a soma do uso do LLM entre as tentativas — o contador de cada processo zera numa retomada, então o total do último subestimaria o gasto.

## Como executar

**Via GitHub Actions (recomendado):** *Actions → Backfill → Run workflow*, escolhendo o branch (`main` = prod, `develop` = dev), o `table_group` (`historico`, `referencias`, `changes`, `traducao`, `data_quality`) e, quando aplicável, os anos (ignorados em `referencias` e `changes`). O workflow autentica via OIDC e injeta as variáveis. `discover` e `detalhes_e_providers` não são `table_group`: só rodam como estágios do `historico`.

**Localmente:** com credenciais AWS configuradas, exporte as variáveis e rode `python scripts/<script>.py`. Requer Python 3.12+ e as dependências do projeto.

## Variáveis de ambiente

As variáveis de cada script estão na docstring dele; o que vale de forma geral:

- `BACKFILL_START_YEAR` (padrão 2000) / `BACKFILL_END_YEAR` (padrão: ano atual) — exceto `referencias` e `changes`.
- `TABLE_GROUP` e `S3_BUCKET_TEMP` (checkpoint) nos scripts que iteram por ano; `referencias`, `changes` e `historico` fixam o próprio grupo no código.
- Todo script exceto `data_quality` exige as variáveis do AGG local (`S3_BUCKET_SPEC`, `S3_PREFIX_SPEC`, `DB_UNIFIED`, `TABLE_DISCOVER_UNIFIED`, `ENVIRONMENT`).
- Os scripts que traduzem usam a chave do LLM do secret unificado (`FILMBOT_SECRET_ARN`, exposto pelo workflow com o mesmo valor de `TMDB_SECRET_ARN`).
- `SNS_TOPIC_ARN_BACKFILL_SUCCESS` é opcional (ver "Notificação de sucesso").

## Modos do workflow

O input `modo` (`normal | reprocessar_tudo | zerar_tentativas`) é exclusivo por construção:

- **`reprocessar_tudo`** (`BACKFILL_REPROCESS_ALL`; só `historico` e `referencias` — o passo `Validate mode` falha cedo nos demais, porque em `traducao` ele poderia sobrescrever traduções nativas): ignora o cache de tradução e retraduz tudo o que não é nativo pt-BR do TMDB, mantendo a tradução antiga se o LLM falhar. Com `historico`, refaz o discover, rebusca details/providers e retraduz. O checkpoint grava o modo e só é reaproveitado por um run do mesmo modo.
  - **Poda de órfãos** (estágio `poda`): remove de details e watch providers os ids que não estão no discover de **nenhum** ano, só nas partições do range (`prune_table_to_ids`; `year < 2000` e fora do range não são tocados). Só é seguro porque o discover acabou de ser recoletado com o SOR limpo e falha a unidade se alguma página falhar; a poda recusa conjunto de ids vazio.
  - **Verificação final** (`report_stale_processed_date`): ao fim do enriquecimento sem falhas, lista como `ERROR` os registros com `processed_date` anterior ao início do run (não rebuscados). Não altera o exit code.
- **`zerar_tentativas`** (`BACKFILL_RESET_ATTEMPTS`; só `traducao`): zera `*_translation_attempts` das linhas pendentes para retentá-las uma vez — para as que esgotaram o teto numa queda do LLM. Checkpoint próprio.

Títulos removidos do TMDB (HTTP 404) são apagados de details e watch providers; falhas transitórias e registros sem `year` preservam o dado anterior.

## Logs e segredos

O log do Actions só fica acessível depois que o job termina, então os scripts imprimem marcadores de andamento por unidade (`Etapa 1/3…`), o uso/custo do LLM por unidade e no total (com falhas por causa) e o balanço de traduções por coluna — o formato está em `shared_src.md` (`llm_metrics`).

O log do Actions de um repositório público é público, e a chave do TMDB viaja como parâmetro de query. As camadas de defesa (exceções sem a chave, máscara nos handlers, máscara por valor e `::add-mask::` no workflow) estão em `shared_src.md` (`secret_redaction`); o canário natural é o `404` de coleção do enriquecimento, que deve mostrar `api_key=***`.

## Retomada automática (token expirado)

Cada unidade concluída grava um checkpoint em `s3://{S3_BUCKET_TEMP}/tmdb/backfill_checkpoints/{TABLE_GROUP}.json`. Se a credencial AWS expirar (`ExpiredTokenException` do STS ou `ExpiredToken` do S3, ambos reconhecidos por `is_expired_token_error`), o script sai com **exit 75**; o workflow renova a credencial (nova sessão de 1 h por OIDC) e roda o script de novo, até 6 tentativas, e o script pula as unidades já feitas. Qualquer outro erro falha o job normalmente.

- **Unidade de checkpoint** (granularidade importa — ver `especialista-scripts-backfill`): ano+tipo nos scripts que iteram por ano; `content_type` em `changes`; `"{media_type}:{table_type}"` em `referencias` (6 unidades, porque cada tradução de `configuration` leva ~30 min e uma passada completa passa de 1 h: sem isso o loop refazia tudo e nunca concluía); nome do estágio (`discover`/`enriquecimento`) em `historico`. Em `changes` e `referencias` a chave de validação é uma data `YYYYMMDD`: vale entre retries no mesmo dia e é invalidada num run de outro dia.
- **Guarda de sessão** (`exit_if_session_budget_low`): o enriquecimento e a tradução saem com 75 antes de iniciar uma unidade se o tempo restante da sessão (`BACKFILL_SESSION_SECONDS`, menos 5 min de folga) for menor que a maior unidade já concluída — evita refazer uma unidade longa e o gasto de LLM. A primeira unidade de cada processo sempre roda, e sem a variável a guarda fica desligada.
- **Falhas soft:** o checkpoint só é apagado quando o backfill termina 100% sem falhas; sobrando falhas, o checkpoint fica e um novo disparo com o mesmo range reprocessa só o que faltou. O Data Quality também só é disparado sem falhas pendentes.

## Glue AGG em processo

O AGG agendado roda sábado e domingo (ver `glue_agg.md`); esperar até 6 dias após um backfill é indesejado, então cada script (exceto `data_quality`) executa `backfill_shared.trigger_agg_locally` uma vez, logo antes de limpar o checkpoint. É viável porque `app/glue_agg/src/utils.py` é Python puro (awswrangler + pandas), ao contrário do Data Quality. A chamada é síncrona; uma falha é logada como `ERROR` e **não** derruba um backfill que já terminou (o trigger agendado e o alarme SNS continuam cobrindo); token expirado propaga normalmente (exit 75). `discover` e `enriquecimento` aceitam `trigger_agg=False` para o `historico` rodar o AGG (uma query cara sobre o catálogo inteiro) uma única vez.

## Notificação de sucesso

Quando terminam com sucesso total, os scripts publicam no tópico SNS `backfill-success-notifications` (`infra/sns_topics.tf`) via `backfill_shared.notify_backfill_success`, chamada direta ao `boto3` — sem EventBridge, porque não há "Job State Change" para um processo Python fora do Glue. Fica no mesmo ponto em que o script considera o sucesso (depois do AGG e do `clear_checkpoint`, nunca antes de uma falha); `discover` e `enriquecimento` suprimem a notificação quando chamados pelo `historico`, que notifica uma única vez. O ARN é montado pelo workflow a partir do `ROLE_ARN`. Opcional e à prova de falha: ausente, só loga `WARNING`; falha ao publicar só loga `ERROR` — nunca custa um reprocessamento.

## Step summary

Depois do loop de retry, o workflow escreve no step summary do Actions o resumo do que o script fez, extraído do log. Isso importa porque `exit 0` **não** garante que toda unidade teve sucesso: `discover`, `enriquecimento`, `changes` e `historico` são soft-fail (logam `ERROR` por unidade e saem com 0), e `data_quality` é fire-and-forget ("submetido" não é "validado"). Qualquer linha `ERROR` — inclusive uma falha do AGG — aparece como "⚠️ Falhas parciais registradas", mesmo com o job verde.
