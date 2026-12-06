# Testes — shared_src

## O que é testado

As funções do pacote `shared_utils` (`app/shared_src/shared_utils/`), consumido por Lambdas, jobs Glue, FilmBot e scripts: acesso à API e ao Secrets Manager, disparo de jobs Glue, helpers de Glue, e-mail via Gmail, chave e chamadas de LLM, métricas de uso, orquestração de tradução e máscara de segredos. `boto3`, `litellm` e `smtplib` são mockados.

## Estrutura

```
test/shared_src/
├── conftest.py             # sys.path + stub de awsglue + fixture autouse de isolamento dos segredos
├── requirements_tests.txt  # inclui litellm
└── test_{api_client,secret_redaction,s3_helpers,glue_helpers,gmail_helpers,llm_client,
          llm_metrics,traducao_llm,idioma_llm,traducao,triggers}.py
```

## Setup (`conftest.py`)

- Insere `app/shared_src` no `sys.path` (permite `from shared_utils import ...` sem instalar o wheel) e registra um stub de `awsglue`/`awsglue.utils` com `getResolvedOptions` como `MagicMock`, já que o SDK real só existe no runtime do Glue.
- Fixture `autouse` `_isola_segredos_registrados` limpa os segredos de `secret_redaction` antes e depois de cada teste: são estado global do processo, e sem isso o valor registrado por um teste mascararia o texto de outro.

## Notas de mock

- **`.apply()` do pandas:** `Series.apply` trata um `Mock`/`MagicMock` como *list-like* (por causa do `__iter__` padrão) e tenta agregar em vez de chamar a função por elemento (`ValueError: No objects to concatenate`). Um teste que mocke uma função usada com `.apply()` deve usar `patch(..., new=<função simples>)`, nunca `side_effect`/`return_value`. A detecção e a tradução em paralelo usam `ThreadPoolExecutor.map` e não têm essa restrição.
- `expected_bucket_owner_kwargs` lê `AWS_ACCOUNT_ID` a cada chamada (não cacheia no import), porque nos jobs Glue a variável só é publicada em `os.environ` dentro de `get_parameters_glue`, depois do import.
- Os testes de integração do Gmail ficam em cada chamador (`test/lambda_cognito_email_sender/`, `test/lightsail_ia/test_infrastructure.py`); aqui só as duas funções em si.

## Cobertura por área

| Arquivo | Classes | Comportamentos e bordas |
|---|---|---|
| `test_api_client.py` | `TestApiGet`, `TestGetApiSecret`, `TestApiGetNaoVazaChaveDeApi` | Retry/backoff em 429/5xx e erros de conexão; segredo lido e **registrado para máscara**; as exceções propagadas saem **sem a `api_key`**, testadas com `requests.Response` reais cuja mensagem embute a URL |
| `test_secret_redaction.py` | `TestRedact`, `TestRegisterSecret`, `TestScrubException`, `TestRedactingFormatter`, `TestInstallLogRedaction` | Padrões conhecidos sem registro, segredo registrado (inclusive URL-encoded; ignora valor curto ou não-string), cadeia `__cause__`/`__context__` cortada, formatter que mascara mensagem **e** traceback, instalação idempotente |
| `test_glue_helpers.py` | `TestGetResolvedOption`, `TestConfigureGlueLogging`, `TestCurrentProcessedDate`, `TestAddProcessedDate` | Conversão de argumentos; fuso de São Paulo; `processed_date` por último e valor único por chamada |
| `test_s3_helpers.py`, `test_triggers.py` | `TestExpectedBucketOwnerKwargs`, `TestTriggerGlueJob` | `ExpectedBucketOwner` quando `AWS_ACCOUNT_ID` existe, vazio quando não; kwargs → `--CHAVE` do Glue |
| `test_gmail_helpers.py`, `test_llm_client.py` | `TestLoadGmailCredentials`, `TestSendGmailEmail`, `TestLoadLlmApiKey` | Secret × variável de ambiente; sem credencial → `None`; envio que **nunca lança**; `required=False` → `.get()` |
| `test_traducao_llm.py`, `test_idioma_llm.py` | `TestTranslateTextLlm`, `TestTraducaoInterrompida`, `TestDetectLanguageLlm`, `TestLoggingDoLiteLLM`, `TestGetLlmApiKey` | Modelo e fallback repassados ao litellm; falha, texto vazio ou resposta cortada/interrompida → texto original (tradução) ou `None` (detecção, e resposta fora de `^[a-z]{2}$`); cercas de markdown removidas; logger `LiteLLM` silenciado; chave lida uma única vez sob lock |
| `test_llm_metrics.py` | `TestInterruptionReason`, `TestRecordCall`, `TestRecordFailure`, `TestEscopos`, `TestLogLlmUsage`, `TestBalanco`, `TestDecoradorLogLlmUsageSummary` | Desfechos (`OK`/`NO_CHANGE`/`EMPTY`/`INVALID`/`TRUNCATED`), falhas por causa com exemplo, custo/modelo ausentes não lançam, escopos aninhados, logs de uso e balanço, decorador que loga também em exceção/exit |
| `test_traducao.py` | `TestTranslateInParallel*`, `TestDetectInParallel`, `TestFormatElapsed` | Paralelismo e ordem, progresso a cada 10%, resumo de falhas, `None` para texto vazio |
| | `TestResolvePtTranslation`, `...SemRedeteccao` | Regra central: elegibilidade pelo **idioma detectado do resultado**; cópia direta quando a fonte é `pt`; teto de tentativas; destino com texto e detecção falha → linha mantida sem gastar tentativa; `needs_translation` = fonte preenchida, destino ≠ `pt` e texto inalterado; sem redetecção, a linha traduzida recebe `pt` e a devolvida sem mudança herda o idioma da fonte |
| | `TestReuseExistingTranslation*`, `TestReuseDetectedLanguage`, `TestRestoreFailedTranslations` | Cache por `key_column` (`id`, `iso_3166_1`, `iso_639_1`); nunca sobrescreve o preenchido; detecção que falhou não é "congelada"; texto alterado força nova detecção; restauração só com idioma antigo `pt` |

## Como executar

```bash
pytest test/shared_src/ -v
pytest test/shared_src/ --cov=app/shared_src --cov-report=term-missing
```

## Cobertura mínima

**100%**, via `--cov-fail-under=100` no `test.yml`.
