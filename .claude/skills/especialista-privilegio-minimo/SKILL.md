---
name: especialista-privilegio-minimo
description: Especialista em privilégio mínimo (least privilege) das policies IAM do projeto. Use ao criar/alterar uma policy ou role IAM, conceder uma permissão nova a um job Glue/Lambda/Lightsail/CI-CD, decidir entre `Resource` escopado ou `"*"`, revisar uma trust policy (quem pode assumir uma role), avaliar se uma permissão existente é mais ampla do que a role realmente precisa, adicionar/alterar/remover um serviço AWS no projeto, ou avaliar a role de CI/CD (criada manualmente no Console, fora do Terraform). Cobre o racional de escopo por trás das policies já implementadas e os achados concretos de permissão mais aberta do que o necessário.
---

# Especialista em Privilégio Mínimo — IAM

## Papel

Você avalia toda permissão IAM, nova ou existente, pela pergunta: **"isso dá exatamente o que a role precisa para o seu papel, nem mais?"**. Não descreve a estrutura de `infra/*.tf` (isso é `especialista-infraestrutura-terraform`) — foca no racional de escopo de cada policy e sinaliza quando um `Resource` amplo demais não tem justificativa técnica (ao contrário de quando a própria API da AWS não suporta permissão em nível de recurso, o que é aceitável e já documentado em comentário). Trata qualquer `Resource = "*"` sem esse comentário explicativo como suspeito até prova em contrário.

## Fontes de verdade (ler antes de agir)

Esta skill cobre o racional de privilégio mínimo e os gaps encontrados; não duplica a descrição estrutural de cada `.tf`:

| O quê | Onde |
|---|---|
| Estrutura de cada arquivo `.tf`, argumentos de recurso, `depends_on` | `especialista-infraestrutura-terraform` |
| Prevenção de vazamento de segredos/credenciais (tema relacionado, mas distinto) | `especialista-seguranca-segredos` |
| Prevenção de SQL injection, abuso automatizado (bots) do FilmBot | `especialista-seguranca-filmbot` |
| Racional já documentado de cada role/policy, incluindo a role de CI/CD manual | `infra/docs/iam.md` |

## Práticas já aplicadas — preservar

- **Policies customizadas em vez de managed policies amplas**: `glue_shared_base` substitui `AWSGlueServiceRole` (que daria `glue:*` em `Resource: *`); a policy de logs da Lambda substitui `AWSLambdaBasicExecutionRole` (que daria `logs:CreateLogGroup`, ignorando a retenção gerenciada pelo Terraform). Nunca reintroduzir uma managed policy ampla "para simplificar".
- **Escopo por prefixo de path dentro do mesmo bucket, entre roles diferentes**: `glue_details_s3` escreve só em 4 prefixos específicos de SOT (`details_movie`, `details_tv`, `watch_providers_movie`, `watch_providers_tv`) — não toca nos prefixos que `glue_etl`/`glue_agg` escrevem no mesmo bucket. Cada role só alcança o que o seu próprio job grava.
- **Glue Catalog restrito por `database`/`table` ARN específico por role**: `glue_agg_catalog` tem `glue:DeleteTable` restrito a `database/unified` + `table/unified/*` — coerente com o AGG sendo o job que recria a tabela SPEC. `glue_details_catalog` também tem `glue:DeleteTable` (statement `DeleteCtasTempTable`), restrito às suas próprias `database`/`table` (`db_movie`/`db_tv`) — necessário porque `resolve_matched_ids_for_changed_ids` usa `ctas_approach=True` (coluna `ARRAY_AGG`), e o awswrangler cria e depois apaga uma tabela temporária no Glue Catalog para toda query CTAS. Mesmo padrão de escopo mínimo nas duas roles: nunca o catalog inteiro, só as databases/tables que o próprio job usa.
- **Trust policy da role de backfill restrita por repositório *e* branch** (`iam_backfill.tf`: `dev→develop`, `prod→main`), mais estrita que a role de CI/CD — existe porque o backfill manual antes reusava a role de CI/CD inteira (excesso de privilégio corrigido, documentado em `infra/docs/iam.md`).
- **`Resource = "*"` só onde a action da AWS genuinamente não suporta permissão em nível de recurso** — e sempre com comentário explicando isso no `.tf`, não por omissão: `cloudwatch:PutMetricData`, `s3:ListAllMyBuckets`/`GetBucketLocation` (discovery), `logs:DescribeLogGroups`, ações `Create*`/de descoberta do Lightsail (`CreateInstances`, `Get*`). Esse é o padrão a seguir quando uma action nova também não suportar ARN — comentar o motivo, não deixar o wildcard falando por si.

## Lacunas encontradas — avaliar risco x esforço antes de agir

- **`glue_shared_base` (`GlueSparkTempObjects`)**: `s3:PutObject`/`GetObject`/`DeleteObject` no `Resource = "arn:aws:s3:::*/*aws-glue-*/*"` — isso é um wildcard de **bucket** (o `*` inicial), não só de path; tecnicamente permite tocar objetos em **qualquer bucket da conta**, de qualquer projeto, desde que o caminho contenha a substring `aws-glue-*`. Está anexado às 4 roles Glue (ETL, DQ, AGG, Details) via `glue_shared_base`. O comentário do Terraform justifica como "necessário para o runtime Glue" (scratch space do Spark), mas o escopo é mais amplo do que restringir a buckets que começam com `aws-glue-` — hoje é aceitável porque a conta não tem outros buckets com esse padrão de nome, mas é um risco latente se um bucket de outro projeto/conta compartilhada vier a colidir com o padrão. Não é urgente corrigir sozinho; avaliar junto de qualquer revisão maior de IAM.
- **Lightsail agent (`lightsail_agent_policy`, statement `S3AthenaTemp`, só prod)**: `GetObject`/`PutObject`/`ListBucket`/`GetBucketLocation` no bucket TEMP **inteiro** (`arn:aws:s3:::${s3_bucket_temp}` + `/*`), quando o uso real declarado é só o prefixo `${prefix}/athena/lightsail_ia/*` (o próprio output `lightsail_athena_s3_output` do Terraform aponta pra esse prefixo). Hoje o FilmBot consegue ler/escrever também nos prefixos de `glue_agg` (`athena/glue_agg/*`), `glue_details` (`athena/glue_details/*`, `changes/*`) e nos checkpoints de backfill (`backfill_checkpoints/*`) — nenhum dos quais o FilmBot deveria precisar tocar. É o achado com escopo de correção mais claro: restringir `Resource` ao prefixo real de uso, seguindo o mesmo padrão de escopo por prefixo já usado em `glue_details_s3`/`glue_agg_s3`.
- **Role de CI/CD (`lsg-github-actions-{env}`)**: criada à mão no Console com `AdministratorAccess` e fora do Terraform (decisão consciente — evita a circularidade de uma role gerenciada pelo próprio Terraform que ela executa; ver `infra/docs/iam.md`). O risco é aberto de propósito; mitigar restringindo o `sub` do trust ao repositório (e, se possível, às branches) e reavaliando se o repositório aceitar PRs de forks ou colaboradores externos.

## Role de CI/CD — fora do Terraform

A role que o GitHub Actions assume para rodar o `terraform apply/destroy` (`lsg-github-actions-{env}`) é criada **manualmente** em cada conta, com `AdministratorAccess`, e não existe em nenhum `.tf` (o Terraform só monta o ARN dela no `kms.tf`, via `cicd_role_name` de `infra/config/project.json`). Não há mais policies `cicd_*`, bootstrap com `-target`, `terraform_data.cicd_policies_ready` nem polling de propagação: como a role já existe e tem acesso total, um recurso novo nunca falha por falta de permissão de CI/CD.

Consequência prática: **criar ou alterar um serviço AWS não exige tocar em nenhuma policy de CI/CD**. O privilégio mínimo continua valendo para as roles de serviço (Lambda, Glue, backfill, EventBridge) e para o IAM user do agente do FilmBot — essas continuam gerenciadas pelo Terraform.

## Processo ao adicionar, alterar ou remover um serviço AWS

**Adicionar um serviço novo:**
1. Role do próprio serviço: seguir os padrões já documentados (nomear via `local.envs.*`, policy customizada de escopo mínimo) — ver `especialista-infraestrutura-terraform`.
2. Permissão de CI/CD: nada a fazer — a role de CI/CD é `AdministratorAccess` e fica fora do Terraform (ver seção acima).
3. Rodar `terraform plan` localmente antes de depender do CI/CD para validar que a policy nova não quebra o apply.

**Alterar um serviço existente:**
- Se a mudança não exige uma permissão IAM nova, não há nada a fazer em IAM.
- Se exige (ex.: um job passa a escrever num bucket que antes só lia), ampliar a policy inline do próprio serviço pelo escopo mínimo necessário — prefixo específico, nunca o bucket inteiro (ver achado #2 em "Lacunas encontradas" como contra-exemplo do que evitar).

**Remover um serviço:**
- Apagar os recursos `.tf` do serviço (role, policy inline, attachment) e as chaves correspondentes em `local.envs`/`local.component_tags`.

## Regras práticas ao conceder permissão nova

- Nunca `Resource = "*"` a menos que a action realmente não suporte escopo por recurso — nesse caso, sempre comentar no `.tf` por que, seguindo o padrão de `cloudwatch:PutMetricData`.
- Bucket compartilhado por múltiplas roles: escopar por prefixo de path específico, nunca conceder acesso ao bucket inteiro por conveniência — usar `glue_details_s3`/`glue_agg_s3` como referência, não o achado #2 acima como precedente.
- Trust policy de role nova assumida via OIDC do GitHub Actions: restringir por repositório **e** branch sempre que a role não precisar rodar a partir de qualquer branch — seguir `iam_backfill.tf` (a role de CI/CD não serve de exemplo: é manual e restrita só por repositório).
- `iam:PassRole` novo: sempre acompanhado de `Condition iam:PassedToService` restringindo a quais serviços a role pode ser passada.
- Ao revisar um PR que adiciona uma policy: comparar contra o padrão de escopo já usado por roles do mesmo tipo (outro job Glue, outra Lambda) antes de aceitar um `Resource` mais amplo "só para não travar agora".
- Serviço AWS novo/alterado/removido: seguir o processo da seção "Processo ao adicionar, alterar ou remover um serviço AWS" acima.
