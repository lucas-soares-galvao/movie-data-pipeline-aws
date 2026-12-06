# lambda_api — Coletor de Dados (TMDB)

## O que é

Ponto de entrada do pipeline: uma Lambda acionada pelo EventBridge que busca filmes e séries na API do TMDB, salva o resultado bruto no S3 SOR e aciona o Glue ETL para cada lote. Roda em seis modos, um por regra de agendamento (ver `infra/docs/pipeline.md`): semanal, mensal, ano futuro, changes e rotation refresh, mais a execução completa sem flags.

## Por que existe

Isola a ingestão (HTTP → S3) da transformação (S3 → Parquet): é possível alterar a coleta sem tocar nos jobs de transformação, e vice-versa.

## Como funciona

1. O EventBridge dispara a Lambda com um payload indicando o tipo de mídia (`movie`/`tv`), as tabelas do Glue Catalog e os flags do modo.
2. Lê a chave do TMDB no Secrets Manager (uma vez por execução).
3. Flags do evento (sem flags: coleta tudo):
   - `only_weekly_tables` / `only_annual_tables` — pula as referências e roda só o discover (`only_annual_tables` é o backfill manual de vários anos).
   - `only_monthly_tables` — coleta as referências e roda o discover só de `current_year - 1`, sem `now_playing`.
   - `only_future_year_tables` — modo ano futuro (abaixo).
   - `only_changes_tables` e `only_rotation_refresh` — saem antes de qualquer coleta de referência/discover (abaixo).
4. **Referências** (gêneros, idiomas/países, plataformas): uma chamada à API, um JSON no SOR, depois aciona o Glue ETL (que traduz `name_pt` de `configuration` via LLM).
5. **Discover:** para cada ano em `[start_year, loop_end_year]`, pagina a API (até `MAX_PAGES = 100`; o TMDB permite 500, mas o limite evita estourar o timeout), grava um JSON por página (`pagina_001.json`…) e aciona o Glue ETL do ano. `loop_end_year` pode ser passado à parte para desacoplar o limite real do loop do `end_year`, que o Glue usa como marcador de "último ano do ciclo".
6. **`now_playing`** (só filmes): pagina `/movie/now_playing`, extrai `theater_start_date`/`theater_end_date` e aciona o Glue ETL com `table_type="now_playing"`. Só ocorre se `table_now_playing` estiver no evento **e** `only_monthly_tables` for `False`.

### Backfill manual

Os scripts `scripts/backfill_referencias.py`, `backfill_discover.py` e `backfill_changes.py` reutilizam as funções `collect_*` e a transformação do Glue ETL **dentro do processo do backfill**, sem invocar esta Lambda nem os jobs Glue. Ver `scripts/scripts.md`.

### Modo changes (TMDB Changes API)

Fecha o gap de staleness em títulos de **qualquer ano**: `/movie/changes` e `/tv/changes` retornam os IDs alterados numa janela, independente do ano de lançamento. Roda aos domingos, depois do discover de sábado, e sai cedo (não usa `/discover`, não escreve no SOR e não passa pelo Glue ETL).

`collect_changes_data()` calcula a janela `[domingo passado, sábado de ontem]` (7 dias, contígua à anterior e dentro do limite de 14 dias da API), grava a lista de IDs no bucket **TEMP** (handoff efêmero) e aciona o **Glue Details** com `CHANGES_S3_PATH`. O processamento está em `glue_details.md`. A cadência é semanal, e não diária, para economizar o custo do Glue Details.

### Modo ano futuro

Nenhum discover aponta para `current_year + 1`, então um título já anunciado no TMDB só entraria no catálogo quando o ano virasse. O modo roda na 1ª segunda-feira do mês, sobrescreve `start_year`/`end_year`/`loop_end_year` para `current_year + 1` e segue o fluxo normal do discover (sem referências e sem `now_playing`). Ele só captura título **novo**: o modo changes mantém o frescor depois.

### Modo rotation refresh (catálogo antigo, 1 ano por vez)

Atualiza o trecho que não passa pelo cascade normal (2000 até `current_year - 3`); o ano corrente e o anterior já são refeitos pelo cascade discover → ETL → Details, que não usa delta. Sai cedo, como o changes. Lê o ponteiro "último ano processado" no SSM Parameter Store (`/tmdb-pipeline/rotation-year-pointer-{movie|tv}`, um por tipo para evitar corrida), soma 1 e, se passar de `current_year - 3` (recalculado a cada execução), reinicia em 2000. Aciona o Glue Details para esse único ano e só então grava o novo valor — se falhar antes de gravar, a próxima execução reprocessa o mesmo ano; não há lógica de retomada.

### Tratamento de erros

- `collect_discover_data` e `collect_now_playing_data` levantam `RuntimeError` se nenhuma página for salva, para não acionar o Glue com dados vazios.
- `collect_watch_providers_ref` captura `HTTPError`, loga e segue, preservando os dados anteriores no S3. Os outros coletores de referência propagam a falha.

## Entradas e saídas

| | Descrição |
|---|---|
| **Entrada** | Evento do EventBridge com `type`, nomes de tabelas e os flags opcionais acima |
| **Leitura** | API TMDB, Secrets Manager, SSM Parameter Store (ponteiro do rotation refresh) |
| **Escrita** | S3 SOR (`tmdb/discover/{movie\|tv}/year={ano}/`, referências, `now_playing`); S3 TEMP (`tmdb/changes/{movie\|tv}/{data}.json`); SSM (ponteiro do rotation) |
| **Aciona** | Glue ETL por tabela coletada; Glue Details direto nos modos changes e rotation refresh |

## Funções principais (`src/utils.py`)

| Função | Responsabilidade |
|---|---|
| `collect_genre_data` / `collect_configuration_data` / `collect_watch_providers_ref` | Coleta das tabelas de referência (`logo_path` das plataformas é usado pelo `glue_agg` para montar a URL da logo) |
| `collect_discover_data` | Discover paginado de um ano; devolve a quantidade de páginas que falharam (a Lambda só avisa, mas `backfill_discover.py` trata `> 0` como unidade incompleta) |
| `collect_now_playing_data` | Filmes em cartaz (`region=BR`) e janela teatral |
| `fetch_changed_ids` / `collect_changes_data` | IDs alterados numa janela e gravação no S3 TEMP |

Funções compartilhadas (`api_get`, `get_api_secret`, `trigger_glue_job`): ver [`shared_src.md`](../shared_src/shared_src.md).

## Tecnologias

`boto3` (S3, Glue, Secrets Manager, SSM), `requests` (API do TMDB) e EventBridge (agendamento). Os clientes boto3 usam timeouts e retries explícitos (`_BOTO_CONFIG`), como em `shared_src`.
