# chart/ — Helm chart for the application

**In one sentence:** one command that puts the Spring Boot application on the EKS cluster and exposes it through an ALB.

**Runs after:** `cluster/` (the cluster and load balancer controller must exist) and `scripts/` (the database Secrets must exist).

> This is the **final project chart**. The folder `tschart/` is an older alternative and is not used.

## What is this folder?

Helm is the package manager for Kubernetes. A *chart* is a set of Kubernetes templates plus default settings. `helm install` renders the templates with the settings and creates every resource in one step. The recorded release is named `richard-springboot`, in the namespace `richard-springboot-app`.

## What it creates

| Template | Creates |
|---|---|
| `templates/deployment.yaml` | The application pods: `replicaCount` copies, a zone topology spread rule, an HTTP readiness probe on `/`, and the database settings read from two Secrets |
| `templates/service.yaml` | A Service on port 8080 (type from `values.yaml`, `NodePort` by default) |
| `templates/ingress.yaml` | The Ingress that makes the internet-facing ALB (`spring-alb-test`, IP target mode, path `/` to port 8080). Only created when `ingress.enabled` is `true` |
| `templates/mysql.yaml` | An `ExternalName` Service called `spring-mysql` that points at the RDS endpoint |
| `templates/hpa.yaml` | A HorizontalPodAutoscaler. Only created when `autoscaling.enabled` is `true` (off by default) |
| `templates/tests/test-connection.yaml` | A `helm test` pod that requests the Service |
| `templates/NOTES.txt` | The message Helm prints after install, including how to get the ALB address |
| `templates/_helpers.tpl` | Shared names and labels. The helpers are still named `tschart.*`, which is a leftover from the chart's origin |
| `Chart.yaml` | Chart name and version |
| `values.yaml` | Default settings |

## Important settings (`values.yaml`)

| Setting | Meaning | Change it? |
|---|---|---|
| `replicaCount` | Number of application pods (`2`) | Keep at least 2 for the two-AZ layout |
| `image.repository`, `image.tag` | ECR image to run | **Yes**: your account's ECR address (these hold the original account) |
| `mysql.databaseName` | Database name used in the JDBC URL (`eksdatabase1`) | Yes, if yours differs |
| `service.type`, `service.port` | `NodePort`, `8080` | Rarely |
| `ingress.enabled` | `true` creates the ALB Ingress | Set `false` to omit the Ingress |
| `resources` | `{}`, so no CPU or memory requests or limits | Recommended to set |
| `autoscaling.enabled` | `false` | Optional |

Also edit `templates/mysql.yaml`: its `externalName` is the original RDS endpoint.

## How the database is wired

The Deployment sets `SPRING_DATASOURCE_URL` to `jdbc:mysql://spring-mysql:3306/<databaseName>...`. The name `spring-mysql` is the ExternalName Service, which resolves to the RDS endpoint. The username and password come from Secrets that this chart does **not** create:

| Secret | Key | Environment variable |
|---|---|---|
| `mysql-username` | `username` | `SPRING_DATASOURCE_USERNAME` |
| `mysql-root-password` | `password` | `SPRING_DATASOURCE_PASSWORD` |

Create them with `scripts/create-db-secrets.sh` before installing.

## How the pods spread across zones

`topologySpreadConstraints` uses `topology.kubernetes.io/zone` with `maxSkew: 1`, `whenUnsatisfiable: DoNotSchedule` and `matchLabelKeys: [pod-template-hash]`. The last key matters: without it, pods from an older revision count toward the spread, and after an upgrade both new pods can land on the same worker. This needs a worker in each AZ, which is set in `cluster/cluster.yaml`.

## Check the chart by hand

```bash
helm lint ./chart                      # look for mistakes
helm template richard-springboot ./chart --namespace richard-springboot-app   # print the final YAML
```

## Deploy by hand

```bash
helm install richard-springboot ./chart --namespace richard-springboot-app --wait --timeout 10m
# later changes:
helm upgrade richard-springboot ./chart --namespace richard-springboot-app --wait --timeout 10m
```

## See what is running, and roll back

```bash
helm list -n richard-springboot-app
kubectl get pods -n richard-springboot-app -o wide
kubectl get ingress -n richard-springboot-app
helm history richard-springboot -n richard-springboot-app
helm rollback richard-springboot -n richard-springboot-app
```

## Common problems

| Symptom | Likely cause |
|---|---|
| `CreateContainerConfigError` | The `mysql-username` or `mysql-root-password` Secret is missing |
| `ImagePullBackOff` | The image is not in ECR, or `image.repository` / `image.tag` do not match what was pushed |
| Pods Running but not Ready | The readiness probe (`GET /` on port 8080) fails. Check `kubectl logs <pod>` and database reachability |
| Both pods on one worker | Only one worker exists, or `matchLabelKeys` was removed |
| No ALB address | The load balancer controller is not running, or the subnet tags are missing |
