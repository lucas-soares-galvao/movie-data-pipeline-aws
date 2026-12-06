# glue_details — Enriquecedor de Detalhes

## O que é

Terceiro estágio do pipeline. Acionado pelo Glue ETL após cada tabela `discover`, busca na API do TMDB os detalhes de cada filme ou série — créditos (elenco, diretor, roteiristas, equipe técnica), duração, classificação indicativa BR, estreia teatral BR (`theatrical_release_date_br`), trailer, coleção, recomendados/similares, onde assistir no Brasil e, para séries, próximo episódio e temporadas — e grava em tabelas separadas na camada SOT.

Também entrega sinopse, tagline e keywords em pt-BR: usa a tradução nativa do TMDB quando existe e, senão, traduz via LLM. O idioma do **resultado** é detectado e gravado (`<campo>_detected_language_pt`), e é ele — não uma comparação de string com a fonte — que decide se o campo ainda precisa de tradução. `<campo>_translation_attempts` limita as retentativas de conteúdo genuinamente intraduzível (nomes próprios, termos curtos). O contrato dessas funções está em [`shared_src.md`](../shared_src/shared_src.md).

## Por que existe

O `/discover` só retorna metadados básicos. Duração, elenco, classificação, recomendados e provedores exigem endpoints por ID. O job faz o enriquecimento em paralelo e usa `append_to_response` (credits, keywords, release_dates/content_ratings, videos, external_ids, recommendations, similar, alternative_titles, translations) para obter tudo numa única chamada, sem custo extra de rate limit.

## Como funciona

1. Lê os argumentos do job e a chave do TMDB no Secrets Manager.
2. Consulta o Athena para listar os IDs únicos da tabela `discover` do ano. **Sem delta:** busca sempre todos os IDs do ano, mantendo o dado sempre atualizado ao custo de mais chamadas ao TMDB.
3. Chama `/movie/{id}` ou `/tv/{id}` em paralelo e grava em `tb_tmdb_details_{movie|tv}_{env}`. Registros sem data de lançamento ficam sem `year` e são descartados. O `year` vem da API e pode diferir do `year` do discover; por isso, antes de gravar, o job lê **uma única vez** por partição afetada o que já existe no S3: os IDs do lote atual alimentam o cache de tradução e os demais são preservados no merge.
4. **IDs que o TMDB responde com 404 (título removido) são removidos** de details e watch providers; falhas transitórias (429/5xx/timeout) não removem nada — o registro anterior é preservado.
5. **Tradução (sinopse, keywords e tagline):** o idioma vem do rótulo dos slots do `translations` do TMDB, não de detecção por LLM. Prioridade: slot pt-BR do TMDB → cache do S3 (texto da fonte idêntico ao já persistido) → cópia direta se a fonte já é pt → LLM → teto de tentativas. `overview_pt_source` registra a origem (`tmdb` ou `llm`). Uma tradução nativa do TMDB nunca é sobrescrita. `original_language` não entra em nenhum critério.
6. Países de produção e idiomas falados são gravados como códigos ISO e resolvidos para nomes em pt-BR no Glue AGG; o nome pt-BR da coleção vem de `/collection/{id}`, deduplicado por `collection_id`.
7. Grava os watch providers (mesma lista de IDs, também sem delta) em `tb_tmdb_watch_providers_{movie|tv}_{env}`.
8. Aciona o Glue Data Quality uma vez, com as duas tabelas em `TABLE_NAME`.
9. Quando `year == end_year`, roda os `repair_*_duplicates` (dedup por id na partição, regrava só se mudou) para evitar duplicatas por corrida de escrita entre runs de movie e tv.

As chamadas ao TMDB usam retry com backoff exponencial e jitter para o rate limit (429).

### Modo changes (TMDB Changes API)

Acionado pela `lambda_api` (`only_changes_tables`, semanal) ou sob demanda por `scripts/backfill_changes.py`, via `CHANGES_S3_PATH` — um JSON com os IDs sinalizados pelo `/movie|tv/changes` numa janela recente, **independente do ano de lançamento**. Fecha o gap de staleness dos refreshes por ano, que nunca revisitam títulos mais antigos. Substitui por inteiro o fluxo `YEAR`/`END_YEAR`:

1. `fetch_ids_from_changes_file()` lê os IDs e a janela de datas.
2. `resolve_matched_ids_for_changed_ids()` cruza com a tabela discover via Athena: ID fora do discover **nunca expande o catálogo** e é descartado (a lista completa vai para `discarded_{data}.json` no S3 temp). Não resolve `year`; IDs com mais de um `year` na discover são só logados em `discover_years_ambiguos_{data}.json` para investigação.
3. `fetch_translatable_changes_for_ids()` consulta `/movie|tv/{id}/changes` por ID para saber se `overview`/`tagline`/`keywords` realmente mudaram em inglês. Um ID entra na lista por qualquer motivo (status, imagens…), e sem esse sinal o job retraduziria à toa. Falha num ID só deixa esse ID sem sinal.
4. `process_changed_ids()` refaz o enriquecimento: `_force_reuse_when_unflagged` reaproveita a tradução salva quando o `/changes` confirma que o campo não mudou (mesmo que o TMDB reordene `keywords` e o texto diverja byte a byte); agrupa por **`year` retornado pela API** (nunca o da discover) para gravar watch providers e rodar os `repair_*`.
5. Aciona o Data Quality **uma vez por tabela** com todos os anos afetados em `YEAR` separado por vírgula — um run pode afetar dezenas de anos, e um disparo por ano pagaria o startup do Spark várias vezes (ver `glue_data_quality.md`).

Este modo nunca escreve na tabela discover. A checagem por ID só decide a tradução: o registro continua sendo buscado inteiro e gravado por `overwrite_partitions` (atualização seletiva por campo foi considerada e adiada). `year < 2000` em details/watch providers é legítimo: o `year` real da API prevalece sobre o de descoberta.

### Reuso fora do Glue (backfills)

A lógica dos passos 2-9 vive em `run_details_and_watch_providers_for_year()` e a do modo changes em `fetch_ids_from_changes_file()`/`process_changed_ids()`; todas são Python puro, sem `getResolvedOptions`. Isso permite que `scripts/backfill_enriquecimento.py` e `scripts/backfill_changes.py` rodem o mesmo código dentro do processo do backfill, sem acionar o job Glue (eliminando o custo do Glue no histórico). A diferença é `dq_job_name`: o `main.py` informa o job e dispara o DQ por unidade; os scripts passam `None` e disparam o DQ uma única vez ao final (ver `scripts/scripts.md`).

## Entradas e saídas

| | Descrição |
|---|---|
| **Entrada** | `MEDIA_TYPE`, `YEAR`/`END_YEAR` (ausentes no modo changes), `DATABASE`, buckets e nomes de jobs, `TMDB_SECRET_ARN` (secret unificado, publicado também em `FILMBOT_SECRET_ARN` para o cliente de LLM), `CHANGES_S3_PATH` (só no modo changes) |
| **Leitura** | Athena (IDs do discover na SOT), Secrets Manager, API TMDB, S3 temp (payload de changes) |
| **Escrita** | S3 SOT — tabelas de details e watch providers (Parquet + Glue Catalog); S3 temp — `discarded_*.json` e `discover_years_ambiguos_*.json` (modo changes) |
| **Aciona** | Glue Data Quality (ciclo normal: 1 run com as duas tabelas; modo changes: 1 run por tabela com os anos agrupados). O Glue AGG roda em agendamento próprio (ver `glue_agg.md`) |

## Funções principais (`src/utils.py`)

| Função | Responsabilidade |
|---|---|
| `collect_and_write_details()` | Chamadas paralelas, remoção por 404, tradução, merge com o existente e gravação; aceita `changed_fields_by_id` e `force_retranslate` |
| `collect_and_write_watch_providers()` | Chamadas paralelas e gravação dos provedores |
| `run_details_and_watch_providers_for_year()` | Ciclo completo de details + providers para um `media_type`/`year`; reutilizada pelos backfills |
| `process_changed_ids()` | Orquestra o modo changes (passos 2-4 acima); retorna os anos afetados |
| `fetch_tmdb_id_changes()` | `/{movie|tv}/{id}/changes` por ID. Só pede a página seguinte se `total_pages` confirmar: confirmar página vazia dobrava o custo da consulta e ela sozinha consumiu 66% do timeout do job (ver `especialista-api-tmdb`) |
| `_force_reuse_when_unflagged()` / `_seed_pt_from_cache()` | Reaproveitamento de tradução via `/changes` e cache; com `force_retranslate=True` só o idioma detectado da fonte é reaproveitado |
| `prune_table_to_ids()` | Poda de órfãos do "Reprocessar tudo" (`backfill_historico.py`): mantém só ids do discover de **qualquer** ano nas partições do range (o `year` de details pode divergir do discover); `keep_ids` vazio levanta `ValueError` |
| `fetch_existing_ids_from_sot()` | IDs já gravados na partição, para o reprocessamento total re-buscar também os que saíram do discover |
| `repair_*_duplicates()` | Dedup por id (discover: maior `popularity`; demais: `processed_date` mais recente) |
| `_extract_*` | Um extrator por campo derivado de credits, release_dates, videos, etc. |

As funções compartilhadas (cliente da API, tradução, LLM, helpers de Glue) estão em [`shared_src.md`](../shared_src/shared_src.md).

## Tecnologias

`requests` + `ThreadPoolExecutor` (chamadas paralelas), `litellm` (OpenRouter, para tradução e detecção de idioma; veja o racional de pinning de `tenacity`/`tiktoken` em [`shared_src.md`](../shared_src/shared_src.md)), `awswrangler` (Athena e Parquet) e `boto3`.
