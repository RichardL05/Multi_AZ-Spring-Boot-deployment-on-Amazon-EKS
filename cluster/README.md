# cluster/ — EKS cluster definition and controller files

**In one sentence:** describes the EKS cluster and holds the files used to install the AWS Load Balancer Controller.

**Runs first** among the Kubernetes steps: the application chart needs this cluster.

## What is this folder?

`eksctl` is a command-line tool that creates an EKS cluster from a YAML file. `cluster.yaml` is that file. It reuses a VPC and subnets that were built by hand.

## What `cluster.yaml` describes

| Setting | Value |
|---|---|
| Cluster name / region | `spring-eks-cluster` / `ap-southeast-2` |
| Kubernetes version | `1.36` |
| Network | An existing VPC with two private and two public subnets (IDs in the file) |
| Node group `ng-1` | `m7i-flex.large`, minimum 2, desired 2, maximum 3, in private subnets, SSH key `eks-project-key` |
| IAM | OIDC enabled, plus a service account `aws-load-balancer-controller` in `kube-system` with the controller IAM policy attached |

The cluster **creates one worker per AZ only if both private subnets are listed and the node group has at least two nodes**. After creating it, check: `kubectl get nodes -L topology.kubernetes.io/zone`.

## Create and delete

```bash
eksctl create cluster -f cluster/cluster.yaml
eksctl delete cluster -f cluster/cluster.yaml
```

Run these from the repository root. Delete the application release and the ALB first (`helm uninstall`), so no load balancer is left behind.

## Before you run it

The VPC, subnet and account values are from the original environment. Replace the VPC ID, the four subnet IDs, the key pair name and the IAM policy ARN. Editing this file does not resize a node group that already exists.

## Other files in this folder

| File | What it is |
|---|---|
| `README.md` | This page |
| `get_helm.sh` | Helm **3** installer snapshot, kept as an alternative |
| `iam_policy.json` | Alternative controller policy snapshot. Its release is not recorded |
| `crds.yaml` | A controller CRD snapshot. Its release is not recorded |

## Which installer and policy to use

| Repository path | Identity | Use |
|---|---|---|
| `get_helm.sh` at the repository root | Helm 4 installer | The version the project used (Helm 4.3.2) |
| `cluster/get_helm.sh` | Helm 3 installer | Alternative, kept for reference |
| `iam_policy.json` at the repository root | Matches the AWS Load Balancer Controller `v2.5.4` policy | **Use this one.** Canonical for the recorded controller chart `1.5.5` |
| `cluster/iam_policy.json` | Different permissions, release not recorded | Do not substitute for the root policy without verifying a matching release |
| `cluster/crds.yaml` | Release not recorded | Use the CRDs that come with the controller release you install |

The two policies are valid JSON but contain different permissions. File location does not prove compatibility. Keep the controller chart, the IAM policy and the CRDs on one release.

## Install the AWS Load Balancer Controller

See Step 5 of [`../docs/REPO-GUIDE.md`](../docs/REPO-GUIDE.md). Official guide: https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/installation/

## Common problems

| Symptom | Likely cause |
|---|---|
| `eksctl` cannot find the VPC or subnets | The IDs in `cluster.yaml` are from the old environment |
| Only one worker, or both in one AZ | `minSize` / `desiredCapacity` is below 2, or a subnet is missing from the node group |
| Ingress never gets an address | The controller is not installed, or the service account or IAM policy is wrong |
