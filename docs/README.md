# docs/

Written material for the project.

## The big picture: what runs, in what order

```
VPC + RDS + image in ECR      (built by hand, before this repository's files are used)
        │
cluster/     eksctl creates the EKS cluster
        │
scripts/     database Secrets are created
        │
chart/       Helm installs the application
        │
monitoring/  Helm installs Prometheus and Grafana
```

## Files

| File | What it is |
|---|---|
| [INSTALLATION.md](INSTALLATION.md) | Subnet tags, load balancer IAM policy, and installing eksctl, kubectl and Helm, kept from the original README |
| [REPO-GUIDE.md](REPO-GUIDE.md) | **Start here.** The setup guide in order: what to edit, tools to install, each step with a check, troubleshooting |
| [Multi-AZ Spring Boot deployment on Amazon EKS Documentation.pdf](Multi-AZ%20Spring%20Boot%20deployment%20on%20Amazon%20EKS%20Documentation.pdf) | The original 32-page PDF write-up of the build |

Each folder in the repository also has its own README that explains its files and how to run it by hand:

| Folder | Explains |
|---|---|
| [`../src/`](../src/README.md) | The Spring Boot application |
| [`../chart/`](../chart/README.md) | The Helm chart for the application |
| [`../cluster/`](../cluster/README.md) | The EKS cluster definition and load balancer controller files |
| [`../monitoring/`](../monitoring/README.md) | Prometheus and Grafana settings |
| [`../scripts/`](../scripts/README.md) | The database Secrets script |
| [`../tschart/`](../tschart/README.md) | The alternative chart, kept for reference |

## A note on the PDF

The PDF was written before the files were reorganised. It refers to `monitoring-values.yaml` at the repository root; that file is now `monitoring/values.yaml`. Everything else keeps its original path.
