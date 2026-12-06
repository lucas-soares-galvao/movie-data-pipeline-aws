# Pipeline e Observabilidade

## Agendamento — EventBridge (`eventbridge.tf`)

10 regras de schedule do pipeline (uma por tipo de mídia e cadência), mais as 2 do scheduler do Lightsail (abaixo). Os horários são espaçados para evitar `ConcurrentModificationException` no Glue Catalog quando dois jobs Details tocam a mesma partição. Horários em UTC; BRT = UTC−3.

| Cadência | Regras (movie/tv) | Horário | Flag e comportamento |
|---|---|---|---|
| Sábado | `lambda_api_{movie,tv}_weekly` | 09:30 / 09:35 | `only_weekly_tables` — discover do ano corrente (+ `now_playing` em filmes) |
| Domingo | `lambda_api_{movie,tv}_changes_weekly` | 09:00 / 09:05 | `only_changes_tables` — refresh dos títulos já catalogados, de qualquer ano (Changes API) |
| Domingo | `lambda_api_{movie,tv}_rotation_weekly` | 10:00 / 10:05 | `only_rotation_refresh` — refresh forçado de 1 ano do catálogo antigo (ponteiro no SSM) |
| 1ª segunda do mês | `lambda_api_{movie,tv}_monthly` | 09:30 / 09:35 | `only_monthly_tables` — referências + discover do ano anterior |
| 1ª segunda do mês | `lambda_api_{movie,tv}_future_monthly` | 10:00 / 10:05 | `only_future_year_tables` — discover de `current_year + 1`, sem referências e sem `now_playing` |

- **Mensal e ano futuro** usam `cron(... ? * 2#1 *)` (1ª segunda), e não um dia fixo do mês: o "dia 1" caía em sábado (colidindo com o discover semanal e estourando `max_concurrent_runs`) ou domingo (sobrepondo o Details do changes) alguns meses por ano.
- **Sábado/domingo:** o rotation saiu do sábado para o domingo para dividir a carga (no sábado o Details chegava ao limite de 4 runs simultâneos). O changes roda um dia depois do discover (evita colisão de partição, e o catálogo já tem os títulos novos) e 1 h antes do rotation, porque pode tocar qualquer ano, inclusive o do rotation; o Details tem timeout de 30 min, então o changes termina antes. O rotation termina antes do Glue AGG (11:00 UTC) com folga estimada, não medida.
- **Por que changes e rotation:** semanal/mensal só cobrem o ano atual e o anterior. O changes detecta alterações em qualquer ano via `/changes` do TMDB (sem re-rodar `/discover`), e o rotation cobre o que o `/changes` não reporta no catálogo antigo (2000 até `current_year - 3`). O ano corrente e o anterior já são refeitos pelo cascade discover → ETL → Details. Ver `app/lambda_api/lambda_api.md` e `app/glue_details/glue_details.md`.

**Dead Letter Queue:** todos os targets do EventBridge (pipeline e scheduler) enviam eventos não entregues para a fila SQS `tmdb-eventbridge-dlq-{env}` (`sqs.tf`, retenção de 14 dias), monitorada por um alarme que notifica via SNS.

## Disparo do scheduler do Lightsail (`lightsail_scheduler_trigger.tf`)

O `lightsail_scheduler.yml` não usa o `schedule:` nativo do GitHub Actions, que pode atrasar em períodos de alta carga (sobretudo no início de cada hora). Duas regras EventBridge (só em prod) chamam a API REST do GitHub (`workflow_dispatch`) por uma **API Destination**, reaproveitando o input `action: start|stop`:

| Regra | Quando | Ação |
|---|---|---|
| `lightsail_scheduler_stop` | 00:00 BRT, todo dia | `action=stop` |
| `lightsail_scheduler_start` | 08:00 BRT, sábado e domingo | `action=start` |

O desligar é diário de propósito: de segunda a sexta é no-op, mas derruba a instância se um push em `main` a recriou. A conexão usa um PAT fine-grained do GitHub (escopo mínimo, só este repositório), injetado via `-var` a partir de um secret do GitHub — nunca em `terraform.tfvars` —, e a role do target só tem `events:InvokeApiDestination`. A mecânica do workflow está em `.github/workflow.md`.

## Backfill histórico manual

O backfill é sempre manual, pelo workflow `backfill.yml` (`workflow_dispatch`); o ambiente é resolvido pelo branch. Ver `scripts/scripts.md`.

## Notificações — SNS (`sns_topics.tf`)

10 tópicos SNS, um por evento relevante, cada um com assinatura de e-mail configurada em `.tfvars`. O sufixo `-{env}` mantém dev e prod separados.

| Grupo | Tópicos |
|---|---|
| Falhas do pipeline (via EventBridge) | Lambda API, agendamento EventBridge, Glue ETL, Glue Details, Glue AGG, Glue Data Quality |
| Sucesso e métricas | Sucesso do Glue AGG, métricas do Data Quality (resultados das regras) |
| Publicados direto pelo código (sem EventBridge) | Sucesso de backfill (`backfill_shared`), novo cadastro no FilmBot (`notify_new_signup`) |

## Observabilidade — CloudWatch (`cloudwatch_alarms.tf`, `cloudwatch_glue_alarms.tf`, `cloudwatch_logs.tf`)

- **Alarmes** para cada job Glue e para a Lambda (falhas e timeouts) e para as métricas de Data Quality.
- **Log groups** de Lambda, Glue e Lightsail (FilmBot), com retenção de 1 dia em `dev` (custo) e 5 dias em `prod` (investigação de incidentes).
