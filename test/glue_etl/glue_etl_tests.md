# Testes — glue_etl

## O que é testado

`main()` (`app/glue_etl/main.py`) para cada `TABLE_TYPE`, o acionamento condicional do Glue Details e as funções de `app/glue_etl/src/utils.py` (leitura do SOR, tradução de `configuration`, escrita na SOT). S3, Glue Catalog, Athena e LLM são mockados.

## Estrutura

```
test/glue_etl/
├── conftest.py               # sys.path de app/glue_etl/ e stub de awsglue (sem fixtures)
├── requirements_tests.txt
├── test_main.py              # main() por TABLE_TYPE
└── test_utils.py             # funções utilitárias
```

O `conftest.py` insere `app/glue_etl/` no `sys.path` (permite `from src.utils import ...` como no runtime do Glue) e registra um stub de `awsglue`/`awsglue.utils` (`getResolvedOptions` como `MagicMock`, `GlueArgumentError = Exception`). `test_main.py` usa a constante `_BASE` (argumentos comuns) e `patch.object` em `read_from_sor`, `write_parquet_to_sot` e `trigger_glue_job`. Os triggers Glue são testados em `test/shared_src/test_triggers.py`.

## Cobertura por área — `test_main.py`

Matriz **`TABLE_TYPE` × (leitura, escrita, Data Quality, Details)**:

| Classe | `year` na leitura | Escrita | Data Quality | Details |
|---|---|---|---|---|
| `TestRunDiscover` | sim | `partition_cols=["year"]`, `overwrite_partitions`, uma única vez | com `year` | acionado |
| `TestRunGenre`, `TestRunConfiguration`, `TestRunNowPlaying` | `None` | sem partição, `overwrite` | sem `year` | **não** acionado |

Casos específicos: `main()` passa o tradutor LLM ao `read_from_sor`; em `configuration`, `s3_bucket_sot` e `table_name` são repassados para o cache de tradução, e TV usa a tabela `configuration_countries`; `now_playing` é sempre `movie`; `TestTriggerDetails` confere `media_type`, `year`, `end_year` e databases, e uma única chamada por execução do discover; `main()` loga o total de uso do LLM ao final.

## Cobertura por área — `test_utils.py`

| Classes | Comportamentos e bordas |
|---|---|
| `TestReadFromSorDiscover`, `...Genre`, `...WatchProvidersRef`, `...NowPlaying` | Path/chave S3 certos por tipo; discover adiciona `year` e **não detecta idioma** (o idioma do overview vem do Details); `now_playing` deduplica por `id`; `watch_providers_ref` ganha `canonical_name` e a **ordem final das colunas bate com `infra/glue_catalog.tf`** (o `ParquetHiveSerDe` resolve por posição) |
| `TestReadFromSorConfiguration*`, `TestAddNamePt{Countries,Languages}`, `TestAddNamePtUsaMaxWorkersLlm` | `name_pt` por LLM para países (TV) e idiomas (movie); cache da SOT quando `english_name` não mudou (inclusive o idioma já detectado, sem chamar `detect_fn` nem o tradutor); sem `english_name` devolve o DataFrame inalterado; `media_type` fora de movie/tv devolve o cru; `max_workers` fixo |
| `TestReadExistingConfiguration` | Lê a SOT como cache e devolve `DataFrame` vazio quando a leitura falha (primeira execução) |
| `TestForceRetranslateConfiguration` | Com `force_retranslate` ignora o cache de `name_pt`, reaproveita só o idioma detectado da fonte e restaura a tradução antiga quando o LLM devolve a fonte; a flag é propagada por `read_from_sor` |
| `TestWriteParquetToSot` | `awswrangler.to_parquet` com path, `partition_cols` e `mode` repassados; `processed_date` como última coluna, tipo `date`, sem nulos |
| `TestDeriveCanonicalName` | Remoção de sufixos ("Standard with Ads", "Premium", "Amazon Channel"), overrides ("Paramount Plus" → "Paramount+") e composição dos dois |
| `TestGetParametersGlue` | Argumentos obrigatórios; `AWS_ACCOUNT_ID` e `FILMBOT_SECRET_ARN` publicados em `os.environ`; `YEAR`/`END_YEAR` opcionais |

## Como executar

```bash
pytest test/glue_etl/ -v
pytest test/glue_etl/ --cov=app/glue_etl --cov-report=term-missing
```

## Cobertura mínima

**100%**, via `--cov-fail-under=100` no `test.yml`.
