# CLAUDE.md — Contexto do Projeto

Pipeline de engenharia de dados serverless na AWS que coleta, transforma, valida e unifica dados de filmes e séries da API do TMDB. O resultado alimenta o FilmBot, uma interface web com IA que recomenda títulos em linguagem natural.

## Idioma

Prosa em **português**: comentários, docstrings, commits e documentação (`.md`).

Identificadores de código — nomes de colunas de tabela/DataFrame, variáveis, funções e parâmetros — ficam em **inglês**. Exceção: nomes de método de teste (`test_*`) continuam descritivos em português, no mesmo estilo de toda a suíte — funcionam como especificação do comportamento testado, não como identificador técnico.

## Convenções de Desenvolvimento

- Lógica de negócio fica em `app/<modulo>/src/utils.py`; `main.py` apenas resolve argumentos e delega
- Testes em `test/` espelham a estrutura de `app/` — cada módulo tem `conftest.py`, `test_main.py`, `test_utils.py`
- Scripts de operação manual em `scripts/` também têm testes espelhados em `test/scripts/` (um `test_<script>.py` por script) e **entram** no gate de cobertura de 100% — o CI roda `pytest --cov=app --cov=scripts`. Os testes rodam e bloqueiam o CI normalmente
- Cada módulo em `app/` tem um `.md` descrevendo o que faz, e cada módulo em `test/` tem um `*_tests.md`
- Quality gate: cobertura de testes **100%** (bloqueante no CI). Linha realmente intestável só passa com `# pragma: no cover` **justificado em comentário** — nunca com teste que só executa a linha
- Infraestrutura gerenciada por **Terraform** em `infra/`
- CI/CD via **GitHub Actions** com OIDC (sem Access Keys fixas)
- Ambientes isolados: `dev` e `prod` em contas AWS separadas

## Comandos Úteis

```bash
# Testes de um módulo específico
pytest test/<modulo>/ -v

# Testes com cobertura completa (gate de 100%)
pytest --cov=app --cov=scripts --cov-report=term-missing --cov-fail-under=100

# Lint
ruff check app/ test/

# Type check
mypy app/

# Segurança
bandit -r app/
```

## Skills para Contexto Detalhado

As skills ficam em `.claude/skills/<nome>/SKILL.md` e são descobertas automaticamente pelo Claude Code (por relevância ou via `/nome-da-skill`). Esta lista é um índice rápido; ao criar, remover ou renomear uma skill, atualizar aqui **e** em [`.claude/skills/skills_doc.md`](.claude/skills/skills_doc.md) (uso e gatilho detalhados) no mesmo PR.

- **projeto-filmes-aws** — Arquitetura do pipeline, camadas de dados, tabelas, variáveis de ambiente, convenções
- **estrutura-projeto** — Árvore de diretórios, workflows CI/CD, estrutura Terraform, organização de testes
- **revisao-pos-mudanca-codigo** — Checklist obrigatório pós-mudança (testes, `.md`, docstrings, type hints, permissão IAM de serviço AWS novo)
- **revisao-de-pr** — Checklist de revisão de um PR completo antes do merge, por camada do diff
- **revisao-pendencias-sonarqube** — Consulta (somente leitura) das pendências e do Quality Gate no SonarCloud
- **especialista-doc-oficial-aws** — Gate de consulta à fonte oficial da AWS e do Terraform antes de decisões de infraestrutura/serviço/permissão
- **especialista-doc-oficial-codigo** — Gate de consulta à documentação oficial de Python/SQL/bibliotecas de dados e de testes antes de decisões de implementação em `app/` e `test/`
- **especialista-documentacao** — Templates de docs por módulo/teste/skill, onde cada coisa mora, e quando criar/atualizar/juntar uma skill
- **especialista-api-tmdb** — Gate de consulta à documentação oficial da API do TMDB antes de decisões de implementação
- **especialista-arquitetura-aws** — Qual serviço AWS escolher para uma necessidade nova (custo x benefício x eficiência)
- **especialista-finops-aws** — Custo x benefício dos recursos AWS já escolhidos (lifecycle S3, DPU Glue, bundle Lightsail, retenção de log)
- **especialista-infraestrutura-terraform** — Argumentos exatos de recurso Terraform, `depends_on`, convenções de nomeação por serviço AWS
- **especialista-privilegio-minimo** — Privilégio mínimo das policies IAM (a role de CI/CD é manual, fora do Terraform)
- **especialista-seguranca-segredos** — Prevenção de vazamento de segredos/credenciais no repositório, CI/CD e ambiente local
- **especialista-observabilidade-qualidade-dados** — Alarmes CloudWatch, tópicos SNS, logs, e regras DQDL de Data Quality
- **especialista-workflows-github** — Mecânica YAML dos workflows GitHub Actions (triggers, `workflow_call`, secrets, supply-chain)
- **especialista-scripts-backfill** — Racional de design dos scripts de backfill manual (checkpoint S3, exit code 75, granularidade de unidade, padrões de tratamento de erro)
- **especialista-engenharia-dados-app** — Código Python/SQL/PySpark/awswrangler em `app/`, por serviço AWS
- **especialista-design-dados** — Particionamento, modo de escrita/idempotência (overwrite vs. overwrite_partitions vs. read-merge-write), formato por camada (JSON/Parquet) e processamento incremental/delta nos jobs Glue
- **especialista-testes-app** — Testes em `test/`, por serviço AWS (mocks de boto3/awswrangler/Athena/PySpark)
- **especialista-legibilidade-codigo** — Clareza e legibilidade de código Python e SQL em `app/`/`test/`
- **especialista-custo-llm-agente** — Custo de tokens/LLM do agente de recomendação do FilmBot
- **especialista-streamlit-filmbot** — UI Streamlit do FilmBot (design system "Luminous", responsividade)
- **especialista-seguranca-filmbot** — Segurança do agente FilmBot: SQL injection via input externo e abuso automatizado (bots)
