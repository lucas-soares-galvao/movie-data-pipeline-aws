# glue_agg — Unificador (Camada SPEC)

## O que é

Estágio final de transformação. Une as tabelas da SOT numa única tabela consolidada na camada SPEC (Gold), pronta para o FilmBot. Roda em agendamento próprio — um `aws_glue_trigger` nativo, sábado e domingo às 08:00 BRT (`infra/glue_agg.tf`) — e **não espera** o Glue Details: unifica o que estiver na SOT naquele momento.

## Por que existe

Filmes e séries chegam em tabelas separadas (discover, details, genres, languages, watch_providers). O app precisa de uma visão única, já traduzida e sem duplicatas; o job a monta por SQL no Athena para que o app consulte uma só tabela.

## Agendamento

O AGG era acionado pelo `glue_details` (a partir do último ano do ciclo de TV), para garantir que todas as origens estivessem gravadas. Foi trocado por um agendamento fixo: menos acoplamento, ao custo de o AGG poder rodar antes do ciclo semanal terminar e unificar dados incompletos até o próximo ciclo (o job sempre faz `overwrite` total, sem validar completude).

O horário deixa folga sobre o pior caso de execução do Details (domingo: changes + rotation em sequência, com o rotation terminando ~28 min antes do AGG). **A margem é estimada, não medida** — reconferir no `get-job-runs` do Details se a agenda do pipeline mudar. O que o mensal grava numa segunda entra na SPEC no sábado seguinte.

**Backfill manual:** para não esperar até 6 dias pelo próximo ciclo, cada script de backfill (exceto `data_quality`) executa a lógica do AGG **localmente**, uma única vez, no ponto em que limpa o checkpoint (`backfill_shared.trigger_agg_locally`; ver `scripts/scripts.md`). Uma falha nessa etapa é logada como `ERROR` e não derruba o backfill; o trigger agendado e o alarme SNS de falha (`infra/cloudwatch_glue_alarms.tf`) continuam como rede de segurança.

## Como funciona

1. Lê os argumentos do job (databases, buckets, tabela de destino, job de Data Quality).
2. Executa uma query no Athena (`src/queries.py`) que:
   - une filmes e séries (`UNION ALL`) e deduplica os watch providers pelo ano mais recente (`DENSE_RANK`, preservando todos os provedores desse ano);
   - faz `LEFT JOIN` com gêneros, idiomas, países, details, provedores (assinatura e aluguel/compra) e `now_playing`;
   - monta `streaming_provider_logos`/`rent_buy_provider_logos` como strings comma-joined **paralelas** a `streaming_providers`/`rent_buy_providers` (alinhadas por posição), e não como `ARRAY<ROW>`: o FilmBot lê o Athena via boto3 cru, que devolve tudo como string, e `streaming_providers` continua sendo filtrado por `LIKE` pelo LLM;
   - resolve `recommended_titles`/`similar_titles`, países de produção e idiomas falados para pt-BR por lookup de IDs/códigos ISO, com fallback para o inglês;
   - traduz `tv_type` e `status` por `CASE WHEN` e prioriza os campos `*_pt` (tagline, coleção, idioma, país);
   - aplica dedup final por `(id, media_type)` (`spec_deduped`), mesmo com duplicatas cross-year.
3. `title` vem do discover (pt-BR nativo). `overview` usa `overview_pt`, depois `overview_en` do Details (idioma rotulado pelos slots do TMDB ou traduzido por LLM) e, só em último recurso, o `overview` do discover — o TMDB às vezes devolve esse campo em outro idioma sem avisar, e ele não tem idioma confirmado.
4. Grava Parquet com `overwrite`, particionado por `(media_type, year)`, e registra a tabela no Glue Catalog (`db_tmdb_unified_{env}`).
5. Aciona o Glue Data Quality sobre a tabela unificada inteira (sem filtro de ano).

## Entradas e saídas

| | Descrição |
|---|---|
| **Entrada** | Argumentos: `S3_BUCKET_SPEC`, `S3_PREFIX_SPEC`, `S3_BUCKET_TEMP`, `DB_MOVIE`, `DB_TV`, `DB_UNIFIED`, `TABLE_NAME`, `GLUE_DATA_QUALITY_JOB_NAME`, `ENVIRONMENT` |
| **Leitura** | Athena — tabelas da SOT (discover, details, genre, configuration, watch_providers, now_playing) |
| **Escrita** | S3 SPEC — `tb_tmdb_discover_unified_{env}` + Glue Catalog |
| **Aciona** | Glue Data Quality (tabela unificada completa) |

## Funções principais (`src/utils.py`)

| Função | Responsabilidade |
|---|---|
| `run_athena_query()` | Executa o SQL de unificação (`src/queries.py`) e devolve um DataFrame |
| `write_parquet_to_spec()` | Adiciona `processed_date` e grava Parquet em `overwrite` particionado; DataFrame vazio não escreve |

`trigger_glue_job` e `add_processed_date` são compartilhados: ver [`shared_src.md`](../shared_src/shared_src.md).

## Tecnologias

`awswrangler` (Athena, Parquet e Glue Catalog) e `pandas`.
