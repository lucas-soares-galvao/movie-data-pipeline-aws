# Testes — lambda_api

## O que é testado

`lambda_handler` (`app/lambda_api/main.py`) e as funções de `app/lambda_api/src/utils.py` (coleta do TMDB e gravação no S3). Todas as dependências externas (AWS, TMDB, S3) são mockadas.

## Estrutura

```
test/lambda_api/
├── conftest.py               # sem fixtures
├── requirements_tests.txt
├── test_main.py              # lambda_handler
└── test_utils.py             # funções de coleta e gravação
```

Os testes de `shared_utils.api_client` e `shared_utils.triggers` ficam em `test/shared_src/`.

## Setup

- `TMDB_SECRET_ARN`, `GLUE_ETL_JOB_NAME`, `GLUE_DETAILS_JOB_NAME`, `S3_BUCKET_SOR` e `S3_BUCKET_TEMP` são definidas com `os.environ.setdefault()` no início de `test_main.py`, antes do import de `main.py`.
- **`_run(evento, year=None)`** (`test_main.py`) aplica os `patch()` comuns a quase todos os testes e devolve o resultado do handler com os mocks (`mock_trigger`, `mock_discover`, `mock_genre`, `mock_config`, `mock_watch_ref`, `mock_now_playing`, `mock_changes`, `mock_dt`, `mock_boto3`).
- `TestOnlyRotationRefresh` usa o próprio `_run_rotation()`, porque esse modo chama `boto3.client("ssm")`, fora dos mocks de `_run()`.

## Cobertura por área — `test_main.py`

| Classe | Comportamentos cobertos |
|---|---|
| `TestLambdaHandler` | Comportamento base: status 200, `content_type` movie/tv, referências + discover do ano e disparo do Glue ETL por tabela |
| `TestOnlyDiscover`, `TestOnlyAnnualTables`, `TestApenasAnoAnterior`, `TestApenasAnoFuturo` | Matriz **flag × etapa**: `only_weekly_tables` e `only_annual_tables` pulam as referências; `only_monthly_tables` coleta as referências, roda o discover só de `current_year - 1` e não coleta `now_playing`; `only_future_year_tables` roda só `current_year + 1`, sem referências nem `now_playing` |
| `TestNowPlaying` | Coleta e disparo do ETL com `table_type="now_playing"` só para filmes, com a tabela presente no evento e fora do modo mensal |
| `TestOnlyChangesTables` | Sai antes de referência e discover; chama `collect_changes_data` com o `content_type`; aciona o Glue Details **uma vez**, com `CHANGES_S3_PATH`, `MEDIA_TYPE` e `DATABASE`, **sem** `YEAR`/`END_YEAR` |
| `TestOnlyRotationRefresh` | O ponteiro do SSM avança 1 ano; reinicia em 2000 ao passar de `current_year - 3`, **recalculado a cada execução**; parâmetro SSM por `content_type`; aciona o Details uma vez |
| `TestCollectReferenceTables` | `HTTPError` em `watch_providers_ref` é logado e engolido: genre e configuration já foram acionados e o Glue de `watch_providers_ref` não |

## Cobertura por área — `test_utils.py`

| Classe | Comportamentos cobertos |
|---|---|
| `TestFetchTmdbData`, `TestFetchTmdbReference`, `TestSaveToS3` | Endpoint e parâmetros; chave e conteúdo gravados no S3 |
| `TestCollect{Genre,Configuration,WatchProvidersRef}Data` | Endpoint certo por tipo; `watch_region=BR`; campos extraídos do provider (`display_priority_br` e `logo_path` ausentes viram `None`); chaves de S3 |
| `TestCollectDiscoverData`, `TestCollectNowPlayingData` | Paginação até `total_pages`; chave `tmdb/discover/{tipo}/ano={ano}/pagina_NNN.json`; só `results` é salvo; página com `HTTPError` é pulada e contada (o retorno é a quantidade de páginas que falharam, base do checagem de discover completo do backfill); `RuntimeError` se **todas** falham, sem gravar; `now_playing` enriquece com `theater_start_date`/`theater_end_date` |
| `TestFetchChangedIds`, `TestCollectChangesData` | Endpoint movie/tv; janela de datas; paginação com dedup de IDs, `max_pages` e página com erro ignorada; resultado sem `id` descartado; payload (`content_type`, `ids`, janela) gravado em `tmdb/changes/{content_type}/{data}.json` e a chave devolvida |

## Como executar

```bash
pytest test/lambda_api/ -v
pytest test/lambda_api/ --cov=app/lambda_api --cov-report=term-missing
```

## Cobertura mínima

**100%**, via `--cov-fail-under=100` no `test.yml`.
