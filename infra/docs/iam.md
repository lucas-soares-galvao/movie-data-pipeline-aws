# Permissões — IAM

## Roles e Policies (`iam_roles.tf`, `iam_policies.tf`)

Cada role tem acesso só ao que usa (privilégio mínimo). O detalhe de actions e recursos está nos `.tf`; aqui fica o papel de cada uma.

| Role | Usada por | Acessa |
|---|---|---|
| `tmdb-lambda-api-{env}` | Lambda API | S3 (SOR, AUX, TEMP restrito a `tmdb/changes/*`), Glue (iniciar/consultar jobs), Secrets Manager, SSM (só o ponteiro do rotation refresh) |
| `tmdb-glue-etl-{env}` | Glue ETL | S3 (SOR, SOT, AUX; leitura da `configuration` na SOT como cache de tradução), Glue Catalog, jobs DQ e Details, Secrets Manager (`llm_api_key`) |
| `tmdb-glue-details-{env}` | Glue Details | S3 (SOT; TEMP restrito a `tmdb/athena/glue_details/*` e `tmdb/changes/*`), Glue Catalog, Athena, Secrets Manager, jobs AGG e DQ |
| `tmdb-glue-agg-{env}` | Glue AGG | S3 (SOT, SPEC, TEMP), Glue Catalog, Athena, job DQ |
| `tmdb-glue-data-quality-{env}` | Glue Data Quality | S3 (SOT, SPEC, DQ), Glue Catalog, SNS (tópicos DQ), CloudWatch |
| `tmdb-filmbot-agent-{env}` (user) | FilmBot (agente local/Lightsail) | Athena, S3 (SPEC, TEMP), Glue Catalog, CloudWatch Logs, Secrets Manager |
| `tmdb-backfill-role-{env}` | `backfill.yml` | Ver "Permissões do backfill manual" |
| `tmdb-lightsail-scheduler-eventbridge-role-{env}` | Target do EventBridge (só prod) | `events:InvokeApiDestination`, restrito à API Destination que dispara o `workflow_dispatch` do `lightsail_scheduler.yml` |

**Por que não as managed policies da AWS:** a Lambda usa uma policy inline de logs em vez de `AWSLambdaBasicExecutionRole`, que inclui `logs:CreateLogGroup` e permitiria criar grupos sem a retenção definida pelo Terraform. Os jobs Glue usam uma policy compartilhada (`glue_shared_base`) em vez de `AWSGlueServiceRole`, que concede `glue:*` em `Resource: *` e anularia as policies granulares de Catalog, S3 e logs.

## Role do CI/CD (criada manualmente no Console)

`lsg-github-actions-{env}` **não é gerenciada pelo Terraform**: é criada à mão uma vez por conta (dev e prod) e o Terraform só a *usa* via OIDC. Isso evita a circularidade de uma role que executa o Terraform ser gerenciada por ele (a role seria apagada sob a própria sessão no `terraform destroy`). O Terraform só referencia o nome (`cicd_role_name` em `infra/config/project.json`) para montar o ARN do `kms:CreateGrant` do Cognito em `kms.tf`.

- **Permissões:** `AdministratorAccess`, decisão consciente que simplifica a manutenção; o risco é mitigado restringindo o `sub` do trust ao repositório. As demais roles continuam de privilégio mínimo e no Terraform.
- **Requisito:** *maximum session duration* de 1 h (3600 s), pois o `backfill.yml` trata a expiração reassumindo a role e retomando do checkpoint (ver `scripts/scripts.md`).
- O bucket de state e a tabela de lock do DynamoDB também ficam fora do Terraform; o workflow os recebe por secrets só para o `terraform init -backend-config`.

## Permissões do backfill manual (`iam_backfill.tf`)

O `backfill.yml` usava a role de CI/CD, o que dava a um backfill acesso a IAM, buckets, Lightsail etc. sem necessidade. A role `tmdb-backfill-role-{env}` separa isso com privilégio mínimo. Nenhum script invoca a Lambda API (a coleta e a transformação rodam no processo do script), então não há policy `lambda:InvokeFunction`; `backfill_historico.py` só encadeia dois outros scripts e usa a união das permissões deles.

| Policy | Escopo |
|---|---|
| `tmdb-backfill-glue-jobs-{env}` | `glue:StartJobRun` só no job Data Quality. O AGG roda em processo (ver `glue_agg.md`) e não é mais acionado como job |
| `tmdb-backfill-athena-{env}` | Execução de queries no workgroup `primary` (enriquecimento, changes e o AGG local) |
| `tmdb-backfill-secrets-{env}` | `GetSecretValue` só no secret unificado (chave do TMDB e do LLM) |
| `tmdb-backfill-s3-{env}` | Checkpoints e handoff do changes no bucket TEMP; JSON bruto no SOR (só o prefixo discover tem `DeleteObject`, para limpar o ano antes de recoletar); tabelas discover, details, watch providers e referência no SOT |
| `tmdb-backfill-glue-catalog-{env}` | Leitura/atualização de tabelas e partições usadas implicitamente pelo `awswrangler`, e criação/remoção da tabela temporária do Athena CTAS (`resolve_matched_ids_for_changed_ids`), restrita às databases movie/tv |

Diferente da role de CI/CD, a trust policy desta role restringe o `sub` do OIDC também por **branch** (`develop` em dev, `main` em prod, casando com a resolução de ambiente do `backfill.yml`), e não só por repositório. A role de CI/CD pode gerenciá-la num `apply` normal, sem `-target` nem bootstrap.
