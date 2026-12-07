
# Multi-Cloud Observability Platform

![Status](https://img.shields.io/badge/status-work%20in%20progress-yellow)
![Phase](https://img.shields.io/badge/phase-1%20(local)-blue)

> 🚧 **This project is under active development.** This README describes what I am building and how far along it is. It will be rewritten once the project reaches `v1.0.0`.

## What is this?

A hands-on portfolio project where I design, deploy and operate the **same application across multiple clouds (AWS, Azure, GCP)** using Infrastructure as Code, containers, Kubernetes and a full CI/CD pipeline, with centralized observability, cost tracking and resilience testing.

The goal is to practice (and demonstrate) real-world DevOps/SRE skills end to end, not just isolated tools.

## Goals

- **Infrastructure as Code:** reproducible clusters on each cloud with Terraform (modular, remote state).
- **Containers and Kubernetes:** a Python API packaged with Docker and deployed with a custom Helm chart on EKS, AKS and GKE.
- **Observability:** Prometheus per cluster, a central Grafana, dashboards and alerts as code.
- **FinOps:** a Python exporter that turns cloud costs into Prometheus metrics.
- **Resilience:** DNS failover and chaos experiments, documented with real results.
- **Automation:** GitHub Actions with OIDC (no long-lived cloud keys), security scanning and scheduled destroy to control spend.

## Planned architecture

```mermaid
flowchart TB
    User([User]) --> DNS[DNS failover<br/>health checks]
    DNS --> AWS
    DNS --> AZ
    DNS --> GCP

    subgraph AWS [AWS - EKS]
        A1[FastAPI app] --- P1[Prometheus]
    end
    subgraph AZ [Azure - AKS]
        A2[FastAPI app] --- P2[Prometheus]
    end
    subgraph GCP [GCP - GKE]
        A3[FastAPI app] --- P3[Prometheus]
    end

    P1 --> G[Central Grafana + Alertmanager]
    P2 --> G
    P3 --> G
    F[FinOps exporter<br/>Python] --> G
    C[Chaos Mesh<br/>experiments] -.-> AWS
    C -.-> AZ
    C -.-> GCP
```

> This is the target design. Not everything shown here exists yet; see the roadmap below.

## Tech stack

| Area | Tools |
|------|-------|
| App | Python, FastAPI, `prometheus_client` |
| Containers | Docker (multi-stage), Docker Compose |
| Orchestration | Kubernetes, Helm, kind (local) |
| IaC | Terraform (modules, remote state) |
| Clouds | AWS (EKS), Azure (AKS), GCP (GKE) |
| Monitoring | Prometheus, Grafana, Alertmanager, kube-prometheus-stack |
| CI/CD | GitHub Actions, OIDC, Trivy, GHCR |
| Scripting | Python, Bash |
| Resilience | Chaos Mesh / LitmusChaos, DNS failover |

## Roadmap and progress

Plan: 15 weeks at ~14 h/week. Check marks are updated as I go.

- [ ] **Phase 1: Local** (weeks 1-2): FastAPI app, Docker, Compose, Prometheus + Grafana, Helm on kind
- [ ] **Phase 2: First cloud** (weeks 3-4): Terraform foundations, managed cluster, monitoring stack
- [ ] **Phase 3: CI/CD** (week 5): GitHub Actions, OIDC, security scans, scheduled destroy
- [ ] **Phase 4: Second cloud + central Grafana** (weeks 6-7): **MVP milestone**
- [ ] **Phase 5: FinOps** (weeks 8-10): cost exporter and dashboard
- [ ] **Phase 6: Resilience** (weeks 11-13): DNS failover, chaos experiments, resilience report
- [ ] **Phase 7: Third cloud + polish** (weeks 14-15): final docs, demo video, `v1.0.0`

**Current focus:** Phase 1, setting up the repo and the local environment.

## Planned repository structure

```
multicloud-platform/
├── app/                      # FastAPI app + Dockerfile
├── helm/                     # Helm charts (app, finops-exporter)
├── terraform/
│   ├── bootstrap/            # remote state
│   ├── modules/              # network, eks, aks, gke, dns-failover
│   └── envs/                 # aws, azure, gcp, global
├── monitoring/
│   ├── prometheus/           # rules and alerts
│   └── grafana/              # dashboards and provisioning
├── finops/exporter/          # Python cost exporter
├── chaos/                    # chaos experiments
├── scripts/                  # Bash + Python helpers
├── .github/workflows/        # ci, build, deploy, chaos-test, destroy
├── docs/                     # ADRs, runbooks, reports
└── README.md
```

## Getting started

Not available yet. The first runnable piece will be the local stack:

```bash
# coming in Phase 1
docker compose up
```

Instructions for kind, Helm and each cloud will be added as each phase is completed.

## Cost and safety notes

- Development happens locally on kind; cloud deployments are for tests and demos only.
- Resources are tagged with a `ttl`, and a scheduled workflow destroys what is left running.
- Cloud authentication uses OIDC; no long-lived credentials are stored in the repo.
- Budget alerts are configured on each cloud account before any deployment.

## Documentation

Architecture decisions (ADRs), runbooks and the resilience report will live in [`docs/`](./docs) as they are written.

## License

MIT (planned).

## About

Built by **[oscarastua29]** as a learning and portfolio project. Feedback and suggestions are welcome via issues.
