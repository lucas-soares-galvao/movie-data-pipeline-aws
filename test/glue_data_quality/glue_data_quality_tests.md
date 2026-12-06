# Testes — glue_data_quality

## O que é testado

`main()` (`app/glue_data_quality/main.py`), as funções de `src/utils.py` e os rulesets DQDL de `src/rulesets_dq.py`: seleção do ruleset certo por tabela, leitura do Catalog com filtro de ano, avaliação, gravação dos resultados e notificação de falhas. Spark, Glue, `boto3` e `awswrangler` são mockados.

## Estrutura

```
test/glue_data_quality/
├── conftest.py            # stubs de awsglue, awsgluedq e pyspark (sem fixtures)
├── requirements_tests.txt
├── test_main.py           # main()
├── test_utils.py          # funções utilitárias
└── test_rulesets_dq.py    # rulesets DQDL por tabela
```

## Setup (`conftest.py`)

Registra em `sys.modules` stubs dos pacotes que só existem no runtime do Glue (`awsglue.{utils,context,dynamicframe}`, `awsgluedq.transforms`, `pyspark.sql.{functions,types}`). `col`, `when` e `StringType` precisam ser `MagicMock`, e não `None`, porque o código os chama diretamente. Cada teste mocka `GlueContext`, `SparkContext`, `boto3` e `awswrangler` com `patch`. Em `test_main.py`, o helper `_run_main()` aplica `patch.object` em todos os colaboradores e devolve os mocks; aceita `eval_side_effect` (falha ou resultado distinto por chamada de `evaluate_data_quality`) e `capture_error=True` (devolve a exceção em `mocks["error"]`).

## Cobertura por área — `test_main.py`

| Classe | Comportamentos cobertos |
|---|---|
| `TestContextCreation` | `SparkContext.getOrCreate()` e `GlueContext` criados a partir dele |
| `TestGetRulesetCall`, `TestReadTableFromCatalogCall`, `TestEvaluateDataQualityCall`, `TestWriteResultsToS3Call` | `main()` repassa a cada colaborador os argumentos certos (`TABLE_NAME`, `DATABASE`, `ENVIRONMENT`, o `DynamicFrame` e o ruleset já obtidos, o resultado da avaliação), com `year=None` sem `YEAR` (tabelas sem partição) e o ano quando informado |
| `TestMultiYearBatching` | `YEAR` com vírgula: leitura, avaliação, escrita e notificação **uma vez por ano**, no mesmo `SparkContext` |
| `TestSkipsMissingPartition` | `DynamicFrame` vazio (partição inexistente, ex.: `watch_providers` sem dado naquele `year`) é pulado, sem avaliar, gravar nem derrubar os demais anos |
| `TestMultiplasTabelas` | `TABLE_NAME` com vírgula: cada tabela avaliada em sequência com a mesma lista de anos; a falha de uma não impede as demais, e o job termina com `RuntimeError` listando as que falharam; lista vazia → `ValueError` |

## Cobertura por área — `test_utils.py` e `test_rulesets_dq.py`

| Classe | Comportamentos cobertos |
|---|---|
| `TestGetParametersGlue`, `TestGetRuleset` | Argumentos obrigatórios e opcionais (`YEAR`); ruleset por nome de tabela |
| `TestReadTableFromCatalog`, `TestHasData` | Pushdown de partição por ano (ou sem filtro); frame vazio → `False` |
| `TestEvaluateDataQuality` | Avaliação via `EvaluateDataQuality.apply` e colunas de contexto (`source_table`, `source_database`, `processed_date` em São Paulo, `year`) |
| `TestWriteResultsToS3` | Gravação em `overwrite_partitions` particionada por `source_table` e `year`; `sem_ano` quando não há ano; registro no Catalog do `DATABASE_RESULTS` |
| `TestNotifyFailedOutcomes` | Só notifica quando alguma regra falhou; conteúdo e destino da mensagem SNS |
| `TestRulesetsDq` | "Contrato de cobertura" do dicionário `rulesets_dq`: as 14 tabelas esperadas (`EXPECTED_TABLES`) têm regras bem-formadas, e **nenhuma tabela nova entra no pipeline sem ruleset correspondente** |

## Como executar

```bash
pytest test/glue_data_quality/ -v
pytest test/glue_data_quality/ --cov=app/glue_data_quality --cov-report=term-missing
```

## Cobertura mínima

**100%**, via `--cov-fail-under=100` no `test.yml`.
