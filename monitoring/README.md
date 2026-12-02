# monitoring/ — Prometheus and Grafana

**In one sentence:** installs the dashboards that show how healthy the cluster and the application pods are.

**Runs after:** the application is deployed. It does not affect the application itself.

## What is this folder?

- **Prometheus** collects numbers (CPU, memory, pod readiness) from the cluster and stores them.
- **Grafana** draws those numbers as dashboards.

Both come from one ready-made Helm chart, `kube-prometheus-stack`. We do not write that chart. This folder holds only `values.yaml`, which changes a few of its defaults.

## What the settings change (`values.yaml`)

| Setting | Why |
|---|---|
| Grafana Service `ClusterIP`, port 3000, no persistence | Grafana stays internal and is reached with a port-forward. Dashboards are lost if its pod restarts |
| Prometheus retention `24h`, size cap `1GB`, no storage | Enough for a demo. Data is **lost if the Prometheus pod restarts** |
| Prometheus resources: 200m CPU / 512Mi memory requested, 1536Mi memory limit | Keeps it small on the two workers |
| Alertmanager off | No alerting in this setup |
| etcd, controller-manager and scheduler scraping off | EKS runs these in the managed control plane, so Prometheus cannot scrape them |

## Install by hand

Run from the repository root:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update prometheus-community
helm install monitoring prometheus-community/kube-prometheus-stack \
  --version 93.2.2 --namespace monitoring --create-namespace \
  -f monitoring/values.yaml --wait --timeout 10m
kubectl get pods -n monitoring        # all pods should be Running
```

`93.2.2` is the chart version the project used. For an existing release use `helm upgrade` with the same arguments.

## Open Grafana and Prometheus

The Services are internal, so use port-forwards and keep them running:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:3000 --address 0.0.0.0
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 --address 0.0.0.0
kubectl get secret monitoring-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

Open `http://localhost:3000` (or the host's address) and sign in as `admin` with the password printed by the last command. Do not store that password in Git.

## Check the settings against the chart

Helm **silently ignores** a setting that no longer exists in a chart, so a renamed key would not raise an error. Compare against the version you install:

```bash
helm show values prometheus-community/kube-prometheus-stack --version 93.2.2 > /tmp/kps-values.yaml
grep -nE "^(alertmanager|kubeControllerManager|kubeScheduler|kubeEtcd):" /tmp/kps-values.yaml
grep -nE "^grafana:" /tmp/kps-values.yaml
```

Each `grep` should print at least one line.

## Common problems

| Symptom | Likely cause |
|---|---|
| Install shows `context canceled` or a failed release | The install was interrupted. Run `helm upgrade` with the same version and values to reconcile |
| Grafana "Failed to fetch" or Prometheus network error | The port-forward died. A loaded page does not prove it is still running |
| No data for the new pods after a rollout | Select the **current** pod names in Grafana |

## Known limits

- No persistent storage: dashboards and metric history reset when pods restart.
- No alerts: Alertmanager is off.
- The application exposes no metrics of its own. The dashboards show cluster and container metrics (CPU, memory, readiness), not application-level metrics.
