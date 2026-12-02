# Installation and load balancer setup

The setup steps from this repository's original README, kept with the commands exactly as they were used in the project. Only the layout was tidied. These are Steps 1 to 3 of the full procedure in [REPO-GUIDE.md](REPO-GUIDE.md).

## 1. Tag all the subnets

The AWS Load Balancer Controller finds subnets by these tags.

| Subnets | Key | Value |
|---|---|---|
| Private | `kubernetes.io/role/internal-elb` | `1` |
| Public | `kubernetes.io/role/elb` | `1` |

## 2. Create the IAM policy for the AWS Load Balancer Controller

Get the policy document:

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/install/iam_policy.json
```

Create the policy:

```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```

A copy of this policy (v2.5.4) is in the repository root as `iam_policy.json`. See [../cluster/README.md](../cluster/README.md) for which policy file to use.

## 3. Install eksctl, kubectl and Helm

Skip any that are already installed.

### eksctl

```bash
curl --silent --location \
  "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
  | tar xz -C /tmp

mv /tmp/eksctl /usr/local/bin/eksctl

eksctl version
```

### kubectl

```bash
curl -LO "https://dl.k8s.io/release/v1.36.6/bin/linux/amd64/kubectl"

chmod +x kubectl

mv kubectl /usr/local/bin/kubectl

kubectl version --client
```

### Helm

```bash
curl -fsSL -o get_helm.sh \
  https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4

chmod 700 get_helm.sh

./get_helm.sh

helm version
```

In the original README the last two Helm lines were commented out (`# ./get_helm.sh`, `# helm version`). They are shown as commands here because the installer must be run for Helm to be installed. `get_helm.sh` is also kept in the repository root.

## Versions

| Tool | Original instruction | Version the project recorded |
|---|---|---|
| eksctl | Latest release | 0.231.0 |
| kubectl | `v1.36.6` | v1.36.6 |
| Helm | Latest Helm 4 installer | v4.3.2 |

The "latest" installers fetch whatever is newest today, which may differ from the recorded versions. To reproduce the recorded versions exactly, use the pinned commands in [Step 1 of REPO-GUIDE.md](REPO-GUIDE.md#step-1--install-the-tools-on-the-management-host).
