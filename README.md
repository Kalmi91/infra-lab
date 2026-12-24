# infra-lab

[![ci](https://github.com/Kalmi91/infra-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/Kalmi91/infra-lab/actions/workflows/ci.yml)

Demonstrates **Terraform + AWS + Kubernetes + monitoring + load testing** by
building a complete, reproducible cloud-style environment.

> **$0 by design.** The whole stack runs locally — no AWS bill, no credit-card
> risk. AWS APIs are emulated with [LocalStack](https://localstack.cloud)
> (Community edition) and Kubernetes runs in [kind](https://kind.sigs.k8s.io)
> (Kubernetes-in-Docker). The Terraform and Helm skills transfer 1:1 to real
> AWS later.

## What this builds

| Layer | Real AWS would use | $0 local substitute | Skill demonstrated |
| ----- | ------------------ | ------------------- | ------------------ |
| Network / IAM / storage | VPC, IAM, S3 | LocalStack (Community) | Terraform + AWS provider |
| Kubernetes cluster | EKS | kind | k8s, Helm authoring |
| Database | RDS Postgres | Postgres Helm chart in kind | stateful workloads |
| Monitoring | Managed Grafana | Prometheus + Grafana (Helm) | observability stack |
| Load testing | — | k6 → Grafana dashboard | performance testing |
| CI | CodeBuild | GitHub Actions | pipeline authoring |

> LocalStack Community does **not** include EKS or RDS (Pro-only). That is why
> the cluster is `kind` and the database is an in-cluster Postgres chart.
> The image is pinned to `4.14.0`, because newer LocalStack images need an account token.

## Architecture

```mermaid
flowchart TB
  tf["Terraform"] -->|"AWS API @ localhost:4566"| ls["LocalStack<br/>VPC · IAM · S3"]
  helm["Helm"] --> prom & graf & pg & app
  k6["k6 load test"] -->|"HTTP"| app

  subgraph host["Host laptop (Docker)"]
    ls
    subgraph cluster["kind cluster"]
      app["demo-app"] -->|"/metrics"| prom["Prometheus"]
      prom --> graf["Grafana<br/>(dashboards)"]
      app --> pg[("Postgres")]
    end
  end
```

> Everything is code: `make up` builds it, `make down` destroys it. Nothing is
> clicked, nothing is left running.

## Prerequisites (the host runs these — see `scripts/bootstrap.sh`)

The Docker daemon, kind, LocalStack, Terraform, kubectl and k6 must run on the
host shell (they need the Docker socket). Run the bootstrap once:

```bash
./scripts/bootstrap.sh        # installs tools to ~/.local/bin, starts Docker
```

## Usage

```bash
make up        # start LocalStack + kind, terraform apply, helm install
make app-forward   # in a second shell: demo app on http://localhost:8080
make test      # run k6 load test against the demo app
make dashboard # open Grafana (http://localhost:3000)
make down      # tear everything down — back to $0, nothing left running
```

## Repo layout

```
infra-lab/
├── terraform/          # LocalStack-targeted AWS resources (VPC, IAM, S3)
├── helm/               # Prometheus/Grafana/Postgres/demo-app values + charts
├── k6-tests/           # load test scripts
├── scripts/            # bootstrap.sh + helpers (run on host)
├── .github/workflows/  # CI: Terraform, LocalStack apply, Go, Docker, Helm, k6
└── Makefile            # up / test / dashboard / down
```

## What it demonstrates

- **Terraform** against LocalStack: VPC, public subnets, internet gateway, route table, security group, an IAM role with a least-privilege S3 read policy, and a versioned S3 bucket with public access blocked (`terraform/`).
- **Kubernetes and Helm** on kind: a Postgres chart and a chart for the Go demo-app (`helm/`).
- **Observability**: Prometheus and Grafana from kube-prometheus-stack, a ServiceMonitor for the app, and a Grafana dashboard shipped as a ConfigMap.
- **Load testing**: a k6 ramping-load script (`k6-tests/load.js`) that can stream results into Prometheus.
- **CI** (GitHub Actions): terraform fmt and validate, tflint, a real `terraform apply` against LocalStack, Go vet, build and test, hadolint and an image build, helm lint and kubeconform, k6 inspect.

## More docs

- [`docs/DECISIONS.md`](docs/DECISIONS.md) — why each choice was made (ADR-lite).

## Cost guard

This project **never touches real AWS** — every AWS call goes to LocalStack on
`localhost:4566`, so the bill is **$0** and no credit card is involved. If you
ever switch `terraform/provider.tf` to real AWS:

- Run `make down` (or `terraform destroy`) after **every** session — EKS/RDS/ALB
  bill by the hour.
- Set an **AWS Budgets** alarm at ~$1 before applying anything.
- Never commit real credentials; use `aws configure` / env vars.

## Troubleshooting

| Symptom | Fix |
| ------- | --- |
| `Cannot connect to the Docker daemon` | `sudo systemctl start docker` (or `sudo service docker start`); ensure you are in the `docker` group (`newgrp docker`). |
| `terraform` cannot reach `:4566` | LocalStack not up — `docker ps` / `docker logs infra-lab-localstack`; start with `make localstack-up`. |
| Port `4566` already in use | Stop the other LocalStack, then `docker rm -f infra-lab-localstack` and `make localstack-up` again. |
| `kind create cluster` fails on image pull | Network/Docker issue; retry, or `docker pull kindest/node` first. |
| `helm ... --wait` times out | Inspect pods: `kubectl get pods -n monitoring`; describe the pending one. |
| Grafana port-forward refused | Pods not ready yet — wait for `kubectl get pods -n monitoring` to be `Running`. |
| `command not found: terraform/kind/k6` | `~/.local/bin` not on PATH — see `scripts/bootstrap.sh` output. |
