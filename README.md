# SLOs, Alerting & Runbooks

Site reliability practice applied to a serverless API on AWS: service level objectives,
error budgets, burn-rate alerting, an operational runbook, and a blameless postmortem
from a deliberately injected failure.

**Status:** In progress — see the [roadmap](#roadmap).

The service being monitored is my
[Serverless Invoice API](https://github.com/YOUR-USERNAME/serverless-invoice-api).

## Service level objectives

| SLI | Definition | SLO (30 days) |
| --- | --- | --- |
| Availability | Share of requests that do not return a 5xx | 99.5% |
| Latency | Share of requests completed in under 500 ms | 95% |

A 99.5% availability SLO allows about 3.6 hours of failure per 30 days (the error budget).

## Alerting design

```mermaid
flowchart LR
    M[CloudWatch metrics<br/>API Gateway + Lambda] --> F[Fast burn<br/>1-hour window]
    M --> S[Slow burn<br/>6-hour window]
    F -->|page| SNS1[SNS → on-call]
    S -->|ticket| SNS2[SNS → email/Slack]
    SNS1 --> R[Runbook]
```

- **Fast burn:** error budget being consumed quickly — needs action now
- **Slow burn:** steady drain — investigate within working hours

## Contents

| Path | What it holds |
| --- | --- |
| `docs/slo.md` | SLI choices, targets and reasoning |
| `infra/` | Terraform for the dashboard, alarms and SNS topics |
| `load/` | Traffic generator (k6 or Locust) |
| `docs/runbook.md` | What each alert means, first checks, rollback, escalation |
| `docs/postmortems/` | Blameless postmortem of the injected incident |

## Tech stack

CloudWatch (dashboards, metric math alarms), SNS, AWS Fault Injection Service, Terraform, k6/Locust.

## Roadmap

- [ ] Define SLIs and SLOs
- [ ] Generate steady synthetic traffic
- [ ] CloudWatch dashboard in Terraform
- [ ] Fast-burn and slow-burn alarms routed through SNS
- [ ] Runbook
- [ ] Inject a failure and follow the runbook
- [ ] Write the blameless postmortem

## Author

**Praise Ademola-Adebisi** — DevOps & AWS Cloud Engineer
[LinkedIn](https://linkedin.com/in/praise-ajanaku)
