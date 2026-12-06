# 0. Pipeline CI/CD — Documentação do Fluxo

## Visão Geral

A cada push, o pipeline executa:

1. **Qualidade**: lint, type check, segurança e cobertura de testes
2. **Infraestrutura**: provisiona ou destrói os recursos AWS via Terraform
3. **Deploy**: publica o FilmBot no Lightsail
4. **Promoção**: cria PRs automáticos entre branches (`feature → develop → main`)
5. **Qualidade contínua**: análise de código no SonarQube Cloud (só na `main`)

Dois workflows são independentes do `_pipeline.yml`:

- `lightsail_scheduler.yml` — destrói e recria a instância Lightsail de prod para economizar custo (o FilmBot não existe em dev). É disparado por `workflow_dispatch`, chamado pelo EventBridge; também aceita disparo manual.
- `backfill.yml` — disparado manualmente para reprocessar dados históricos. O ambiente é resolvido pelo branch selecionado.

---

## Diagrama de Fluxo

```mermaid
flowchart TD
    PUSH["Push / workflow_dispatch"]

    PUSH -->|feature/*, develop ou main| TEST["test.yml\nQuality gates"]
    PUSH -->|develop ou main| TF["terraform.yml\nTerraform apply/destroy"]

    TEST --> PR_FEAT["pr_auto.yml\nPR: feature → develop"]
    TEST -->|main branch, se passar| SONAR["sonar.yml\nSonarQube Cloud (paralelo ao Terraform)"]
    TF -->|develop branch| PR_ENV["pr_auto.yml\nPR: develop → main"]
    TF -->|main branch| DEPLOY["deploy_lightsail.yml\nDeploy app"]

    EB["EventBridge (API Destination)\nstart/stop prod"] --> SCHED["lightsail_scheduler.yml\nLiga/desliga Lightsail (destroy/create)"]
    MANUAL2["workflow_dispatch manual (prod)"] --> SCHED
    SCHED -->|action=start| DEPLOY2["deploy_lightsail.yml\nReidrata a instância"]

    MANUAL["workflow_dispatch manual"] --> BACKFILL["backfill.yml\nBackfill sob demanda (ambiente por branch)"]
```

---

## Triggers

| Evento | Branch | Workflows executados |
|---|---|---|
| `push` | `feature/*` | test → PR feature→develop |
| `push` | `develop` | test → terraform (dev) → PR develop→main (o deploy do FilmBot fica sempre "skipped": não existe em dev) |
| `push` | `main` | test → terraform (prod) → deploy (prod, se a instância estiver ligada); em paralelo ao terraform, test → sonar |
| `workflow_dispatch` | — | terraform (dev **ou** prod) → deploy só se o ambiente for prod |
| `workflow_dispatch` (`lightsail_scheduler.yml`) | — | liga/desliga de prod (`action=start`/`stop`), pela EventBridge ou manual |
| `workflow_dispatch` (`backfill.yml`) | — | backfill sob demanda; `main`→prod, `develop`→dev |

---

## Workflows

### `_pipeline.yml` — Orquestrador

Chama os demais workflows na ordem certa com `needs:` e condicionais de branch. O job `resolve-env` resolve o ambiente uma única vez (`develop`→dev, `main`→prod, `workflow_dispatch`→escolha manual); a seleção dos secrets `_DEV`/`_PROD` continua em cada job, porque secrets não devem transitar por outputs.

O job `test` roda nas 3 branches, e não só em `feature/*`: o PR automático `develop`→`main` só valida sintaxe Terraform, então sem isso uma regressão de cobertura introduzida depois da branch de feature chegaria em `main` sem alarme. Em `develop`/`main`, `terraform` (e em cascata o deploy e o PR) e `sonar` esperam o `test` passar; os dois seguem em paralelo entre si.

### `test.yml` — Quality Gates

Em `main`, publica o `coverage.xml` como artifact para o `sonar` reaproveitar.

| Etapa | Ferramenta | Comportamento |
|---|---|---|
| Lint | Ruff | **Bloqueia** |
| Cobertura | pytest-cov (`--cov-fail-under=100`) | **Bloqueia** |
| Type check | mypy | Aviso |
| Segurança do código | Bandit | Aviso |
| Vulnerabilidades em dependências | Safety | Aviso |

### `terraform.yml` — Infraestrutura

**Entrada:** `environment` (`dev`/`prod`). **Saída:** `was_destroyed` (impede o deploy).

**`infra/config/destroy_config.json`** (`{ "dev": false, "prod": false }`) decide se o próximo push no ambiente executa `terraform destroy` em vez de `apply`. O valor **não é revertido sozinho**: depois de destruir, volte para `false` e faça novo push para reaplicar.

Pontos de design:

- `validate` e `fmt -check` **bloqueiam**; TFLint e Checkov só avisam.
- A role do CI (`lsg-github-actions-{env}`) é criada à mão no Console, fora do state (ver `infra/docs/iam.md`), então o destroy não a apaga nem perde permissões no meio do run.
- **Concorrência:** `concurrency: terraform-{environment}` (`cancel-in-progress: false`) enfileira runs do mesmo ambiente em vez de rodá-los em paralelo contra o mesmo state; dev e prod não se bloqueiam.
- **Force-unlock em cancelamento** (`if: cancelled()`): cancelar um run no meio do terraform mata o processo sem liberar o lock do DynamoDB e travaria o próximo run com "Error acquiring the state lock". O step lê o ID do lock direto da tabela (nunca hardcoded) e roda `terraform force-unlock`; sem lock, é no-op.

Os secrets `aws-statefile-s3-bucket` e `aws-lock-dynamodb-table` alimentam só o `terraform init -backend-config`.

### `pr_auto.yml` — PR Automático

Cria ou atualiza o PR de promoção: `feature/*` → `develop`, `develop` → `main`. Em `feature/*` roda antes `terraform validate -backend=false` e `fmt -check`; em `develop` esses checks são pulados porque o `terraform.yml` já os executou.

### `sonar.yml` — SonarQube Cloud

Chamado só em push na `main`, depois do `test` e em paralelo ao `terraform` (o Sonar não atrasa o deploy). Reaproveita o `coverage.xml` do `test`, sem rodar o pytest de novo.

- **Só `main`:** o plano Free analisa de forma contínua uma única branch, a principal do projeto Sonar; qualquer outra aparece como "Not analyzed"/"Upgrade" (não é bug). Por isso não decora PRs.
- **Informativo:** não usa `sonar.qualitygate.wait=true`, então o Quality Gate nunca falha o job — o plano Free não permite quality profile customizado, e convém calibrar o volume de achados antes de torná-lo bloqueante.

### `deploy_lightsail.yml` — Deploy do FilmBot

Publica o Streamlit na instância Lightsail por SSH. Roda só para prod, no `_pipeline.yml` (após o terraform) ou pelo `lightsail_scheduler.yml` quando a ação é `start`, que reidrata a instância recém-criada do zero (bootstrap completo, não snapshot). Se a instância estiver destruída (fora da janela agendada), o step "Check instance state" pula o deploy com warning sem falhar o pipeline.

Comportamento: lê os outputs do Terraform (nenhuma variável do app é hardcoded no workflow) e valida que não estão vazios; cria o `.env` da aplicação e o `.env.caddy` (domínio fixo de prod, sem o qual o Caddy não sobe); no **primeiro deploy** faz clone, venv e os serviços systemd (app + Caddy como proxy HTTPS), e nos **updates** faz pull, pip install e restart; cria um swap de 1 GB (o bundle `micro_3_0` sofreria OOM no `pip install`); falha se algum serviço ficar inativo e confirma com um health check no IP público.

### `lightsail_scheduler.yml` — Liga/Desliga o Lightsail

Exclusivo de prod. O Lightsail cobra o bundle igual com a instância `running` ou `stopped` (confirmado em fatura real), então parar não economiza nada; o workflow **destrói e recria** a instância via `terraform destroy/apply -target`. O FilmBot só é usado nos fins de semana: a instância existe de sábado 08:00 a segunda 00:00 BRT.

**Disparo:** não há `schedule:` nativo do GitHub; duas regras EventBridge (`infra/lightsail_scheduler_trigger.tf`) chamam a API do GitHub com `action=stop` (todo dia 00:00 BRT; de segunda a sexta é no-op) e `action=start` (sábado e domingo 08:00 BRT). O custo e o racional estão em `infra/docs/recursos.md` e `infra/docs/pipeline.md`.

- O `-target` cobre a instância, as portas, o attachment do IP e o key pair, e **nunca** `aws_lightsail_static_ip.filmbot`: desanexar o IP não o deleta, então ele é sempre reanexado à instância nova e o domínio no registro.br é cadastrado uma única vez.
- Mesmo `concurrency: terraform-prod` do `terraform.yml`, serializando com qualquer apply/destroy completo, e o mesmo force-unlock em cancelamento.
- **Para saber:** um `terraform apply` completo disparado por push em `main` recria a instância se ela estiver destruída, ou seja, um deploy de código pode religar o servidor fora da janela. Não é falha do agendamento; o `stop` das 00:00 BRT limita o vazamento a ~24 h.

### `backfill.yml` — Backfill Manual

O ambiente é resolvido pelo branch de "Use workflow from" (`main`→prod, `develop`→dev; outro branch falha antes de configurar credenciais). Autentica por OIDC com a role de backfill dedicada, de privilégio mínimo (`AWS_ASSUME_ROLE_ARN_BACKFILL_{DEV|PROD}`, ver `infra/docs/iam.md`), com as variáveis dos recursos montadas como `<project_prefix>-…-<ambiente>`. `timeout-minutes: 360`.

| Input | Descrição |
|---|---|
| `table_group` | `historico`, `referencias`, `changes`, `traducao` ou `data_quality` |
| `start_year` / `end_year` | Intervalo de anos (ignorados em `referencias` e `changes`; `end_year` vazio = ano atual) |
| `modo` | `normal`, `reprocessar_tudo` (só `historico` e `referencias`) ou `zerar_tentativas` (só `traducao`). O formulário é estático, então o passo `Validate mode` rejeita antes de qualquer acesso à AWS o modo que não vale para o grupo |

Os scripts, os modos, o checkpoint, a retomada por exit 75 (renovação da credencial OIDC em até 6 tentativas, alinhadas ao timeout de 360 min), o AGG local, a notificação e o step summary estão documentados em [`scripts/scripts.md`](../scripts/scripts.md). Do lado do workflow:

- Um step separado mascara (`::add-mask::`) os valores do secret unificado antes do backfill. É a última camada contra vazar a chave do TMDB no log público do Actions (o código já mascara na origem) e fica à parte porque o `::add-mask::` não pode sair pelo stdout do script, que o `tee` gravaria em `$LOG_FILE`, de onde sai o step summary.
- O laço de retry grava `Tentativa N/M...` no log, e `scripts/summarize_llm_usage.py` soma o uso do LLM entre as tentativas.
- Se o grupo falhar por outro motivo ou esgotar as tentativas, dispare o workflow de novo: ele retoma do checkpoint.

---

## Promoção de Branches

```
feature/minha-feature  →  develop  →  main
        (PR automático após testes)   (PR automático após terraform dev)
```

O merge ainda exige aprovação manual.

---

## Secrets e Variáveis

| Secret | Ambiente | Uso |
|---|---|---|
| `AWS_ASSUME_ROLE_ARN_DEV` / `_PROD` | dev / prod | OIDC — role de CI/CD (`_pipeline.yml`) |
| `AWS_ASSUME_ROLE_ARN_BACKFILL_DEV` / `_PROD` | dev / prod | OIDC — role de backfill (`backfill.yml`) |
| `AWS_STATEFILE_S3_BUCKET_DEV` / `_PROD` | dev / prod | Backend Terraform (estado) |
| `AWS_LOCK_DYNAMODB_TABLE_DEV` / `_PROD` | dev / prod | Lock do estado Terraform |
| `AWS_FILMBOT_SECRET_ARN_DEV` / `_PROD` | dev / prod | ARN do segredo unificado no Secrets Manager |
| `NOTIFICATION_EMAIL` | ambos | E-mails de alerta da infra |
| `INFRACOST_API_KEY` | ambos | Estimativa de custo no PR |
| `SONAR_TOKEN` | ambos | Autenticação do `sonar.yml` |

---

## Troubleshooting

| Problema | Causa provável | Solução |
|---|---|---|
| Terraform apply falha com "Access Denied" | A role OIDC `lsg-github-actions-{env}` (criada à mão) está sem `AdministratorAccess`, ou o secret `AWS_ASSUME_ROLE_ARN_{ENV}` aponta para outra role | `aws iam list-attached-role-policies --role-name lsg-github-actions-{env}` e confira o ARN do secret |
| Deploy Lightsail pulado com warning | Instância de prod destruída pelo scheduler, fora da janela | Dispare `lightsail_scheduler.yml` com `action=start` |
| `backfill.yml` falha com `AccessDenied` | A role de backfill não tem a permissão do `table_group` escolhido | Veja o `eventName` negado no CloudTrail e ajuste a policy em `infra/iam_backfill.tf` |
| `terraform destroy` rodou sem querer | Flag `true` em `destroy_config.json` não revertida | Volte para `false` e faça push |
