# glue_etl — Transformador (JSON → Parquet)

## O que é

Segundo estágio do pipeline. Lê o JSON bruto que a Lambda gravou no S3 SOR, converte para Parquet com schema fixo na camada SOT e registra a tabela no Glue Catalog para consulta via Athena. Ao final, aciona o Glue Data Quality e, para `discover`, o Glue Details.

## Por que existe

JSON bruto é flexível, mas ineficiente para análise. Parquet é colunar e comprimido, e o job garante schema consistente e particionamento correto por ano. As camadas SOR/SOT estão descritas no `README.md` (seção "Camadas de dados").

## Como funciona

O comportamento varia conforme `TABLE_TYPE`, injetado pela Lambda no `start_job_run`:

| `TABLE_TYPE` | Particionamento | Modo de escrita | Aciona Details? |
|---|---|---|---|
| `discover` | Por `year` | `overwrite_partitions` (preserva outros anos) | Sim |
| `genre`, `watch_providers_ref` | Sem partição | `overwrite` | Não |
| `configuration` | Sem partição | `overwrite`, com tradução de `name_pt` | Não |
| `now_playing` | Sem partição | `overwrite` (snapshot semanal completo) | Não |

**Fluxo:** lê os argumentos (`get_parameters_glue`) → lê o JSON do SOR (`read_from_sor`) → grava Parquet na SOT (`write_parquet_to_sot`) → aciona o Data Quality → (só `discover`) aciona o Details.

- **`discover`:** só adiciona `year` e deduplica por `id`. O `overview` fica como o TMDB devolveu e **não passa por tradução nem detecção de idioma aqui** — o idioma confiável vem dos slots do `translations` no `glue_details`, e o `glue_agg` só usa o `overview` do discover como último recurso. As colunas `overview_detected_language_pt`/`overview_translated_pt` foram removidas do catálogo; as partições antigas ainda as têm no Parquet, e o Athena as ignora por resolver colunas por nome.
- **`now_playing`:** lê todos os arquivos de `tmdb/now_playing/movie/` de uma vez e deduplica por `id`.
- **`configuration`:** traduz `english_name` de países (TV, ~250) e idiomas (movie, ~190) para `name_pt` via LLM, com as colunas `name_detected_language_en/pt` e `name_translation_attempts` (o contrato está em [`shared_src.md`](../shared_src/shared_src.md)). Como a tabela é regravada por inteiro todo mês, `read_existing_configuration` lê a SOT antes de traduzir e reaproveita `name_pt` (e o idioma detectado) dos registros cujo `english_name` não mudou. **Permissão:** o Sid `ReadSotCache` em `glue_etl_sor_sot` (`infra/iam_policies.tf`) cobre essa leitura; sem ele ocorre `AccessDenied`, que é capturado e o job degrada para "sem cache" (traduz tudo) sem avisar.
- **Retradução forçada:** `backfill_referencias.py` com `BACKFILL_REPROCESS_ALL=true` chama `read_from_sor(..., force_retranslate=True)`: ignora o cache de `name_pt` e retraduz tudo, reaproveitando só o idioma detectado da fonte; uma falha do LLM restaura a tradução antiga em vez de gravar o texto em inglês. O job de produção nunca passa esse parâmetro.
- **Logs de LLM:** `main()` loga o total de uso/custo e o balanço das traduções de `configuration` (ver `llm_metrics` em `shared_src.md`).

## Entradas e saídas

| | Descrição |
|---|---|
| **Entrada** | Argumentos do job: `MEDIA_TYPE`, `TABLE_TYPE`, `TABLE_NAME`, `DATABASE`, `YEAR`/`END_YEAR` (só discover), buckets, nomes de jobs e `FILMBOT_SECRET_ARN` (secret unificado, campo `llm_api_key`, publicado em `os.environ` em `get_parameters_glue()`) |
| **Leitura** | S3 SOR — JSON bruto por tipo de tabela e ano; S3 SOT — `configuration` já gravada (cache) |
| **Escrita** | S3 SOT — Parquet (particionado ou não) + Glue Catalog |
| **Aciona** | Glue Data Quality (sempre) + Glue Details (só `discover`) |

## Funções principais (`src/utils.py`)

| Função | Responsabilidade |
|---|---|
| `read_from_sor()` | Lê o SOR por tipo de tabela; em `configuration` adiciona `name_pt` (com cache da SOT e `force_retranslate`); em `watch_providers_ref` adiciona `canonical_name` via `derive_canonical_name` |
| `write_parquet_to_sot()` | Adiciona `processed_date` (seguro porque a partição/tabela é sempre reconstruída por completo; partições antigas não reprocessadas ficam com `NULL`), grava Parquet e registra no Glue Catalog |
| `derive_canonical_name()` | Padroniza o nome de uma plataforma de streaming (ex.: "Netflix Standard with Ads" → "Netflix") |

**Ordem de colunas em `watch_providers_ref`:** depois de adicionar `canonical_name`, `read_from_sor()` reindexa o DataFrame para `provider_id, provider_name, display_priority_br, canonical_name, logo_path`, a mesma ordem de `infra/glue_catalog.tf`. O `ParquetHiveSerDe` resolve colunas por **posição**; sem a reindexação, o Athena leria `logo_path` como se fosse `canonical_name`.

As funções compartilhadas (acionamento de jobs, argumentos Glue, logging, tradução e LLM) estão em [`shared_src.md`](../shared_src/shared_src.md).

## Tecnologias

`awswrangler` (Parquet e Glue Catalog), `pandas`, `boto3` (jobs Glue e Secrets Manager) e `litellm` (tradução de `configuration`; racional de pinning de `tenacity`/`tiktoken` em `shared_src.md`).
