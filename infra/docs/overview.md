# infra — Infraestrutura AWS (Terraform)

## Visão geral

Toda a infraestrutura é gerenciada como código com **Terraform**, para que `dev` e `prod` tenham a mesma estrutura, sejam reproduzíveis e auditáveis via Git. Valores sensíveis (e-mails, ARNs, chaves) entram por `.tfvars` de cada ambiente. O estado fica num bucket S3 (backend em `provider.tf`).

Todos os recursos levam o prefixo `tmdb-` (`tmdb_` no Glue Catalog), definido em `locals.tf` a partir de `infra/config/project.json`, fonte única de identidade do projeto compartilhada entre o Terraform e os workflows. O prefixo isola estes recursos de outros na mesma conta/região.

## Ambientes

| Ambiente | Conta AWS | Variáveis |
|---|---|---|
| `dev` | `<AWS_ACCOUNT_ID_DEV>` | `infra/envs/dev/terraform.tfvars` |
| `prod` | `<AWS_ACCOUNT_ID_PROD>` | `infra/envs/prod/terraform.tfvars` |

Cada recurso recebe o sufixo `-dev` ou `-prod` via `locals.tf`, isolando os ambientes mesmo quando compartilham conta.

## CI/CD — GitHub Actions

Os workflows (`_pipeline.yml`, `test.yml`, `terraform.yml`, `pr_auto.yml`, `sonar.yml`, `deploy_lightsail.yml`, `lightsail_scheduler.yml`, `backfill.yml`) estão documentados em [`.github/workflow.md`](../../.github/workflow.md). A autenticação com a AWS é por **OIDC**, sem chaves fixas, assumindo a role `lsg-github-actions-{env}`, criada à mão fora do Terraform (ver [`iam.md`](iam.md)).

## Como aplicar

Requisitos: Terraform `>= 1.5.0` (provider AWS `~> 6.0`), AWS CLI com credenciais do ambiente-alvo e o `.tfvars` preenchido. A partir de `infra/`:

```bash
terraform init -backend-config="bucket=<bucket-de-state>" -backend-config="key=<statefile_key>" \
               -backend-config="region=sa-east-1" -backend-config="dynamodb_table=<tabela-de-lock>"
terraform plan  -var-file="envs/dev/terraform.tfvars"
terraform apply -var-file="envs/dev/terraform.tfvars"
```

O bucket e a tabela de lock são os mesmos que o `terraform.yml` recebe por secrets; o `statefile_key` vem de `infra/config/project.json`.

### Build dos artefatos de código

Os artefatos Python precisam existir antes do `apply` (o `terraform.yml` os constrói no CI):

```bash
python infra/scripts/build_lambda_package.py   # zip da Lambda
python infra/scripts/build_glue_wheel.py       # wheel de cada job Glue
```

Localmente, rode os dois quando o código mudar; em CI, nada manual.
