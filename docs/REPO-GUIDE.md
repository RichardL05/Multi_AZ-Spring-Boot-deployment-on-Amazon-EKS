# Repository guide

How to rebuild the project from this repository, in order. This is the recorded procedure for a fresh deployment, not a log of a new run.

## What is in this repo

| Path | Purpose |
|---|---|
| `src/`, `build.gradle` | Spring Boot application (Java 17, Gradle 8.5) |
| `Dockerfile` | Copies the prebuilt JAR into an `amazoncorretto:17` image; the container listens on 8080 |
| `cluster/cluster.yaml` | `eksctl` definition of the cluster and its two-worker node group |
| `chart/` | Helm chart for the application (release name `richard-springboot`) |
| `monitoring/values.yaml` | Values for the `kube-prometheus-stack` chart |
| `scripts/create-db-secrets.sh` | Creates the two database Secrets from private input |
| `iam_policy.json` | IAM policy for the load balancer controller (v2.5.4) |

## What you must build or edit first

1. **Network.** One VPC with two public and two private subnets across two AZs, an internet gateway for the public subnets and a NAT Gateway for the private ones. The recorded build used `10.4.0.0/16`.
2. **Subnet tags**, so the load balancer controller can find the subnets:
   - public subnets: key `kubernetes.io/role/elb`, value `1`
   - private subnets: key `kubernetes.io/role/internal-elb`, value `1`
3. **RDS MySQL** and a database, reachable from the cluster's workers. Note the endpoint.
4. **Management EC2** in a public subnet, with the AWS CLI configured, used to build the image and run all commands below.
5. **Edit these values** for your own environment (they hold the original environment's IDs):
   - `cluster/cluster.yaml`: VPC ID, four subnet IDs, key pair name, IAM policy ARN
   - `chart/values.yaml`: `image.repository`, `mysql.databaseName`
   - `chart/templates/mysql.yaml`: `externalName` (your RDS endpoint)

## Step 1 — Install the tools on the management host

The original install commands (latest eksctl and Helm) are in [INSTALLATION.md](INSTALLATION.md). The commands below pin the versions the build recorded.

Versions the recorded build used (check current compatibility before copying them):

```bash
curl --fail --silent --show-error --location \
  https://github.com/eksctl-io/eksctl/releases/download/v0.231.0/eksctl_Linux_amd64.tar.gz \
  | tar xz -C /tmp
mv /tmp/eksctl /usr/local/bin/eksctl
eksctl version

curl -fLO https://dl.k8s.io/release/v1.36.6/bin/linux/amd64/kubectl
chmod +x kubectl && mv kubectl /usr/local/bin/kubectl
kubectl version --client

curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh --version v4.3.2
helm version
```

You also need Java 17 and Docker. Docker pushes to ECR, so the AWS CLI must be authenticated.

## Step 2 — Build the application image and push it to ECR

```bash
./gradlew --version                 # expect Gradle 8.5 and Java 17
./gradlew clean assemble            # builds build/libs/springboot-mysql-eks.jar (no tests)
docker build -t springboot-mysql-eks-repo:latest .
aws ecr get-login-password --region ap-southeast-2 | \
  docker login --username AWS --password-stdin <account-id>.dkr.ecr.ap-southeast-2.amazonaws.com
docker tag springboot-mysql-eks-repo:latest \
  <account-id>.dkr.ecr.ap-southeast-2.amazonaws.com/springboot-mysql-eks-repo:latest
docker push <account-id>.dkr.ecr.ap-southeast-2.amazonaws.com/springboot-mysql-eks-repo:latest
```

The Dockerfile does **not** run Gradle, so the JAR must exist before `docker build`. The repository name and tag must match `image.repository` and `image.tag` in `chart/values.yaml`.

To run the application on the host first, set `MYSQL_HOSTNAME`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USERNAME` and `MYSQL_PASSWORD`, then `./gradlew bootRun`.

## Step 3 — Give the load balancer controller AWS permissions

A Kubernetes Ingress cannot create an AWS load balancer by itself. The AWS Load Balancer Controller does, and its service account needs an IAM policy:

```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```

The policy must exist, and its ARN must match the ARN in `cluster/cluster.yaml`, before the next step. If it already exists in your account, reuse it instead of creating a second one.

## Step 4 — Create the cluster

```bash
eksctl create cluster -f cluster/cluster.yaml
kubectl get nodes -L topology.kubernetes.io/zone     # expect one Ready worker per AZ
kubectl create namespace richard-springboot-app
```

## Step 5 — Install the AWS Load Balancer Controller

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  --namespace kube-system --version 1.5.5 \
  --set clusterName=spring-eks-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=ap-southeast-2 \
  --set vpcId=<your-vpc-id>
```

`serviceAccount.create=false` makes the chart use the service account that `eksctl` already created from `cluster.yaml`. Keep the chart version, IAM policy and CRDs on the same controller release.

## Step 6 — Create the database Secrets

```bash
kubectl config current-context
bash scripts/create-db-secrets.sh richard-springboot-app
```

The script prompts for the database username and password and creates the Secrets `mysql-username` and `mysql-root-password`. Run it **before** the chart, because the Deployment reads both.

## Step 7 — Install the application

```bash
helm lint ./chart
helm install richard-springboot ./chart \
  --namespace richard-springboot-app --wait --timeout 10m
kubectl get pods -n richard-springboot-app -o wide
kubectl get nodes -L topology.kubernetes.io/zone
kubectl get ingress -n richard-springboot-app
```

Expected: two Ready application pods on workers in different AZs, and an Ingress with an ALB hostname. For an existing release, use `helm upgrade` with the same options.

Check the application through the ALB hostname (it takes a few minutes to appear and become healthy):

```bash
export ALB_HOST=$(kubectl get ingress spring-microservice-ingress -n richard-springboot-app \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl http://$ALB_HOST/            # expect: up
```

## Step 8 — Install monitoring

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update prometheus-community
helm install monitoring prometheus-community/kube-prometheus-stack \
  --version 93.2.2 --namespace monitoring --create-namespace \
  -f monitoring/values.yaml --wait --timeout 10m
kubectl get pods -n monitoring
```

Open the dashboards with port-forwards. Keep each command running while you use the page:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:3000 --address 0.0.0.0
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 --address 0.0.0.0
kubectl get secret monitoring-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

A loaded page does not prove the forward is still active. If Grafana shows "Failed to fetch", restart the forward. After a rollout, select the **current** pod names in Grafana.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `GradleWrapperMain` error | Wrapper files are incomplete. Regenerate them with a standalone Gradle 8.5: `gradle wrapper --gradle-version 8.5` |
| Both pods land on one worker | The zone spread rule needs `matchLabelKeys: [pod-template-hash]` (already in `chart/templates/deployment.yaml`) and a worker in each AZ |
| Pod `CreateContainerConfigError` | The two database Secrets are missing. Run Step 6 |
| Ingress has no address | The controller is not running, subnets lack the tags in "What you must build", or the IAM policy is missing |
| ALB targets unhealthy | Check the readiness probe (`GET /` on port 8080) and that the pods can reach RDS (security groups, ExternalName endpoint) |
| Monitoring release stuck or failed after a cancel | Re-run `helm upgrade` with the same chart version and values to reconcile |
| Grafana "Failed to fetch" | The port-forward died. Start it again |

## Remove everything

Resources created by `eksctl` and Helm are removed with `helm uninstall` (monitoring, application, controller) and then `eksctl delete cluster -f cluster/cluster.yaml`. The VPC, RDS database, ECR repository, IAM policy and management EC2 were created by hand and are removed by hand. Delete the ALB through the Ingress (`helm uninstall`) before deleting the cluster, so no orphaned load balancer is left.
