# lambda_cognito_email_sender — Envio Customizado do Código do Cognito

## O que é

Função Lambda acionada pelo trigger nativo `CustomEmailSender` do Cognito (`infra/lightsail_ia.tf`, bloco `lambda_config` do `aws_cognito_user_pool.filmbot`). Sempre que o Cognito precisaria enviar um código de verificação por e-mail (cadastro, reenvio de código, recuperação de senha), ele invoca esta Lambda em vez de enviar pelo remetente nativo dele — a Lambda descriptografa o código e o envia pelo Gmail.

## Por que existe

O remetente nativo do Cognito (usado quando o user pool não tem `email_configuration`) é um domínio compartilhado por milhares de outros User Pools de outras contas AWS, sem nenhum SPF/DKIM/DMARC controlado pelo projeto — o e-mail do código de verificação caía quase sempre em spam. A alternativa mais completa (Amazon SES com domínio próprio verificado) foi descartada por exigir acesso a DNS e possivelmente sair do sandbox do SES (production access request). Este módulo resolve o problema reaproveitando o envio via Gmail/SMTP que o projeto já usa para as notificações do admin (`app/lightsail_ia/src/infrastructure.py::notify_user_approved`/`notify_user_rejected`/`notify_user_revoked`) — e-mail que sai de verdade pelos servidores do Google, herdando o SPF/DKIM legítimo do domínio `gmail.com`.

O Cognito continua gerando e controlando o código internamente (mesma expiração, mesmo limite de tentativas, mesma proteção contra força bruta de sempre) — nada disso é reimplementado aqui. A única mudança é *quem entrega* o e-mail.

## Como funciona

1. O Cognito gera o código de verificação e o criptografa com a chave KMS configurada em `lambda_config.kms_key_id` (`aws_kms_key.cognito_email_sender`, `infra/kms.tf`), usando o [AWS Encryption SDK](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/introduction.html).
2. O Cognito invoca esta Lambda com um evento contendo `triggerSource`, `request.code` (string base64 do código criptografado) e `request.userAttributes` (inclui `email`).
3. `main.lambda_handler` descriptografa o código via `decrypt_code()` (KMS keyring + AWS Encryption SDK) quando `request.code` está presente.
4. `build_email_content()` escolhe assunto/corpo pelo `triggerSource`: `SignUp`/`ResendCode` (confirmação de cadastro) e `ForgotPassword` (recuperação de senha). Qualquer outro `triggerSource` (`Authentication`, `AdminCreateUser`, `AccountTakeOverNotification`…) não corresponde a fluxo usado pelo FilmBot: retorna `None` e o handler só loga, sem enviar.
5. `send_gmail_email()` (de `shared_utils.gmail_helpers`, ver [`shared_src.md`](../shared_src/shared_src.md)) envia pela mesma conta Gmail das notificações do admin em `lightsail_ia`. `infra/lambda_cognito_email_sender.tf` passa `--shared` ao `build_lambda_package.py` para copiar `shared_utils` para o zip.

### Tratamento de erros

Nenhuma exceção de envio propaga para o Cognito: `send_gmail_email` captura qualquer falha (credencial errada, Gmail fora do ar), retorna `False` e só loga. O Cognito não espera retorno específico deste trigger ([doc oficial](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-custom-email-sender.html)), e ele já processou o código antes de chamá-lo — lançar só geraria erro no CloudWatch, sem benefício para o usuário.

## Entradas e saídas

| | Descrição |
|---|---|
| **Entrada** | Evento do Cognito (`type=customEmailSenderRequestV1`): `triggerSource`, `request.code` (base64, criptografado), `request.userAttributes` (inclui `email`) |
| **Leitura** | AWS KMS (`Decrypt`, via AWS Encryption SDK), Secrets Manager (`gmail_sender_email`/`gmail_app_password`) |
| **Escrita** | Nenhuma — só efeito colateral de rede (envio SMTP) |
| **Aciona** | Nenhum outro serviço — ponta final do fluxo |

## Funções principais (`src/utils.py`)

| Função | Responsabilidade |
|---|---|
| `decrypt_code(...)` | Descriptografa `request.code` via AWS Encryption SDK + KMS keyring (cliente KMS com timeouts e retries explícitos) |
| `build_email_content(...)` | Assunto/corpo do e-mail a partir do `triggerSource`, ou `None` se não tratado |

`load_gmail_credentials`/`send_gmail_email` são reexportadas de `shared_utils.gmail_helpers`.

## Tecnologias

- **AWS Encryption SDK** (`aws-encryption-sdk[MPL]`) — descriptografia do código gerado pelo Cognito
- **AWS KMS** — chave simétrica dedicada (`infra/kms.tf`), usada pelo Cognito para criptografar e por esta Lambda para descriptografar
- **boto3** — clientes KMS e Secrets Manager
- **smtplib** (biblioteca padrão) — envio via Gmail/SMTP

### Build cross-platform (arm64)

O `aws-encryption-sdk[MPL]` depende de `cryptography`, que traz um binário nativo (Rust). O build roda em runner x86_64, mas a Lambda é `arm64`: sem forçar a wheel da arquitetura de destino, o pip resolve a do host e o runtime falha com `Runtime.ImportModuleError: ... _rust.abi3.so`. Por isso o build (no `terraform.yml` e no `local-exec` de `infra/lambda_cognito_email_sender.tf`) passa `--platform manylinux2014_aarch64 --python-version 3.11 --only-binary=:all:`. **Não** usar `manylinux_2_28_aarch64`: o runtime `python3.11` do Lambda roda sobre Amazon Linux 2 (glibc 2.26), incompatível com o glibc ≥ 2.28 dessa tag.
