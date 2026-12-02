# Multi-AZ Spring Boot Deployment on Amazon EKS

A Spring Boot + MySQL REST service deployed on **Amazon EKS** across two Availability Zones, exposed through an **AWS Application Load Balancer**, backed by **Amazon RDS MySQL**, and monitored with **Prometheus and Grafana**.

The application is small on purpose. The project is about the deployment: networking, a managed Kubernetes cluster, Helm packaging, zone-aware scheduling, secrets handling and monitoring.

> **Status:** this is a completed build. The AWS resources were removed afterwards, so the files describe a recorded deployment, not a live environment. Nothing in this repository is run by CI. Read [Before you reuse this](#before-you-reuse-this) first.

## Architecture

```
GitHub → management EC2 → Gradle JAR → Docker image → Amazon ECR → EKS
```

```
Internet user
     │
     ▼
Application Load Balancer (public subnets, IP target mode)
     │
     ├──────────────┬──────────────┐
     ▼              ▼
 Pod (AZ 2a)    Pod (AZ 2b)         EKS worker nodes in private subnets
     └──────┬───────┘
            ▼
   Service "spring-mysql"  (ExternalName)
            ▼
     Amazon RDS MySQL

Prometheus + Grafana (namespace "monitoring") watch the cluster.
```

| Layer | What is used |
|---|---|
| Region | `ap-southeast-2` (Sydney) |
| Network | One VPC, two public and two private subnets across two AZs, NAT Gateway for private outbound traffic |
| Cluster | EKS managed node group `ng-1`, two workers (minimum 2, desired 2, maximum 3), created with `eksctl` |
| Application | 2 replicas, a zone topology spread rule and an HTTP readiness probe, installed with Helm |
| Ingress | AWS Load Balancer Controller creates an internet-facing ALB from a Kubernetes Ingress |
| Database | RDS MySQL (Single-AZ in the recorded build), reached through the `spring-mysql` ExternalName Service |
| Secrets | Created outside Helm by `scripts/create-db-secrets.sh`, never stored in files |
| Monitoring | `kube-prometheus-stack` Helm chart, Grafana reached by port-forward |

## The application

| Item | Value |
|---|---|
| Stack | Java 17, Spring Boot 3.2.2, Spring Data JPA, MySQL, Gradle 8.5 |
| `GET /` | Health check, returns `up` |
| `GET /getAmount?sourceCurrency=..&targetCurrency=..` | Returns an amount for the currency pair |
| `POST /addExchangeRate` | Stores an exchange rate (JSON body) |
| Port | 8080 |

## Repository layout

| Path | What it is | Details |
|---|---|---|
| `src/` | Spring Boot application source and its test | [src/README.md](src/README.md) |
| `build.gradle`, `settings.gradle`, `gradlew`, `gradle/` | Gradle build and wrapper | |
| `Dockerfile` | Packages the prebuilt JAR into an image | |
| `chart/` | **The Helm chart for the final project** | [chart/README.md](chart/README.md) |
| `cluster/` | `eksctl` cluster definition and load balancer controller files | [cluster/README.md](cluster/README.md) |
| `monitoring/` | Prometheus and Grafana Helm values | [monitoring/README.md](monitoring/README.md) |
| `scripts/` | Helper script that creates the database Secrets | [scripts/README.md](scripts/README.md) |
| `tschart/` | Alternative chart kept for reference, **not** the final chart | [tschart/README.md](tschart/README.md) |
| `docs/` | Step-by-step guide and the original PDF documentation | [docs/README.md](docs/README.md) |
| `get_helm.sh`, `iam_policy.json` | Helm 4 installer and the load balancer controller IAM policy (v2.5.4) | explained in [cluster/README.md](cluster/README.md) |

## How the pieces fit together

```
cluster/   eksctl creates the EKS cluster and the load balancer controller's IAM service account
   │
chart/     Helm installs the app: Deployment, Service, Ingress, RDS alias
   │
monitoring/ Helm installs Prometheus and Grafana
```

`scripts/create-db-secrets.sh` runs before the chart, because the Deployment reads its database credentials from two Secrets that the chart does not create.

## Quick start

The full procedure, with every prerequisite, is in [docs/REPO-GUIDE.md](docs/REPO-GUIDE.md). In short, after the VPC, RDS database, image in ECR and tools exist:

```bash
eksctl create cluster -f cluster/cluster.yaml
kubectl create namespace richard-springboot-app
# install the AWS Load Balancer Controller (see docs/REPO-GUIDE.md)
bash scripts/create-db-secrets.sh richard-springboot-app
helm lint ./chart
helm install richard-springboot ./chart --namespace richard-springboot-app --wait --timeout 10m
helm install monitoring prometheus-community/kube-prometheus-stack \
  --version 93.2.2 --namespace monitoring --create-namespace \
  -f monitoring/values.yaml --wait --timeout 10m
```

## Before you reuse this

- **Historical IDs.** The account ID, VPC and subnet IDs, ECR URI, RDS endpoint and IAM policy ARN in `cluster/cluster.yaml`, `chart/values.yaml` and `chart/templates/mysql.yaml` belong to the original environment. Replace them first.
- **Nothing was re-run for this repository cleanup.** No build, test, deployment or `helm lint` was executed when these README files were added.
- **Versions are recorded, not recommended.** EKS 1.36, kubectl 1.36.6, eksctl 0.231.0, Helm 4.3.2, controller chart 1.5.5 and monitoring chart 93.2.2 are what the build used. Check current compatibility before using them.
- **Git history.** Removing a password from current files does not remove it from older commits. Rotate any credential that was ever committed and is still valid.

## Known limitations

| Limitation | Effect |
|---|---|
| RDS was Single-AZ | Only the application tier spans two zones; a database-zone failure would stop the service |
| One NAT Gateway, in AZ 2a | Private subnets lose outbound internet if that zone fails |
| No CPU or memory requests/limits on the pods (`resources: {}`) | The scheduler cannot size pods, and nothing limits a runaway pod |
| Liveness probe is commented out | Only readiness is checked |
| `latest` image tag | Rollouts are not reproducible |
| Database URL uses `useSSL=false` | The pod-to-database connection is not encrypted |
| Grafana has no persistent storage and Alertmanager is off | Dashboards reset on restart and there are no alerts |

## Documentation

- [docs/INSTALLATION.md](docs/INSTALLATION.md) — eksctl, kubectl and Helm install steps, subnet tags and load balancer IAM policy (from the original README)
- [docs/REPO-GUIDE.md](docs/REPO-GUIDE.md) — setup guide, in order, with checks
- [docs/Multi-AZ Spring Boot deployment on Amazon EKS Documentation.pdf](docs/Multi-AZ%20Spring%20Boot%20deployment%20on%20Amazon%20EKS%20Documentation.pdf) — the original 32-page PDF write-up
