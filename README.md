# Pipeline de Dados de Filmes e Séries — AWS

Este projeto é um pipeline automatizado que coleta, processa e organiza informações sobre filmes e séries a partir da [API do TMDB](https://www.themoviedb.org/), e as disponibiliza para um aplicativo de recomendações com inteligência artificial.

---

## O que o sistema faz

Toda semana, o sistema acorda sozinho, vai até uma fonte pública de dados de filmes e séries, coleta as informações mais recentes, as organiza em camadas de dados cada vez mais refinadas, valida a qualidade dos dados e, ao final, deixa tudo pronto para o aplicativo de recomendações consultar.

O usuário final interage apenas com o aplicativo: digita o que gosta ("filmes de terror dos anos 90", "séries de comédia na Netflix") e recebe recomendações personalizadas com pôster, sinopse, avaliação e onde assistir.

---

## Fluxo geral

```
Toda semana, automaticamente:

  [Agendador] ──► [Coletor de dados] ──► [Transformador] ──► [Validador]
                                                    │
                                                    ▼
                                          [Enriquecedor]  ──► [Validador]
                                                    │
                                                    ▼
                                           [Unificador]  ──► [App de Recomendações]
                                                                       ▲
                                                                       │
                                          [Agendador do FilmBot] ──────┘
                                          (liga/desliga o servidor por horário)
```

---

## Camadas de dados (arquitetura medalhão)

Os dados passam por quatro camadas progressivas de refinamento, cada uma com um propósito diferente:

- **SOR (System of Record)** — dados brutos, exatamente como vieram da fonte (API TMDB). Formato JSON. Nenhuma transformação é feita aqui.
- **SOT (Source of Truth)** — dados convertidos para Parquet, estruturados e particionados. É a camada de análise intermediária, consultável via SQL com Athena.
- **SPEC (Specification / Gold)** — tabela final unificada, com filmes e séries juntos, já traduzidos e sem duplicatas. É a camada que o app de recomendações consulta.
- **DQ (Data Quality)** — resultados das validações de qualidade. Registra quais regras passaram ou falharam em cada execução do pipeline.

---

## Serviços do projeto

### Coletor de dados (Lambda API)
Responsável por buscar dados de filmes e séries diretamente na API do TMDB. Coleta informações como título, nota, gênero, idioma, plataformas de streaming disponíveis no Brasil e muito mais. Além dos dados de descoberta, coleta semanalmente filmes em cartaz nos cinemas (endpoint `now_playing`), registrando as datas de início e fim da janela teatral de cada filme. Ao terminar, aciona o próximo passo automaticamente.

### Transformador (Glue ETL)
Recebe os dados brutos coletados e os organiza em um formato estruturado e eficiente para análise. É como passar de uma pilha de papéis avulsos para uma planilha bem organizada. Ao terminar, aciona os próximos passos.

### Validador de qualidade (Glue Data Quality)
Verifica se os dados estão corretos antes de avançar no pipeline. Checa se há registros duplicados, se os campos obrigatórios estão preenchidos, se as notas estão dentro do intervalo válido, entre outras regras. Se algo estiver errado, envia uma notificação por e-mail.

### Enriquecedor (Glue Details)
Busca informações complementares para cada filme e série: duração, elenco, temporadas e episódios, e as plataformas de streaming do Brasil. Também traduz sinopses, taglines e keywords para o português.

### Unificador (Glue AGG)
Roda em agendamento próprio (fins de semana) e junta filmes e séries, com todos os seus detalhes e o status de "em cartaz" nos cinemas, numa única tabela final. Essa tabela é a fonte de dados do aplicativo de recomendações.

### Aplicativo de recomendações (FilmBot — Lightsail)
Interface web onde o usuário digita o que quer assistir em linguagem natural. Um agente de IA interpreta o pedido, consulta a base e retorna recomendações com pôster, sinopse, avaliação e onde assistir. O acesso é multiusuário (cadastro com aprovação manual de um admin, via Cognito), evitando uso não autorizado da API de IA e das consultas ao Athena. Servido via HTTPS (Caddy + Let's Encrypt).

### Agendador do FilmBot (`lightsail_scheduler.yml`)
O FilmBot só é usado nos fins de semana, então a instância Lightsail (só em prod) é destruída e recriada por horário — o Lightsail cobra o bundle igual com a instância parada. Mecânica e custo em [`.github/workflow.md`](.github/workflow.md) e [`infra/docs/recursos.md`](infra/docs/recursos.md).

### Backfill histórico manual
Reprocessa dados históricos sob demanda pelo workflow `backfill.yml`, com os scripts de `scripts/`. Veja [`scripts/scripts.md`](scripts/scripts.md).

---

## Infraestrutura

O projeto roda inteiramente na AWS e é gerenciado como código — qualquer mudança na infraestrutura é feita por arquivos de configuração, não manualmente. Há dois ambientes isolados: **dev** (desenvolvimento) e **prod** (produção), cada um em uma conta AWS separada.

O pipeline é acionado automaticamente por um agendador (EventBridge) e cada etapa aciona a próxima ao terminar, sem intervenção humana.

---

## CI/CD

Qualquer alteração no código passa por um processo automatizado de validação antes de chegar à produção:

| Branch | O que acontece |
|---|---|
| `feature/*` | Testes (lint, cobertura 100%, type check, segurança) → PR automático para `develop` |
| `develop` | Testes (mesmo gate, não bloqueia o deploy) + Terraform apply no ambiente `dev` → PR automático para `main` |
| `main` | Testes (mesmo gate, não bloqueia o deploy) + Terraform apply no ambiente `prod` → deploy do FilmBot no Lightsail |

O pipeline é orquestrado pelos workflows de `.github/workflows/`. Consulte [`.github/workflow.md`](.github/workflow.md) para a documentação completa.

---

## Primeiros passos

### Pré-requisitos

- **Python 3.12+** — linguagem do pipeline e dos testes
- **Terraform >= 1.5** — infraestrutura como código (só necessário se for alterar recursos AWS)
- **AWS CLI v2** — para autenticação local com a AWS (só necessário se for executar o pipeline)
- **Git** — controle de versão

### Instalação local e testes

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install pytest pytest-cov ruff mypy bandit
for req in app/*/requirements.txt test/*/requirements_tests.txt; do pip install -r "$req"; done
```

Os comandos de teste (gate de 100% de cobertura), lint e type check estão em [`CLAUDE.md`](CLAUDE.md). O pipeline em si roda na AWS; executá-lo exige credenciais configuradas e a infraestrutura provisionada via Terraform.

---

## Ordem de leitura sugerida

Se você quer entender o projeto do zero, siga esta ordem — ela acompanha o fluxo dos dados pelo pipeline:

1. **Este README** — visão geral do sistema
2. [`app/lambda_api/lambda_api.md`](app/lambda_api/lambda_api.md) — como os dados são coletados da API TMDB
3. [`app/glue_etl/glue_etl.md`](app/glue_etl/glue_etl.md) — como os dados brutos são transformados em Parquet
4. [`app/glue_data_quality/glue_data_quality.md`](app/glue_data_quality/glue_data_quality.md) — como a qualidade dos dados é validada
5. [`app/glue_details/glue_details.md`](app/glue_details/glue_details.md) — como os dados são enriquecidos com detalhes e traduções
6. [`app/glue_agg/glue_agg.md`](app/glue_agg/glue_agg.md) — como tudo é unificado na tabela final
7. [`app/lightsail_ia/lightsail_ia.md`](app/lightsail_ia/lightsail_ia.md) — como o app de recomendações funciona
8. [`.github/workflow.md`](.github/workflow.md) — como o CI/CD automatiza tudo

---

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem | Python 3 |
| Infraestrutura como código | Terraform `>= 1.5.0` |
| CI/CD | GitHub Actions |
| Processamento de dados | AWS Glue (PySpark), AWS Lambda |
| Agendamento | AWS EventBridge (pipeline de dados e disparo do ciclo de vida do Lightsail via `workflow_dispatch` + `terraform -target`) |
| Armazenamento | AWS S3 (arquitetura medalhão — 4 camadas: SOR → SOT → SPEC → DQ), AWS Glue Catalog (catálogo de metadados), AWS Athena (consultas SQL sobre o S3) |
| Observabilidade | AWS CloudWatch, AWS SNS, AWS SQS (dead-letter queue) |
| Interface web | Streamlit (hospedado no AWS Lightsail, HTTPS via Caddy) |
| Inteligência artificial | litellm (abstração LLM — suporta OpenAI, DeepSeek, Claude, etc.) para recomendações e extração de filtros |

---

## Estrutura do repositório

```
app/         → código de cada serviço do pipeline
  shared_src/  → biblioteca Python compartilhada (API client, triggers) usada por Lambda e Glue jobs
infra/       → infraestrutura AWS (Terraform)
test/        → testes automatizados por serviço
.github/     → pipelines de CI/CD (GitHub Actions)
```

Para documentação técnica detalhada, consulte os arquivos `.md` dentro de cada pasta de serviço.
