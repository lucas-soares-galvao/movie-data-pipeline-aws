# Testes — scripts (backfill)

## O que é testado

Os 7 scripts de backfill de `scripts/` (`backfill_discover`, `backfill_referencias`, `backfill_enriquecimento`, `backfill_data_quality`, `backfill_traducao`, `backfill_changes`, `backfill_historico`), o módulo compartilhado `backfill_shared.py` e o auxiliar `summarize_llm_usage.py`, acionados pelo `backfill.yml`. São testes unitários com pytest; `boto3`, `awswrangler`, `litellm` e a coleta do TMDB são mockados.

O foco é o **contrato**: os argumentos enviados a cada serviço (Glue Data Quality) ou às funções internas executadas em processo (coleta TMDB, transformação equivalente ao Glue ETL/Details, AGG local). Mesmo assim, a cobertura dos scripts **entra no gate de 100%** (`pytest --cov=app --cov=scripts`).

### Bugs reais que motivaram a suíte

- **Chaves de payload que ninguém lia:** quando `backfill_discover.py` e `backfill_referencias.py` ainda montavam payload de Lambda, enviavam `only_discover` e `skip_discover`, chaves que `lambda_api/main.py` nunca leu. Uma chave de dict inexistente não gera erro: só se perceberia lendo os logs de horas contra prod. (Hoje nenhum script invoca a Lambda.)
- **Token expirado sem rastro:** `backfill_enriquecimento.py::_start_glue_job` chamava `start_job_run` sem o wrapper de log/re-raise de token expirado e derrubou um backfill de produção sem registrar o progresso. `test_expired_token_no_start_job_run_loga_e_repropaga` trava a regressão (o checkpoint e a retomada têm suíte própria).
- **Dois códigos de credencial expirada:** `is_expired_token_error()` só reconhecia `ExpiredTokenException` (STS), mas o que derrubou um backfill de tradução foi `ExpiredToken` do S3 (`ListObjectsV2` via `wr.s3.read_parquet`). Os testes de token expirado em toda a pasta são **parametrizados sobre os dois códigos**.

## Estrutura

```
test/scripts/
├── conftest.py                       # `scripts/` já está no pythonpath (pytest.ini)
├── requirements_tests.txt            # boto3, awswrangler, pandas, litellm
├── test_backfill_{discover,referencias,enriquecimento,data_quality,traducao,changes,historico}.py
├── test_backfill_shared.py
└── test_summarize_llm_usage.py
```

Os módulos são importados direto pelo nome (`import backfill_discover`), sem pacote.

## Contrato comum a todos os scripts

Cada `test_backfill_*.py` repete as mesmas classes, que cobrem o mesmo contrato:

| Classe | Contrato verificado |
|---|---|
| `TestLoopPrincipal` | Itera pelas unidades (ano+tipo, tabela, `content_type` ou estágio) e chama as funções de coleta/transformação com os argumentos certos |
| `TestErros` | Falha soft: loga `ERROR` por unidade e segue; token expirado (os dois códigos) sai com **exit 75**; outro erro propaga |
| `TestCheckpoint` | Pula unidades já feitas, só grava a unidade depois de concluída, ignora checkpoint de outro range/modo/dia, só limpa sem falhas |
| `TestDataQualityFinal` / `TestDataQuality` | O Data Quality é disparado **uma vez ao final**, e só quando não há falhas pendentes (`backfill_referencias`: uma vez por tabela gravada) |
| `TestGlueAgg` | `trigger_agg_locally` roda **uma única vez**, só sem falhas e com `trigger_agg=True`, antes de `clear_checkpoint`. O `historico` o roda uma vez (os estágios internos passam `trigger_agg=False`), evitando 2 execuções da query cara. `backfill_data_quality` não o chama |
| `TestNotificacaoSucesso` | Notifica só no ponto de "sucesso total" (nunca antes de falha/return antecipado) e suprimida nos estágios internos do `historico` |

Mock: `collect_*`, `read_from_sor`, `write_parquet_to_sot`, `trigger_glue_job`, `get_api_secret` e `trigger_agg_locally` são mockados nos scripts (não mais um cliente de Lambda). `test_backfill_referencias.py` usa o context manager `_patched_main`, que mocka também `load/save/clear_checkpoint` e captura `save_checkpoint` com instantâneos do conjunto (o mesmo `set` é mutado, então `call_args_list` mostraria só o estado final).

## Exceções por script

| Arquivo | O que é específico |
|---|---|
| `test_backfill_discover.py` | `TestPipelineDiscover`; `TestLimpezaSor`: o reprocessamento total apaga as páginas antigas do ano no SOR antes de coletar; unidade incompleta (página falhou) não grava o SOT nem entra no checkpoint |
| `test_backfill_referencias.py` | Checkpoint por `"{media_type}:{table_type}"` (6 unidades), motivado por um livelock real: uma passada completa passa de 1 h e, sem checkpoint, a credencial expirava antes de `tv:configuration` terminar; `TestRetraducaoForcada` (`BACKFILL_REPROCESS_ALL` ignora o cache de `name_pt`) |
| `test_backfill_enriquecimento.py` | `TestStartGlueJob`/`TestWaitForJob` (envio e espera do job de Data Quality) |
| `test_backfill_data_quality.py` | `TestTriggerDqJob`; não tem `TestGlueAgg` |
| `test_backfill_traducao.py` | `TestAdicionarTraducoes{Pt,TaglinePt,KeywordsPt}`: detecção do idioma da fonte e do **resultado**, cópia direta quando a fonte já é `pt`, teto de tentativas, `original_language` fora do critério; `TestOrigemDaTraducao` (`*_pt_source` = `llm` ou `tmdb`); `TestZerarTentativas` (só linhas pendentes voltam a 0 tentativas); `detect_fn` é sempre fixado para não chamar a rede |
| `test_backfill_changes.py` | Checkpoint por `content_type`, com chave de validação por data `YYYYMMDD` |
| `test_backfill_historico.py` | Mocka os dois scripts encadeados e testa só a orquestração: ordem, `TABLE_GROUP` definido antes de cada estágio, interrupção quando um estágio falha, `TestPodaDeOrfaos` (`reprocessar_tudo`) e checkpoint de estágio (`discover`/`enriquecimento`) |

## `test_backfill_shared.py`

| Área / classes | Comportamentos cobertos |
|---|---|
| Logging e fuso | `TestSetupLogging`, `TestSaoPauloConverter`: horário de São Paulo e máscara de segredos nos handlers |
| Checkpoint | `TestLoad/Save/ClearCheckpoint`, `TestModoDoCheckpoint*`, `TestReprocessAllEnabled`, `TestResetAttemptsEnabled`, `TestResolvePendingUnitsByYear`: formato, validação de range/modo, retomada |
| Retry e sessão | `TestIsExpiredTokenError` (os dois códigos), `TestExpiredTokenExitCode`, `TestRunWithRetryExit`, `TestSessionBudgetLow` (guarda de sessão: a primeira unidade sempre roda; sem a variável a guarda é desligada) |
| AGG e notificação | `TestTriggerAggLocally` (mocka `app.glue_agg.src.utils.*` na origem, porque a função importa localmente; o teste importa o módulo antes, com o mesmo `sys.path.insert` da função, pois `test/scripts/` não passa pelo alias de suíte do `test/conftest.py`), `TestNotifyBackfillSuccess` (ausência de ARN e falha do SNS só logam) |
| Helpers | `TestRequireEnv`, `TestReadYearRange`, `TestReportStaleProcessedDate`, `TestLogResumeProgress`, `TestExpectedBucketOwnerKwargs` (replica a lógica de `shared_utils.s3_helpers`, porque os scripts não importam esse pacote; valor de `AWS_ACCOUNT_ID`, vazio quando ausente) |

## `test_summarize_llm_usage.py`

`TestCollectAttempts`, `TestRenderSummary` e `TestMain` cobrem o auxiliar que soma o uso do LLM entre as tentativas (o contador zera a cada processo): pega o último total de cada trecho, ignora o estágio interno do `historico`, não escreve nada com uma tentativa só e lê o log pela entrada padrão.

## Como executar

```bash
pytest test/scripts/ -v
```

## Cobertura

100% via `pytest --cov=app --cov=scripts` (`test.yml`). O `coverage.xml` é reaproveitado pelo `sonar.yml` (`sonar.sources=app,scripts`).
