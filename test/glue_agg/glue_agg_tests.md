# Testes — glue_agg

## O que é testado

`main()` (`app/glue_agg/main.py`) e as funções de `app/glue_agg/src/utils.py`. O SQL de `src/queries.py` é coberto indiretamente: os testes chamam `run_athena_query` e inspecionam o SQL enviado ao wrangler. O ponto central é garantir que a escrita na SPEC aconteça **antes** de acionar a validação de qualidade. Athena, S3 e Glue são mockados.

## Estrutura

```
test/glue_agg/
├── conftest.py               # fixtures locais
├── requirements_tests.txt
├── test_main.py              # main()
└── test_utils.py             # funções utilitárias
```

`_BASE_ARGS` (argumentos simulados do job) e `_DF_MOCK` (DataFrame de 2 linhas que simula o resultado da query) são constantes de módulo.

## Cobertura por área

| Classe | Comportamentos cobertos |
|---|---|
| `TestMain` | `run_athena_query` e `write_parquet_to_spec` chamados uma vez, com os argumentos certos e o DataFrame devolvido pela query; DataFrame vazio **ainda** aciona o Data Quality; **ordem escrita → DQ** (`test_aciona_dq_apos_escrita_sem_year`, por uma lista `call_order` compartilhada pelos mocks), com o DQ sem `year` |
| `TestRunAthenaQuery` | Argumentos do wrangler (`database`, `s3_output` em `.../athena/glue_agg/`, `ctas_approach=True`); o SQL contém as referências a discover, details, watch providers e tabelas de configuração, as colunas de enriquecimento, as colunas de logo paralelas aos nomes, e as regras de tradução e fallback pt-BR |
| | **Regras do SQL travadas por teste:** watch providers deduplicados por `DENSE_RANK()` (e **não** `ROW_NUMBER()`, que manteria um único provedor por título); dedup final por `(id, media_type)`; `overview` com ordem `overview_pt` → `overview_en` → discover, que é só o último recurso, e sem referência a `overview_detected_language_pt`; `ctry.name_pt` em vez de `native_name` |
| `TestWriteParquetToSpec` | Path `s3://{bucket}/{prefix}/{tabela}/`, `partition_cols=["media_type", "year"]`, `overwrite`; registro no Catalog; `processed_date` como última coluna; DataFrame vazio não escreve nem recebe a coluna; `RuntimeError` se nenhum arquivo foi gravado |
| `TestGetParametersGlue` | Argumentos obrigatórios (`S3_BUCKET_SPEC`, `S3_PREFIX_SPEC`, `DB_UNIFIED`, `TABLE_NAME`, `GLUE_DATA_QUALITY_JOB_NAME`, `ENVIRONMENT`) |

## Como executar

```bash
pytest test/glue_agg/ -v
pytest test/glue_agg/ --cov=app/glue_agg --cov-report=term-missing
```

## Cobertura mínima

**100%**, via `--cov-fail-under=100` no `test.yml`.
