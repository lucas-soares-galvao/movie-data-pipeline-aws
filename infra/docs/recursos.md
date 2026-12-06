# Recursos AWS provisionados

> **Ordem de leitura sugerida dos arquivos `.tf`:**
> `provider.tf` → `variables.tf` → `locals.tf` → `s3.tf` → `iam_roles.tf` → `lambda_api.tf` → `glue_etl.tf` → `eventbridge.tf`

## Armazenamento — S3 (`s3.tf`)

6 buckets na arquitetura medalhão (nomes em `s3.tf`):

| Bucket | Papel |
|---|---|
| SOR | Source of Record — dados brutos (JSON do TMDB) |
| SOT | Source of Truth — dados processados (Parquet) |
| SPEC | Tabela unificada para o app (Gold) |
| DQ | Resultados de validação de qualidade |
| AUX | Artefatos de código (zips, wheels) |
| TEMP | Resultados de queries Athena e handoffs efêmeros (checkpoints de backfill, lista de IDs do changes) |

Fora da arquitetura medalhão, `caddy_certs_bucket` existe só em prod (`local.lightsail_prod_enabled`) e guarda o certificado TLS do Caddy (ver seção do Lightsail).

## Computação

- **Lambda** (`lambda_api.tf`): `lambda-api-{env}`, pacote gerado por `infra/scripts/build_lambda_package.py` e publicado no bucket AUX.
- **Glue** (`glue_etl.tf`, `glue_details.tf`, `glue_agg.tf`, `glue_data_quality.tf`): 4 jobs. ETL, Details e AGG são **Python Shell** (Glue 3.9). O Data Quality é **Spark** (Glue 5.0, 2 workers G.1X, execução FLEX), exigido pela API `EvaluateDataQuality`. Cada job tem um wheel próprio (`build_glue_wheel.py`) mais o wheel compartilhado `tmdb_shared` (`shared_src.tf`), ambos via `--extra-py-files`; argumentos padrão no Terraform e dinâmicos no `start_job_run`.

## Catálogo — Glue Catalog (`glue_catalog.tf`)

3 databases (`db_tmdb_movie_{env}`, `db_tmdb_tv_{env}`, `db_tmdb_unified_{env}`) e 14 tabelas declaradas no Terraform (discover, genre, configuration, details, watch_providers, watch_providers_ref e, em movie, `now_playing`; a unified guarda os resultados de DQ). A tabela SPEC `tb_tmdb_discover_unified_{env}` é registrada em runtime pelo Glue AGG.

- **`processed_date`** (`date`, `America/Sao_Paulo`) existe em toda tabela. Nas tabelas SOT do Glue ETL, na SPEC e na DQ é a data da gravação e fica por **último**, porque o `ParquetHiveSerDe` resolve colunas por posição; partições antigas não reprocessadas ficam `NULL`. Em `details` e `watch_providers` é a data em que o registro foi buscado no TMDB, e é ela que o dedup do AGG e os `repair_*` usam para escolher o mais recente.
- `now_playing` não tem partição: é um snapshot sobrescrito semanalmente.

## Servidor — Lightsail (`lightsail_ia.tf`)

A instância existe **só em prod** (`local.lightsail_prod_enabled`, falso quando `var.env != "prod"`). O IAM user do agente (`lightsail_agent_enabled`) existe em dev e prod, para testar `recommend()` localmente contra o Athena/Glue de dev sem misturar credenciais com prod (ver `app/lightsail_ia/lightsail_ia.md`).

- Bundle `micro_3_0` (2 vCPU, 1 GB). O **Caddy** faz proxy reverso HTTPS para o Streamlit, que escuta só em `127.0.0.1`; o domínio vem de `{$FILMBOT_DOMAIN}` (`.env.caddy`, escrito pelo CI).
- **IP estático fixo**, nunca alvo de destroy (nem do scheduler nem de um `apply`/`destroy` completo): o DNS no registro.br é cadastrado uma única vez.
- IAM user `tmdb-filmbot-agent-{env}` com acesso mínimo a Athena, S3 SPEC/TEMP, Glue Catalog e CloudWatch Logs. Swap de 1 GB criado no bootstrap (`deploy_lightsail.yml`) para evitar OOM no `pip install`.
- `lightsail_instance_enabled` é o kill-switch manual da VM em prod; `lightsail_agent_enabled` liga só o IAM user (sem custo). Com a instância destruída, o deploy é pulado com warning em vez de falhar.

**FinOps do scheduler** (mecânica em `.github/workflow.md`): o Lightsail cobra o bundle igual com a instância parada, então o scheduler **destrói e recria**. O IP estático parado custa US$ 0,005/h (`USE1-UnusedStaticIP`), e passa a custar mais que a instância na agenda de fim de semana (~600 h/mês contra ~144 h), mas o custo é aceito: evita atualizar o DNS a cada recriação, e o total (~US$ 4–5/mês, estimativa de out/2026) segue abaixo da instância 24/7 (~US$ 7).

**Certificado TLS do Caddy:** destruir a instância apaga o disco e o certificado Let's Encrypt, e pedir um novo a cada ciclo esbarraria no rate limit de certificados duplicados (5/semana), causando `ERR_SSL_PROTOCOL_ERROR`. O runner do GitHub Actions (o IAM user do agente não acessa o bucket) restaura o tarball do S3 antes do restart do Caddy e o salva de volta após o health check, via SSH/SCP.

**Identidade — Cognito:** `aws_cognito_user_pool.filmbot` guarda os usuários (login por e-mail, sem banco próprio). O cadastro dispara um código de confirmação de e-mail, mas o gate de acesso continua sendo a aprovação manual do admin. App client sem secret e grupo `admins`. Detalhes de fluxo em `app/lightsail_ia/lightsail_ia.md`.

**Código de verificação — KMS + Lambda** (`kms.tf`, `lambda_cognito_email_sender.tf`): o remetente nativo do Cognito é compartilhado e caía em spam. Uma chave KMS dedicada cifra o código, e o trigger `CUSTOM_EMAIL_SENDER` o entrega à Lambda `lambda-cognito-email-sender-{env}`, que o decifra e envia pelo Gmail. Ver `app/lambda_cognito_email_sender/lambda_cognito_email_sender.md` (inclui por que SES foi descartado).

**Aviso de cadastro novo — SNS** (`sns_topics.tf`): o tópico `filmbot_new_signup_notifications` é publicado direto por `infrastructure.py::notify_new_signup()`, sem EventBridge, assim que o cadastro confirma a posse do e-mail.
