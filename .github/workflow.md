# 0. Pipeline CI/CD — Documentação do Fluxo

## Visão Geral

O pipeline automatiza as seguintes etapas a cada push no repositório:

1. **Qualidade**: lint, type check, segurança e cobertura de testes
2. **Infraestrutura**: provisiona ou destrói recursos AWS via Terraform
3. **Deploy**: publica a aplicação FilmBot no Lightsail
4. **Promoção**: cria PRs automáticos entre branches (`feature → develop → main`)
5. **Qualidade contínua**: análise de código via SonarQube Cloud (só na branch `main`)

Além do fluxo automático acima, dois workflows são independentes do `_pipeline.yml`:

- `lightsail_scheduler.yml` — liga/desliga (destroy/create real, não só stop/start) a instância Lightsail de prod para economizar custo (FilmBot não existe em dev). Roda por `schedule` (cron): liga e desliga automaticamente. Também aceita `workflow_dispatch` manual.
- `backfill.yml` — disparado manualmente (`workflow_dispatch`), para reprocessar dados históricos sob demanda. O ambiente (dev/prod) é resolvido automaticamente pelo branch selecionado ao disparar o workflow.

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

    CRON["schedule (cron: liga/desliga prod)"] --> SCHED["lightsail_scheduler.yml\nLiga/desliga Lightsail (destroy/create)"]
    MANUAL2["workflow_dispatch manual (prod)"] --> SCHED
    SCHED -->|action=start| DEPLOY2["deploy_lightsail.yml\nReidrata a instância"]

    MANUAL["workflow_dispatch manual"] --> BACKFILL["backfill.yml\nBackfill sob demanda (ambiente por branch)"]
```

---

## Triggers

| Evento | Branch | Workflows executados |
|---|---|---|
| `push` | `feature/*` | test → PR feature→develop |
| `push` | `develop` | test → terraform (dev) → PR develop→main (FilmBot não existe em dev — deploy-lightsail sempre "skipped") |
| `push` | `main` | test → terraform (prod) → deploy (prod, se a instância estiver ligada); test → sonar (SonarQube Cloud, reaproveita o `coverage.xml` do test), em paralelo ao terraform |
| `workflow_dispatch` | — | terraform (dev **ou** prod) → deploy só se ambiente resolvido for prod |
| `schedule` (`lightsail_scheduler.yml`) | — | liga/desliga a instância Lightsail de prod (cron BRT) — independente do `_pipeline.yml` |
| `workflow_dispatch` (`lightsail_scheduler.yml`) | — | liga/desliga manual de prod (`action=start`/`stop`) |
| `workflow_dispatch` (`backfill.yml`) | — | backfill sob demanda, ambiente resolvido pelo branch selecionado (`main`→prod, `develop`→dev) — independente do `_pipeline.yml` |

---

## Workflows

### `_pipeline.yml` — Orquestrador

Ponto de entrada do pipeline. Chama os outros workflows na ordem certa usando `needs:` e condicionais de branch. Um job `resolve-env` resolve o ambiente uma única vez (evitando repetir a mesma lógica nos jobs `terraform` e `deploy-lightsail`); a seleção de secrets `_DEV`/`_PROD` continua feita em cada job, pois secrets não devem transitar por outputs de job. `resolve-env` também roda em push de `feature/*` para conectar o job `test` a este hub no grafo do Actions (`needs: resolve-env`) — dependência puramente organizacional, igual à de `sonar`: `test` não consome `outputs.environment`.

O job `test` roda nas 3 branches (`feature/*`, `develop`, `main`), não só em `feature/*`: o gate de cobertura (`--cov-fail-under=100`) só reexecuta quando `test` roda, e como o PR automático do `pr_auto.yml` (`develop`→`main`) só valida sintaxe Terraform, uma regressão de cobertura introduzida depois da branch de feature podia chegar em `main` sem que nada acusasse. Em `develop`/`main`, `terraform` (e em cascata `deploy-lightsail` e `auto-pr-environment`) e `sonar` esperam `test` passar (`needs: test`) — `terraform` porque constrói e aplica na AWS o código de `app/`, `sonar` porque reaproveita o `coverage.xml` do `test` e não faz sentido analisar um commit que o gate já reprovou. `terraform` e `sonar` continuam em paralelo entre si.

**Lógica de ambiente (job `resolve-env`):**

| Branch | Ambiente |
|---|---|
| `feature/*` | `n/a` (não consumido) |
| `develop` | `dev` |
| `main` | `prod` |
| `workflow_dispatch` | escolha manual |

---

### `test.yml` — Quality Gates

Valida a qualidade do código. Executa em `feature/*`, `develop` e `main` — nas duas últimas, é o gate de `terraform` e `sonar` (e, em cascata, de `deploy-lightsail`): se falhar, nenhum deles roda.

Em `main`, ao fim do pytest, publica o `coverage.xml` como artifact `coverage-xml` (retenção de 1 dia) para o job `sonar` reaproveitar.

| Etapa | Ferramenta | Comportamento |
|---|---|---|
| Lint | Ruff | **Bloqueia** se falhar |
| Cobertura de testes | pytest-cov | **Bloqueia** se < 100% |
| Type check | mypy | Aviso (não bloqueia) |
| Segurança do código | Bandit | Aviso (não bloqueia) |
| Vulnerabilidades em deps | Safety | Aviso (não bloqueia) |

---

### `terraform.yml` — Infraestrutura

Provisiona ou destrói a infraestrutura AWS.

**Entrada:** `environment` (`dev` ou `prod`)  
**Saída:** `was_destroyed` — indica se a infra foi destruída (impede o deploy)

**`infra/config/destroy_config.json`**

Controla se o workflow deve destruir (`terraform destroy`) ou provisionar (`terraform apply`) cada ambiente:

```json
{ "dev": false, "prod": false }
```

Mudar um valor para `true` faz com que o próximo push naquele ambiente execute `terraform destroy` em vez de `terraform apply`. Após a destruição, o valor **não é revertido automaticamente** — é necessário mudar de volta para `false` e fazer novo push para reaplicar a infraestrutura.

**Etapas principais:**

1. Lê `infra/config/project.json` via `jq` — nome do wheel compartilhado, nome/prefixo da role e policies de CI/CD, key do state file (fonte única de identidade do projeto, também lida diretamente pelo Terraform)
2. Build do pacote Lambda (`infra/scripts/build_lambda_package.py`), do wheel Shared e dos wheels dos módulos Glue Python Shell listados em `glue_wheel_modules` (`infra/config/project.json`, hoje: ETL, Agg, Details) — verifica se os artefatos foram gerados; adicionar um novo módulo Glue Python Shell é só incluí-lo nesse array
3. Lê `infra/config/destroy_config.json` para decidir se destrói ou aplica — valida que o valor é `true` ou `false`
4. `terraform init` com backend S3 + DynamoDB
5. **Import da role de CI/CD** — a role `lsg-github-actions-{env}` existe fora do Terraform desde antes de virar `resource` em `iam_cicd.tf`; este step adota ela no state via `terraform import` (checa `terraform state show` antes — no-op após a primeira adoção; usa `state show` de um resource específico em vez de `state list | grep` para não depender de um pipe entre dois comandos, que sob `pipefail` podia gerar falso negativo por broken pipe e reimportar uma role já adotada). Sem isso o Terraform tentaria `CreateRole` nela, que a própria role não tem permissão de fazer contra si mesma. Pulado quando a flag de destroy é `true` (a role sai do state de propósito antes do destroy; reimportá-la exigiria `iam:GetRolePolicy`, que um destroy parcial anterior pode ter removido)
6. `terraform validate` e `terraform fmt -check` (**bloqueantes**) + TFLint e Checkov (não-bloqueantes — apenas avisos)
7. Injeta o e-mail de notificação no `.tfvars` (não é commitado no repo)
8. **Bootstrap das IAM policies** — aplica com `-target` as 6 policies do CI/CD antes do plan principal, resolvendo o problema de bootstrap (a role precisa das policies para gerenciar os recursos, mas as policies são criadas pelo mesmo Terraform). Idempotente — se as policies já existem, é um no-op. Verifica via polling (a cada 5s, timeout 60s) com `aws iam list-attached-role-policies` se as 6 policies estão de fato attachadas à role — falha o pipeline se alguma estiver ausente
9. `terraform state rm` da role e das policies/attachments do CI/CD **+** `terraform destroy` (quando a flag é `true`), **ou** `terraform plan` + Infracost + `terraform apply`. O `state rm` tira do state (sem apagar na AWS) a role `lsg-github-actions-{env}` e suas policies antes do destroy: o Terraform removeria os attachments antes da role e a própria sessão perderia as permissões, falhando no delete da role (`iam:ListInstanceProfilesForRole` negado) e deixando o run vermelho. Role e policies IAM não geram custo — apague à mão por último, se quiser a conta limpa
10. **Force-unlock automático em caso de cancelamento** (`if: cancelled()`) — cancelar o run manualmente (ex.: via GitHub UI) enquanto um step de terraform está rodando mata o processo sem ele liberar o lock do DynamoDB, travando o próximo run com "Error acquiring the state lock" mesmo sem execução concorrente real. Este step só roda quando o job foi cancelado: consulta o item de lock direto na tabela, extrai o `ID` de dentro do atributo `Info` e chama `terraform force-unlock -force <ID>` — nunca com ID hardcoded. Se não houver lock na tabela (job cancelado antes de qualquer terraform rodar), é um no-op

**Autenticação AWS:** OIDC — assume a role `lsg-github-actions-{env}` (nome configurável via `infra/config/project.json`) com políticas de privilégio mínimo gerenciadas pelo Terraform (`iam_cicd.tf`). As variáveis `cicd_statefile_s3_bucket` e `cicd_lock_dynamodb_table` são passadas via `-var` a partir dos secrets `aws-statefile-s3-bucket` e `aws-lock-dynamodb-table`.

**Concorrência:** o job `terraform` usa `concurrency: group: terraform-{environment}` (`cancel-in-progress: false`) — runs do mesmo ambiente (ex.: dois pushes seguidos em `develop`) são enfileirados em vez de rodar em paralelo contra o mesmo state; dev e prod têm grupos separados e não se bloqueiam entre si. Evita uma corrida entre o step de import (item 5) e o lock do DynamoDB quando dois runs do mesmo ambiente coincidem. Isso não cobre cancelamento manual de um run em andamento (mata o processo do terraform de qualquer forma) — para esse caso existe o step 10, força o unlock em vez de só evitar a corrida.

---

### `pr_auto.yml` — PR Automático

Cria ou atualiza um Pull Request para promover código entre branches.

**Entrada:** `branch_name` (branch de origem)

| Branch de origem | Branch de destino |
|---|---|
| `feature/*` | `develop` |
| `develop` | `main` |

Antes de criar o PR, executa `terraform validate -backend=false` e `terraform fmt -check` — apenas em branches `feature/*`. Em `develop`, esses checks são pulados porque o `terraform.yml` já os executou antes do auto-pr ser chamado.

---

### `sonar.yml` — Análise de Qualidade (SonarQube Cloud)

Chamado pelo `_pipeline.yml` (job `sonar`) apenas em push na branch `main` (ou `workflow_dispatch` a partir dela), depois de `test` passar (`needs: test`) e em paralelo ao job `terraform` — Terraform provisiona infra e Sonar analisa código-fonte, nenhum dos dois depende do outro (ambos esperam só `test`), então o Sonar não atrasa o deploy. Se `test` falhar, o Sonar não roda.

**Entrada:** secret `sonar-token` (repassado pelo `_pipeline.yml` a partir de `SONAR_TOKEN`).

**Por que só `main`:** o plano Free do SonarQube Cloud analisa de forma contínua **uma única branch** — a marcada como "principal" no projeto Sonar, travada na branch default do GitHub (`main` neste repo). Tentar analisar qualquer outra branch (`develop`, por exemplo) é recurso pago — no dashboard do Sonar ela aparece como "Not analyzed", atrás de um selo "Upgrade". Por isso este workflow não decora Pull Requests: isso exigiria o evento `pull_request`, que o `_pipeline.yml` não escuta.

**Etapas principais:**

1. Checkout com `fetch-depth: 0` (histórico completo — necessário para blame/new code period do Sonar)
2. `actions/download-artifact` — baixa o artifact `coverage-xml` (gerado pelo `test.yml` no mesmo run) para a raiz do workspace, onde `sonar.python.coverage.reportPaths` espera o `coverage.xml`. Não roda pytest nem instala dependências: a cobertura no Sonar é exatamente a do gate de 100% do `test.yml`, sem uma segunda execução da suíte
3. `SonarSource/sonarqube-scan-action` — lê `sonar-project.properties` (raiz do repo: `sonar.sources=app,scripts`, `sonar.tests=test`) e envia a análise pro SonarQube Cloud

**Informativo, não bloqueante:** não usa `sonar.qualitygate.wait=true` — o job nunca falha por causa do Quality Gate do Sonar, mesmo padrão dos steps de aviso do `test.yml` (mypy/Bandit/Safety). Motivo: o plano Free não permite quality profile customizado (fica preso ao perfil padrão "Sonar way"), então convém calibrar o volume de achados antes de considerar torná-lo bloqueante.

---

### `deploy_lightsail.yml` — Deploy da Aplicação

Publica a aplicação Streamlit (FilmBot) na instância Lightsail via SSH. No `_pipeline.yml`, o job `deploy-lightsail` executa só quando o ambiente resolvido é `prod` — FilmBot não existe em dev (ver `infra/lightsail_ia.tf`), então um push em `develop` sempre resolve esse job como "skipped". Se a instância de prod estiver destruída no momento do push (fora da janela agendada), o step "Check instance state" pula o deploy com warning, sem falhar o pipeline. Também é chamado por `lightsail_scheduler.yml` (job `deploy-app`), sempre que a ação foi `start` — reidrata a instância recém-criada do zero após cada ciclo de liga (agendado ou manual).

**Entrada:** `environment` (mantido na interface do `workflow_call` por estabilidade, mas na prática só é chamado com `prod`)

**Etapas principais:**

1. Lê `infra/config/project.json` via `jq` — `app_name`, `app_display_name`, `app_folder`, `statefile_key` (por padrão `filmbot`/`FilmBot`/`lightsail_ia`)
2. Lê outputs do Terraform (IP, chave SSH, credenciais AWS do agente, nome da instância, log group do CloudWatch, ARN do Secrets Manager, `ATHENA_S3_OUTPUT`/`GLUE_DATABASE`/`SPEC_TABLE`) — valida que nenhum output crítico está vazio
3. Verifica o estado da instância via `aws lightsail get-instance` — se não estiver `running` (ex: destruída pelo scheduler, fora da janela agendada), **pula os steps de deploy** com warning (mas ainda exibe a URL do app no final)
4. Configura SSH com retry (até 30 tentativas, intervalo de 10s) — falha o pipeline se SSH não ficar disponível em 5 minutos
5. Cria `.env` na instância com variáveis de ambiente da aplicação (credenciais AWS, ARN do Secrets Manager, Athena, Glue, CloudWatch) — todas lidas dos outputs do Terraform, nenhuma hardcoded no workflow — verifica via SSH se o arquivo foi criado
6. Cria `.env.caddy` na instância com `FILMBOT_DOMAIN=filmbot.lsgalvao.com.br` (domínio fixo — este workflow só é chamado para prod). O `Caddyfile` lê essa variável via `{$FILMBOT_DOMAIN}` (`EnvironmentFile=.env.caddy` no `caddy.service`) — sem esse arquivo o Caddy não sobe
7. Deploy por SSH (`app_name`/`app_folder` passados como variáveis de ambiente da sessão SSH, branch fixa `main`):
   - Cria um swap de 1GB (`fallocate`/`mkswap`/`swapon`, idempotente) antes de instalar dependências — necessário no bundle `micro_3_0` para o `pip install`/app não sofrerem OOM kill; aplicado em qualquer bundle
   - Instala o Caddy como proxy reverso HTTPS (se ainda não instalado)
   - **Primeiro deploy**: clone do repo (URL derivada de `${{ github.repository }}`), venv, systemd services (`<app_name>` + `caddy`)
   - **Updates**: git pull, pip install, restart de ambos os services
   - Verifica se os serviços `<app_name>` e `caddy` estão ativos (`systemctl is-active`) — falha o pipeline se algum estiver inativo
8. Health check — aguarda 30s e faz `curl` no IP público para confirmar que o app está respondendo
9. Exibe a URL do app (`app_display_name`) no log e no Job Summary (clicável)

---

### `lightsail_scheduler.yml` — Liga/Desliga o Lightsail (custo)

Workflow independente do `_pipeline.yml`, exclusivo de prod (FilmBot não existe em dev). Substitui o antigo Lambda + EventBridge (`lightsail_scheduler.tf`, removido) — o Lightsail cobra a mesma tarifa do bundle tanto em `running` quanto em `stopped` (confirmado via fatura AWS real), então só parar a instância não economizava nada. Este workflow **destrói e recria** a instância via `terraform apply`/`destroy -target`, o que de fato zera a cobrança fora da janela de uso.

**Triggers:**

| Trigger | Ação |
|---|---|
| `workflow_dispatch` (`action=stop`, `triggered_by=aws`) | desligar — regra EventBridge `cron(0 3 * * ? *)` (00:00 BRT, todos os dias; de segunda a sexta é no-op) |
| `workflow_dispatch` (`action=start`, `triggered_by=aws`) | ligar — regra EventBridge `cron(0 11 ? * SAT,SUN *)` (08:00 BRT, só sábado e domingo) |
| `workflow_dispatch` (`action`: start\|stop) | manual, disparado a partir de `main` |

Sem trigger `schedule:` nativo do GitHub — as duas regras EventBridge (`infra/lightsail_scheduler_trigger.tf`) chamam a API do GitHub. O FilmBot só é usado nos fins de semana: a instância existe de sábado 08:00 a segunda 00:00 BRT.

**Etapas principais:**

1. Checkout + step `resolve` decide `environment`/`action`: sempre resolve `prod` (falha se disparado de outro branch), `action` vem sempre do input do `workflow_dispatch` (preenchido pela EventBridge ou manualmente)
2. Lê `infra/config/project.json` via `jq` — `statefile_key`
3. Autenticação AWS via OIDC (secrets `_PROD`) + `terraform init`
4. `terraform destroy -target` (ação `stop`) **ou** `terraform apply -target` (ação `start`), sempre sobre `aws_lightsail_instance.filmbot`, `aws_lightsail_instance_public_ports.filmbot`, `aws_lightsail_static_ip_attachment.filmbot` (+ `aws_lightsail_key_pair.filmbot` no apply) — **nunca** `aws_lightsail_static_ip.filmbot`, que fica de fora do `-target` em ambas as direções
5. Force-unlock automático em caso de cancelamento (`if: cancelled()`) — mesmo padrão do `terraform.yml`
6. Job `deploy-app`: chama `deploy_lightsail.yml` via `uses:`, só quando a ação foi `start` e o job anterior teve sucesso — reidrata a instância recém-criada do zero (bootstrap completo, não snapshot)

**Por que destroy/create e não stop/start:** o Lightsail conta o bundle como usado (`BundleUsage` na fatura) tanto parado quanto rodando — a fatura de um mês inteiro com o scheduler antigo (stop/start) mostrou a mesma quantidade de horas cobradas de um mês sem nenhum desligamento. Destruir a instância de fato remove essas horas da fatura.

**Por que o IP estático nunca é destruído:** `aws_lightsail_static_ip.filmbot` (`infra/lightsail_ia.tf`, `local.lightsail_prod_enabled`) é um recurso independente da instância no Lightsail — desanexar não o deleta, só marca como "unattached" (taxa de US$ 0,005/h se ficar assim por mais de 1h — como a instância fica destruída boa parte do tempo, isso é cobrado nessas horas: US$ 1,24 em out/2026, com a agenda antiga de 8h/dia destruída; com a agenda de fim de semana o IP fica parado ~600h/mês, ver `infra/docs/recursos.md`). Ao nunca incluí-lo no `-target`, o mesmo IP é sempre reanexado à instância nova, e o domínio `filmbot.lsgalvao.com.br` no registro.br é cadastrado uma única vez.

**Concorrência:** `concurrency: group: terraform-prod` — mesmo group usado pelo job `terraform` de `terraform.yml` para prod, serializando com qualquer apply/destroy completo disparado por push em `main`.

**Comportamento a saber:** `lightsail_instance_enabled` permanece `true` por padrão (o liga/desliga é feito via `-target`, não por essa variável) — um `terraform apply` completo disparado por um push normal em `main` recria a instância se ela estiver destruída no momento. Ou seja, um deploy de código pode religar o servidor fora da janela agendada (num dia útil, por exemplo); não é uma falha do cron. O desligar diário às 00:00 BRT (no-op quando a instância já está destruída) a derruba na próxima meia-noite, limitando o vazamento a ~24h.

---

### `backfill.yml` — Backfill Manual

Workflow independente do `_pipeline.yml`, disparado apenas manualmente (`workflow_dispatch`) para reprocessar dados históricos sob demanda. O ambiente é resolvido **automaticamente pelo branch** selecionado em "Use workflow from": `main` → prod, `develop` → dev, qualquer outro branch falha o workflow antes de configurar credenciais AWS.

**Entradas:**

| Input | Obrigatório | Default | Descrição |
|---|---|---|---|
| `table_group` | sim | — | Grupo de tabelas a atualizar (choice) |
| `start_year` | sim | `2000` | Ano inicial (ignorado para `referencias`) |
| `end_year` | não | vazio (= ano atual) | Ano final (ignorado para `referencias`) |
| `modo` | sim | `normal` | Modo de execução (choice). O formulário do `workflow_dispatch` é estático (não esconde opções conforme o `table_group`), então o passo `Validate mode` rejeita, antes de qualquer acesso à AWS, o modo que não vale para o grupo escolhido. `normal`: fluxo padrão do grupo. `reprocessar_tudo` (só `historico` e `referencias`): com `historico` recoleta o discover, rebusca details/watch providers no TMDB e retraduz via LLM o que não é pt-BR nativo (details e `name_pt` de configuration), mantendo a tradução antiga se o LLM falhar; poda de details/watch providers os ids que não estão no discover de nenhum ano (estágio `poda`); títulos com 404 no TMDB são removidos e os registros não rebuscados são listados ao final (`ERROR` no step summary); ignora o checkpoint de um run normal e retoma o de um run `reprocessar_tudo` com o mesmo range (modo gravado no checkpoint); exporta `BACKFILL_REPROCESS_ALL`. `zerar_tentativas` (só `traducao`): zera `*_translation_attempts` das linhas ainda pendentes (`*_needs_translation`) de overview, tagline e keywords e as retenta uma vez nesta execução — para linhas que esgotaram o teto de tentativas (p.ex. numa queda do LLM) e que o backfill normal não retenta mais; não retraduz o que já está traduzido; exporta `BACKFILL_RESET_ATTEMPTS` e usa checkpoint próprio (`mode=reset_attempts`). Os dois modos são exclusivos por construção (um único input) |

**Grupos de tabelas (`table_group`) e script executado:**

| `table_group` | Script | Serviço AWS |
|---|---|---|
| `historico` | `scripts/backfill_historico.py` (encadeia `backfill_discover.py` e `backfill_enriquecimento.py` no mesmo processo) | S3 / Glue Catalog (direto) |
| `referencias` | `scripts/backfill_referencias.py` | S3 / Glue Catalog (direto) |
| `changes` | `scripts/backfill_changes.py` | S3 / Glue Catalog (direto) |
| `traducao` | `scripts/backfill_traducao.py` | S3 (direto) |
| `data_quality` | `scripts/backfill_data_quality.py` | Glue Data Quality |

`discover` e `detalhes_e_providers` deixaram de ser opções do workflow: rodam só como estágios do `historico`. Os scripts continuam existindo e testados.

**Etapas principais:**

1. Checkout + resolve o ambiente a partir do branch (`main`→prod, `develop`→dev, outro branch → falha)
2. Lê `infra/config/project.json` via `jq` — `project_prefix`
3. Autenticação AWS via OIDC — assume `AWS_ASSUME_ROLE_ARN_BACKFILL_DEV` ou `AWS_ASSUME_ROLE_ARN_BACKFILL_PROD` conforme o ambiente resolvido (role dedicada e de privilégio mínimo, separada da role de CI/CD usada pelo `_pipeline.yml` — ver `infra/docs/iam.md`)
4. Setup Python 3.12, instala `boto3` e `tzdata` (e `scripts/requirements_backfill.txt` em todo `table_group` exceto `data_quality`)
5. **Mascara os segredos do Secrets Manager** (step `Mask secrets from Secrets Manager`, antes do backfill): lê o secret unificado (`FILMBOT_SECRET_ARN`, mesma permissão `GetSecretValue` que os scripts já usam) e emite `::add-mask::` para cada valor string com 8+ caracteres. O repositório é público e o log do Actions também; a chave do TMDB viaja como parâmetro de query e a mensagem de qualquer exceção do `requests` a carrega (vazou num run de dev). É a última camada — o código já mascara na origem (`shared_utils.secret_redaction`) — e fica num step separado porque o `::add-mask::` não pode sair no stdout do script: o `tee` o gravaria em `$LOG_FILE`, de onde sai o step summary
6. Executa o script correspondente ao `table_group` escolhido, com todas as variáveis de ambiente dos recursos AWS montadas dinamicamente como `<project_prefix>-...-<ambiente>` / `<project_prefix>_..._<ambiente>` (ex.: `tmdb-glue-details-dev`, `db_tmdb_movie_prod`) — prefixo lido de `infra/config/project.json`, ambiente resolvido pelo branch

`timeout-minutes: 360` — backfills históricos podem levar horas dependendo do volume de dados.

**Retomada automática após expiração de credencial:**

A sessão AWS assumida via OIDC dura 1h (padrão da action `configure-aws-credentials`), mas backfills como `historico` podem levar várias horas. Em vez de esticar a duração da sessão, o step "Run backfill" trata isso com dois mecanismos complementares:

- **Retry em bash**: os scripts que iteram por ano (`backfill_historico.py` — via `backfill_discover.py` e `backfill_enriquecimento.py` —, `backfill_data_quality.py`, `backfill_traducao.py`) detectam `ExpiredTokenException` e saem com `exit code 75` (`scripts/backfill_shared.py`). Um laço `while` no step captura esse código, renova a credencial inline via OIDC (`assume-role-with-web-identity`, nova sessão de 1h) e roda o script de novo — até `max_tentativas=6`, alinhado ao `timeout-minutes: 360` (~6 sessões de 1h). Qualquer outro código de saída propaga a falha imediatamente, sem retry. (`backfill_referencias.py` não itera por ano e nunca sai com 75 — para ele o laço roda uma única vez.)
- **Checkpoint em S3**: cada reinício acima é um processo Python novo, sem memória do progresso anterior. Para não refazer trabalho já concluído, esses mesmos scripts persistem as unidades (`tipo:ano`) já processadas com sucesso em `s3://{S3_BUCKET_TEMP}/tmdb/backfill_checkpoints/{table_group}.json` a cada unidade concluída, e leem esse checkpoint no início para pular direto para as pendentes. O checkpoint é apagado ao final de um backfill sem falhas pendentes. `backfill_traducao.py` usa adicionalmente `S3_BUCKET_SOT` para ler/escrever os parquets reais — separado do checkpoint.

O laço também grava `Tentativa N/M...` no `$LOG_FILE` antes de cada execução. Como o contador de uso do LLM zera a cada processo, o step chama `scripts/summarize_llm_usage.py < "$LOG_FILE"` ao final (log pela entrada padrão, sem caminho na linha de comando) e, com 2+ tentativas, acrescenta ao step summary a seção "LLM (soma de N tentativas)" (chamadas, tokens, custo e falhas somados). Com uma tentativa só não escreve nada, e uma falha ao somar não derruba o backfill (só um `::warning::`).

Se o `table_group` escolhido falhar por outro motivo (não expiração de credencial) ou esgotar as 6 tentativas, é preciso disparar o workflow manualmente de novo — ele também vai retomar do checkpoint salvo, agora numa nova execução.

---

## Promoção de Branches

```
feature/minha-feature
        ↓  (PR automático após testes passarem)
      develop
        ↓  (PR automático após terraform dev bem-sucedido)
        main
```

Cada promoção é feita via PR automático criado pelo `pr_auto.yml`. O merge ainda requer aprovação manual.

---

## Secrets e Variáveis

| Secret | Ambiente | Uso |
|---|---|---|
| `AWS_ASSUME_ROLE_ARN_DEV` / `_PROD` | dev / prod | OIDC — autenticação AWS (role de CI/CD, `_pipeline.yml`) |
| `AWS_ASSUME_ROLE_ARN_BACKFILL_DEV` / `_PROD` | dev / prod | OIDC — autenticação AWS (role de backfill manual, `backfill.yml`) |
| `AWS_STATEFILE_S3_BUCKET_DEV` / `_PROD` | dev / prod | Backend Terraform (estado) |
| `AWS_LOCK_DYNAMODB_TABLE_DEV` / `_PROD` | dev / prod | Lock do estado Terraform |
| `AWS_FILMBOT_SECRET_ARN_DEV` / `_PROD` | dev / prod | ARN do segredo unificado no Secrets Manager (tmdb_api_key, llm_api_key, filmbot_password) |
| `NOTIFICATION_EMAIL` | ambos | E-mails de alerta da infra |
| `INFRACOST_API_KEY` | ambos | Estimativa de custo no PR |
| `SONAR_TOKEN` | ambos | Autenticação do job `sonar` (`sonar.yml`) no SonarQube Cloud |

---

## Glossário técnico

| Termo | O que é |
|---|---|
| **OIDC** | Método de autenticação sem chaves estáticas. O GitHub Actions prova sua identidade para a AWS via token temporário — mais seguro que guardar `AWS_ACCESS_KEY` em secrets. |
| **Backend Terraform** | Local onde o Terraform guarda o *state file* — arquivo que mapeia o que foi criado na AWS. Aqui é um bucket S3 com lock via DynamoDB para evitar conflito quando duas pessoas rodam o Terraform ao mesmo tempo. |
| **ARN** | Amazon Resource Name — identificador único de qualquer recurso AWS (ex: `arn:aws:secretsmanager:us-east-1:123456:secret:tmdb-key`). |
| **TFLint** | Linter para código Terraform — detecta erros de configuração e boas práticas sem precisar aplicar nada na AWS. |
| **Checkov** | Scanner de segurança para IaC (Terraform, CloudFormation) — detecta configurações inseguras como buckets S3 públicos ou IAM permissivo demais. |
| **Infracost** | Estima o custo mensal da infraestrutura AWS antes de aplicar — exibe o delta de custo no comentário do PR. |
| **SonarQube Cloud** | Plataforma de análise estática de código — detecta code smells, duplicação, complexidade e security hotspots que ferramentas como Ruff/Bandit não cobrem. Plano Free usado aqui: gratuito e ilimitado para repositórios públicos, mas só analisa de forma contínua uma única branch (`main`). |
| **Quality Gate** | Conjunto de condições que o SonarQube Cloud avalia após cada análise (ex.: cobertura mínima, zero bugs novos) — aqui é só informativo (`sonar.yml` não usa `sonar.qualitygate.wait=true`), não bloqueia o pipeline. |
| **PR automático** | Pull Request criado pelo próprio pipeline (`pr_auto.yml`) para promover código entre branches. O merge ainda requer aprovação manual, mas a criação do PR é automatizada para não depender de nenhum desenvolvedor. |
| **`terraform destroy`** | Destrói todos os recursos AWS gerenciados pelo Terraform naquele ambiente — o inverso do `apply`. Usado para desligar o ambiente e parar de pagar. Controlado pelo `infra/config/destroy_config.json`. |

---

## Troubleshooting — Problemas comuns

| Problema | Causa provável | Solução |
|---|---|---|
| Terraform apply falha com "Access Denied" ou "permission denied" | A role OIDC (`lsg-github-actions-{env}`) não tem todas as 6 policies do `iam_cicd.tf` attached | Verifique com `aws iam list-attached-role-policies --role-name lsg-github-actions-{env}` e compare com as 6 policies definidas em `iam_cicd.tf` |
| Terraform apply falha com `AccessDenied: ... iam:CreateRole ... lsg-github-actions-{env}` | O step "Import da role de CI/CD" (item 5 de `terraform.yml`) não rodou ou falhou antes de adotar a role existente no state | Confirme que o step de import rodou com sucesso no log; se a role realmente não existir ainda na AWS para esse ambiente, crie-a manualmente antes do próximo run (ela não pode se auto-criar) |
| Testes passam no CI mas falham localmente (ImportError) | `sys.path` não está configurado corretamente | Rode `pytest` da raiz do projeto (não de dentro de `test/`). O `test/conftest.py` raiz gerencia os imports automaticamente |
| Testes falham localmente mas passam no CI | Versão do Python diferente ou dependências desatualizadas | Verifique que está usando Python 3.12+ e instale as dependências de cada módulo: `for req in app/*/requirements.txt test/*/requirements_tests.txt; do pip install -r "$req"; done` |
| Deploy Lightsail é pulado com warning no step "Check instance state" | Instância de prod destruída pelo `lightsail_scheduler.yml` (fora da janela agendada) | Verifique o estado com `aws lightsail get-instance --instance-name {nome} --region us-east-1`. Dispare `lightsail_scheduler.yml` via `workflow_dispatch` (`action=start`) para religar |
| `backfill.yml` falha com `AccessDenied` | A role `tmdb-backfill-role-{env}` não tem a permissão específica exercida pelo `table_group` escolhido | Confira o `eventName` negado no CloudTrail e adicione a action/recurso faltante na policy inline correspondente em `infra/iam_backfill.tf` |
| Branch aparece como "Not analyzed"/"Upgrade" no dashboard do SonarQube Cloud | Plano Free só analisa de forma contínua a branch marcada como "principal" no projeto Sonar (`main`) — qualquer outra branch é rejeitada | Não é um bug: analise só via a branch `main`, ou faça upgrade do plano no SonarQube Cloud se precisar de mais branches |
| `terraform destroy` rodou sem querer | Flag `true` em `infra/config/destroy_config.json` não foi revertida | Mude o valor de volta para `false` e faça push para reaplicar a infraestrutura |
| Build Lambda falha com "directory is empty" | Erro no script `build_lambda_package.py` (dependências não instaladas) | Verifique se `pip install` no CI está usando a versão correta do Python e se o `requirements.txt` está atualizado |
