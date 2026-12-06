# Permissões — IAM

## Roles e Policies (`iam_roles.tf`, `iam_policies.tf`)

| Role | Usada por | Permissões principais |
|---|---|---|
| `tmdb-lambda-api-{env}` | Lambda API | S3 (SOR, AUX, TEMP restrito a `tmdb/changes/*`), Glue (StartJobRun + GetJobRun — ETL, AGG e Details), Secrets Manager, SSM Parameter Store (GetParameter/PutParameter restrito ao ponteiro do rotation refresh — `infra/ssm.tf`) |
| `tmdb-glue-etl-{env}` | Glue ETL | S3 (SOR, SOT — incluindo `s3:GetObject` somente-leitura nas tabelas configuration, Sid `ReadSotCache`, para o cache de tradução/idioma lido de volta da própria SOT —, AUX), Glue Catalog, StartJobRun (DQ, Details), Secrets Manager (`llm_api_key` do secret unificado, para tradução de `name_pt` de países/idiomas via LLM/OpenRouter — ver `glue_etl_secrets`) |
| `tmdb-glue-data-quality-{env}` | Glue Data Quality | S3 (SOT, SPEC, DQ), Glue Catalog, SNS (tópicos DQ direto), CloudWatch |
| `tmdb-glue-agg-{env}` | Glue AGG | S3 (SOT, SPEC, TEMP), Glue Catalog, Athena, StartJobRun (DQ) |
| `tmdb-glue-details-{env}` | Glue Details | S3 (SOT, TEMP restrito a `tmdb/athena/glue_details/*` e `tmdb/changes/*` — modo changes), Glue Catalog, Athena, Secrets Manager, StartJobRun (AGG, DQ) |
| `tmdb-filmbot-agent-prod` (user) | Lightsail FilmBot — só prod (dev não provisiona Lightsail) | Athena, S3 (SPEC, TEMP), Glue Catalog, CloudWatch Logs, Secrets Manager |
| `tmdb-backfill-role-{env}` | GitHub Actions — backfill manual (`backfill.yml`) | `glue:StartJobRun`/`GetJobRun` (jobs Data Quality e AGG), Athena, Secrets Manager, S3 (checkpoints + tabelas discover/details/referência movie/tv no SOT + JSON bruto no SOR), Glue Catalog (tabelas discover/details/referência movie/tv) |
| `tmdb-lightsail-scheduler-eventbridge-role-{env}` | EventBridge Rule (target) — só prod | `events:InvokeApiDestination` restrito ao ARN da API Destination `tmdb-lightsail-scheduler-gh-dispatch-{env}` (ver `lightsail_scheduler_trigger.tf`) — dispara `workflow_dispatch` do GitHub em `lightsail_scheduler.yml` |

Políticas com least-privilege: cada role tem acesso apenas aos recursos que realmente precisa.

A Lambda usa uma **policy inline customizada** para logs em vez de `AWSLambdaBasicExecutionRole` (policy gerenciada da AWS). Motivo: a policy gerenciada inclui `logs:CreateLogGroup`, que permitiria à Lambda criar grupos de log sem a retenção configurada pelo Terraform. Com a policy customizada, só permitimos `CreateLogStream` e `PutLogEvents` em grupos que o `cloudwatch_logs.tf` já criou com retenção controlada.

Pelo mesmo princípio, os jobs Glue usam uma **policy compartilhada customizada** (`glue_shared_base`) em vez da managed policy `AWSGlueServiceRole`. Motivo: `AWSGlueServiceRole` concede `glue:*` em `Resource: *`, anulando todas as policies granulares de Catalog, S3 e logs definidas por job. A policy customizada fornece apenas o mínimo para o runtime Glue funcionar: `cloudwatch:PutMetricData` (métricas de job) e acesso S3 aos buckets temporários `aws-glue-*` (necessários para jobs Spark como o Data Quality).

## Role do CI/CD (criada manualmente no Console)

A role do GitHub Actions (`lsg-github-actions-{env}`) **não é gerenciada pelo Terraform**: é criada à mão no Console da AWS, uma vez por conta (dev e prod), e o Terraform apenas a *usa* via OIDC. Isso evita a circularidade de uma role que executa o Terraform ser gerenciada por ele (a role apagada sob a própria sessão no `terraform destroy`, import/bootstrap com `-target` etc.). O Terraform só referencia o nome dela para montar o ARN no `kms.tf` (`kms:CreateGrant` do Cognito), via `cicd_role_name` em `infra/config/project.json`.

**Permissões:** `AdministratorAccess` (decisão consciente — simplifica a manutenção em troca de abrir mão do privilégio mínimo nesta role específica; o risco é mitigado restringindo o `sub` do trust ao repositório, abaixo). As demais roles do projeto (Lambda, Glue, backfill, EventBridge) continuam de privilégio mínimo e gerenciadas pelo Terraform.

**Requisito:** a role precisa de *maximum session duration* de 1 hora (3600s) — o `backfill.yml` usa o default de 1h da action `aws-actions/configure-aws-credentials` e trata `ExpiredTokenException` reassumindo a role e retomando do checkpoint em S3 (ver `scripts/backfill_shared.py`).

O job `terraform` usa `concurrency: group: terraform-{env}` para serializar runs do mesmo ambiente. O bucket de state e a tabela DynamoDB de lock também ficam fora do Terraform (criados à mão); o workflow os recebe pelos secrets `aws-statefile-s3-bucket` / `aws-lock-dynamodb-table` apenas para o `terraform init -backend-config`.

## Permissões do backfill manual (`iam_backfill.tf`)

O workflow `backfill.yml` (dispatch manual de reprocessamento pontual) usava, até então, a mesma role de CI/CD acima — o que dava a um backfill manual acesso a IAM CRUD, gestão de buckets, Lightsail, etc., sem necessidade real. A role `tmdb-backfill-role-{env}` separa essa responsabilidade com privilégio mínimo, cobrindo exatamente o que os 7 scripts `scripts/backfill_*.py` usam:

Nenhum dos 7 scripts invoca a Lambda API hoje — todos rodam a coleta TMDB e a transformação
equivalente ao Glue ETL/Glue Details diretamente no processo do script, então não existe (nem
nunca precisou existir a partir do momento em que `backfill_discover.py`, o último a depender de
Lambda, passou a rodar in-process) uma policy `lambda:InvokeFunction` para esta role.
`backfill_historico.py` não aparece nas linhas da tabela abaixo por chamada própria — ele só
encadeia `backfill_discover.py`/`backfill_enriquecimento.py` (chama o `main()` de cada um no
mesmo processo), então usa exatamente a união das permissões que os dois já têm, sem exigir
nenhuma policy nova.

| Policy | Escopo |
|---|---|
| `tmdb-backfill-glue-jobs-{env}` | `glue:StartJobRun`/`GetJobRun` restrito aos jobs Data Quality e AGG — disparo fire-and-forget do Data Quality ao final de `backfill_discover.py`/`backfill_enriquecimento.py`/`backfill_data_quality.py`/`backfill_changes.py`, e disparo + polling do AGG pelo workflow ao final de qualquer `table_group` exceto `data_quality` |
| `tmdb-backfill-athena-{env}` | `athena:StartQueryExecution`/`GetQueryExecution`/`GetQueryResults`/`StopQueryExecution`/`GetWorkGroup` restrito ao workgroup `primary` (`backfill_enriquecimento.py`, `backfill_changes.py`) |
| `tmdb-backfill-secrets-{env}` | `secretsmanager:GetSecretValue` restrito ao secret unificado (`tmdb_api_key` para `backfill_discover.py`/`backfill_enriquecimento.py`/`backfill_changes.py`; `llm_api_key` para a tradução/detecção via LLM em todos os scripts que traduzem — `shared_utils.llm_client.load_llm_api_key` lê `FILMBOT_SECRET_ARN`, mesmo ARN já injetado como `TMDB_SECRET_ARN` no workflow) |
| `tmdb-backfill-s3-{env}` | CRUD restrito ao prefixo `tmdb/backfill_checkpoints/*` no bucket TEMP (todos os scripts, exceto `backfill_referencias.py`/`backfill_changes.py`), ao prefixo `tmdb/changes/*` no bucket TEMP (`backfill_changes.py`), a JSON bruto de discover/genre/configuration/watch_providers_ref no bucket SOR (`backfill_discover.py`, `backfill_referencias.py`; só o prefixo discover tem também `s3:DeleteObject`, para `backfill_discover.py` apagar as páginas antigas do ano antes de recoletar — genre/configuration/watch_providers_ref ficam só com Get/Put) e às tabelas discover/details/referência movie/tv (`backfill_discover.py`, `backfill_referencias.py`, `backfill_traducao.py`) e details/watch_providers movie/tv (`backfill_enriquecimento.py`, via `backfill_historico.py`) no bucket SOT |
| `tmdb-backfill-glue-catalog-{env}` | `GetTable`/`GetPartitions`/`BatchCreatePartition`/`BatchDeletePartition`/`UpdateTable` restrito às tabelas discover, details, watch_providers e referência movie/tv — usado implicitamente pelo `awswrangler` em `backfill_discover.py`, `backfill_referencias.py` e `backfill_traducao.py` — mais `CreateTable`/`DeleteTable` (statement `DeleteCtasTempTable`) restrito a `table/{database}/*` nas databases movie/tv, para a tabela temporária que o Athena CTAS (`ctas_approach=True`) cria e apaga em `resolve_matched_ids_for_changed_ids` (`backfill_changes.py`) — mesmo padrão de `glue_details_catalog` em `iam_policies.tf` |

Diferente da role de CI/CD (criada à mão), a trust policy desta role restringe o `sub` do token OIDC também por branch (`ref:refs/heads/develop` em dev, `ref:refs/heads/main` em prod, casando com a resolução de ambiente feita pelo próprio `backfill.yml`), não só por repositório — reforço de segurança possível porque é uma role nova, sem histórico de uso a preservar.

A role de CI/CD (`AdministratorAccess`) já pode criar/gerenciar `tmdb-backfill-role-{env}` num apply normal, sem `-target` nem step de bootstrap.

Esta role serve o backfill **manual sob demanda** via scripts (`backfill.yml`), assumida via OIDC do GitHub Actions.
