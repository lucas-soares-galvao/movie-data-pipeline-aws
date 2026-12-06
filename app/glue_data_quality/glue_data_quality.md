# glue_data_quality — Validador de Qualidade de Dados

## O que é

Job transversal acionado pelo Glue ETL, pelo Glue Details e pelo Glue AGG depois que cada tabela é gravada na SOT ou na SPEC (camadas descritas no `README.md`). Avalia regras escritas em **DQDL** (a linguagem declarativa do Glue Data Quality: você descreve o que deve ser verdade, e o motor devolve Pass/Fail por regra), grava os resultados na camada **DQ** e avisa por e-mail via SNS quando alguma regra falha.

## Por que existe

Detecta IDs nulos, duplicatas, notas fora do intervalo e tabelas vazias antes que cheguem ao app de recomendações.

## Como funciona

1. Recebe os argumentos do job (ver "Entradas e saídas").
2. Para cada tabela de `TABLE_NAME`, busca o ruleset em `rulesets_dq.py`, mapeado pelo nome da tabela (14 tabelas têm regras, incluindo `now_playing_movie` e `discover_unified`).
3. Para cada ano de `YEAR`: lê a tabela do Catalog com filtro de partição, avalia as regras no motor nativo, grava o resultado em Parquet particionado por `source_table` e `year` e, se alguma regra falhou, notifica por SNS.

### Várias tabelas e vários anos por run

`TABLE_NAME` e `YEAR` aceitam **listas separadas por vírgula**, para pagar o startup do Spark uma única vez:

- **Tabelas:** o `glue_details` envia `details` e `watch_providers` do mesmo ano num só run (mesmo `DATABASE`, mesma lista de `YEAR`). ETL, AGG e backfills enviam uma tabela.
- **Anos:** o modo changes do `glue_details` agrupa todos os anos afetados numa janela de mudanças. Cada ano mantém sua própria avaliação, escrita e notificação. O modo changes **não** combina isso com a lista de tabelas: dobraria a duração do run contra o timeout de 30 min do job.
- **Isolamento:** se uma tabela falha (sem ruleset, erro do motor), o job registra o erro, segue para a próxima e termina em `FAILED` listando as que falharam — os alarmes do Glue continuam valendo, mas uma tabela ruim não deixa a outra sem validação. Lista vazia levanta `ValueError`.

### Partição inexistente ou vazia

No modo changes, o `year` vem do dado real gravado pelo `glue_details`, então o job pode ser acionado para um `year` cuja partição nunca foi escrita numa tabela (ex.: `watch_providers` sem nenhum provedor de streaming no Brasil). O frame vazio não tem colunas, e o filtro por `year` quebraria com `UNRESOLVED_COLUMN`. Por isso `main()` usa `has_data()`: partição vazia gera um `warning` e é pulada, sem derrubar o job nem os demais anos.

## Entradas e saídas

| | Descrição |
|---|---|
| **Entrada** | `TABLE_NAME` (uma tabela ou lista), `DATABASE`, `DATABASE_RESULTS`, `S3_BUCKET_DATA_QUALITY`, `SNS_TOPIC_ARN_DQ_METRICS`, `ENVIRONMENT`, `OUTPUT_TABLE`, `YEAR` (opcional; um ano ou lista) |
| **Leitura** | Glue Catalog (tabela validada na SOT ou SPEC) |
| **Escrita** | S3 DQ — Parquet particionado por `source_table` e `year` |
| **Notifica** | SNS → e-mail, em caso de falha de regra |

## Regras DQDL (`src/rulesets_dq.py`)

Cada tabela tem seu ruleset por nome; o arquivo é a fonte da verdade. Exemplo (discover):

```
Rules = [
  IsComplete "id",
  IsUnique "id",
  ColumnValues "vote_average" >= 0,   # between é exclusivo no DQDL, por isso dois limites
  ColumnValues "vote_average" <= 10,
  ColumnValues "popularity" >= 0,
  RowCount > 0
]
```

## Funções principais (`src/utils.py`)

| Função | Responsabilidade |
|---|---|
| `get_ruleset()` | DQDL do ruleset da tabela |
| `read_table_from_catalog()` / `has_data()` | Leitura com pushdown de partição por ano / teste de partição vazia |
| `evaluate_data_quality()` | Executa o motor Glue DQ e devolve o DataFrame de resultados |
| `write_results_to_s3()` / `notify_failed_outcomes()` | Grava a camada DQ / avisa por SNS se alguma regra falhou |

## Tecnologias

PySpark + `awsglue` (DynamicFrames e motor DQ), `awswrangler` (escrita dos resultados) e `boto3` (SNS).
