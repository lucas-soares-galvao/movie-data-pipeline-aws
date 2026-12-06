# Shared Src — Funções compartilhadas entre componentes do pipeline

## Objetivo

Pacote Python (`shared_utils`) reutilizado pelos jobs Glue, pela Lambda API, pela Lambda de e-mail do Cognito, pelo FilmBot e pelos scripts de backfill. É a **fonte única** do contrato de tradução/LLM, do acesso à API e da máscara de segredos — os `.md` dos demais módulos apontam para cá em vez de repetir.

## Estrutura

```
app/shared_src/
├── shared_src.md
└── shared_utils/
    ├── api_client.py       ← GET com retry, Secrets Manager
    ├── glue_helpers.py     ← logging, argumentos e `processed_date` dos jobs Glue
    ├── gmail_helpers.py    ← credenciais e envio de e-mail via Gmail/SMTP
    ├── llm_client.py       ← carregamento da chave de API do LLM
    ├── secret_redaction.py ← máscara de segredos em logs e exceções
    ├── llm_metrics.py      ← uso/custo do LLM e balanço de tradução, para os logs
    ├── traducao.py         ← orquestração de tradução: elegibilidade, cache, paralelismo
    ├── traducao_llm.py     ← tradução via LLM (OpenRouter, litellm)
    ├── idioma_llm.py       ← detecção de idioma via LLM
    └── triggers.py         ← disparo de jobs Glue (fire-and-forget)
```

## Módulos

### `api_client.py`

- `api_get(url, params, max_retries)` — GET com retry/backoff exponencial para 429/5xx. As exceções saem **sem a chave de API**: o `requests` embute a URL completa (com `?api_key=`) na mensagem, então `scrub_exception` limpa a exceção antes de propagar.
- `get_api_secret(secret_arn, key_name)` — lê o Secrets Manager e registra o valor em `secret_redaction` para ser mascarado. O cliente boto3 usa timeouts e retries explícitos; sem eles, uma chamada sem resposta penduraria a Lambda até o limite de execução.

### `glue_helpers.py`

`get_resolved_option` (wrapper de `getResolvedOptions`), `configure_glue_logging` (logging dos jobs + máscara de segredos), `current_processed_date` (data em `America/Sao_Paulo`, fonte única do fuso de `processed_date`) e `add_processed_date(df)`. Esta última só serve onde a partição é reconstruída por completo (`glue_etl` e `glue_agg`) e coloca `processed_date` por último, porque o `ParquetHiveSerDe` resolve colunas **por posição** e a ordem precisa bater com `infra/glue_catalog.tf`.

### `secret_redaction.py`

Num repositório público, a chave do TMDB (query param) vazou no log público do Actions por uma exceção do `requests`; a chave foi rotacionada e o log apagado. Defesa em camadas: na origem (`scrub_exception`, que também corta a cadeia `__cause__`/`__context__`), no log (`RedactingFormatter` instalado por `install_log_redaction` em `configure_glue_logging`, nos scripts e na Lambda) e por valor (`register_secret`, que ignora valores com menos de 8 caracteres). `redact` também mascara padrões conhecidos sem registro (`api_key=`, `Bearer`, chaves `sk-or-…` e Access Key IDs AWS).

### `gmail_helpers.py` e `llm_client.py`

- `load_gmail_credentials()` / `send_gmail_email()` — credenciais do `FILMBOT_SECRET_ARN` (fallback `GMAIL_*` no dev local); o envio **nunca lança**, para que uma falha de e-mail não derrube uma ação já concluída (trigger do Cognito, decisão do admin).
- `load_llm_api_key(secret_field, env_var, ...)` — chave do secret unificado (`FILMBOT_SECRET_ARN`) ou de variável de ambiente; `secret_field` permite que agente, tradução e transcrição reutilizem o mesmo secret.

### `traducao_llm.py` e `idioma_llm.py`

- `translate_text_llm(text)` — tradução fiel via OpenRouter/litellm, com fallback de modelo na mesma requisição (`TRANSLATE_LLM_MODEL`, `TRANSLATE_LLM_FALLBACK_MODELS`), `reasoning` desligado e `temperature=0` (reduz a variação entre execuções, relevante para a idempotência do cache). **Nunca lança**: qualquer falha devolve o texto original. Resposta cortada (`length`) ou interrompida pelo provedor também devolve o original e conta como falha — um `content` parcial entraria no SOT como tradução completa; `restore_failed_translations` restaura a anterior.
- `detect_language_llm(text)` — código ISO 639-1 ou `None`; **nunca lança**, e resposta fora de `^[a-z]{2}$` vira `None` para não poluir `detected_language_*`.
- O litellm mapeia o `finish_reason` `"error"` do OpenRouter para `"stop"`, então uma geração interrompida parece completa; `llm_metrics.interruption_reason()` consulta também `provider_specific_fields["native_finish_reason"]`.
- O módulo silencia o logger `LiteLLM` (duas linhas INFO por chamada afogavam o log do backfill) e protege o cache da chave com `threading.Lock` (tradução e detecção rodam em `ThreadPoolExecutor`).

### `llm_metrics.py`

Acumula, por escopo (`llm_usage_scope()`, aninhável; sem `threading.local` de propósito, porque os workers rodam em threads criadas dentro do escopo), o uso do LLM — chamadas por desfecho (`OK`, `NO_CHANGE`, `EMPTY`, `INVALID`, `TRUNCATED`), falhas por causa, modelo, tokens e custo (o OpenRouter devolve `usage.cost`; `litellm.completion_cost()` não conhece os modelos do projeto) — e o **balanço** por coluna de tradução. `@log_llm_usage_summary(label)` decora o `main()` e loga o total num `finally`, inclusive em exceção ou exit 75, já que o gasto aconteceu.

### `traducao.py`

Orquestra elegibilidade, cache e paralelismo (o serviço de tradução em si é `translate_text_llm`):

- **`resolve_pt_translation(df, ...)`** — sincroniza `target_column` (já preenchida pelo chamador com o nativo do TMDB, o cache ou vazio) com a fonte: detecta o idioma da fonte e do destino onde ainda vazios, copia a fonte direto quando ela já é `pt`, e traduz as linhas elegíveis. **A elegibilidade vem do idioma detectado do resultado**, não de uma comparação de string com a fonte — isso evita retraduzir o que já está correto e deixar uma mistradução marcada como concluída para sempre. Salvaguardas: `translation_attempts_column` (teto contra retry infinito de conteúdo intraduzível, relevante porque o LLM não é determinístico); destino com texto mas detecção falha → linha mantida, sem gastar tentativa e sem sobrescrever tradução nativa; com `redetect_translated=False` (overview/tagline, cuja fonte já vem rotulada pelos slots do TMDB) a linha traduzida recebe `pt` e a devolvida sem alteração herda o idioma da fonte, nunca nulo (nulo nunca mais seria retentado). `needs_translation_column` marca "fonte preenchida, destino ≠ `pt` **e** texto do destino igual à fonte" — o detector erra em textos curtos (listas de keywords saíam detectadas como `tr`/`en`), e se o texto mudou alguém o traduziu. Loga o balanço por coluna e devolve `(df, qtd traduzida)`.
- **`reuse_existing_translation`** / **`reuse_detected_language`** — pré-preenchem tradução e idioma já detectado a partir do registro persistido quando o texto-fonte é idêntico, sem sobrescrever valor já preenchido. Detecção que falhou (`None`) não é "congelada": fica pendente. Se a tradução do destino mudou, o idioma antigo não é reaproveitado.
- **`restore_failed_translations`** — na retradução forçada, devolve a tradução antiga às linhas em que o LLM falhou (devolveu a fonte), exigindo idioma antigo `pt` para não restaurar texto de erro legado.
- **`translate_in_parallel` / `detect_in_parallel`** — execução paralela com progresso a cada 10% e resumo de falhas (sem o resumo, com milhares de linhas não dá para saber se o LLM está degradado). A função de tradução entra como parâmetro para preservar os mocks dos chamadores. `format_elapsed` formata durações dos logs.

### `triggers.py`

`trigger_glue_job(job_name, **arguments)` — dispara um job Glue (fire-and-forget), convertendo kwargs para `--CHAVE`.

## Dependências e pinning

O `litellm` só importa o `tenacity` ao retentar (`num_retries`) e não o declara; sem ele, todo erro transitório (429/timeout) vira falha imediata — por isso `tenacity` consta no `requirements.txt` dos jobs que usam LLM. O `tiktoken` é fixado em `0.11.0`: o `litellm` pede só `>=0.7.0`, e o pip do Glue (Python shell 3.9, glibc antigo, só wheels `manylinux2014`) pegaria a última versão, sem wheel compatível, e tentaria compilar em Rust ("Some pip modules could not be installed").

## Deploy

- **Glue:** wheel (`tmdb_shared-0.0.0-py3-none-any.whl`, via `build_glue_wheel.py --package shared_utils`) referenciado em `--extra-py-files`. `glue_etl`/`glue_details` recebem `FILMBOT_SECRET_ARN` como argumento e o publicam em `os.environ` em `get_parameters_glue()`, para `load_llm_api_key` lê-lo como ambiente real.
- **Lambda:** copiado para o zip via `build_lambda_package.py --shared`.
- **Lightsail:** não é empacotado; o deploy clona o repositório inteiro e `app.py` insere `app/shared_src` em `sys.path` (mesmo padrão dos `scripts/backfill_*.py`).
- **Terraform:** build e upload em `shared_src.tf`, paths em `locals.tf`.
