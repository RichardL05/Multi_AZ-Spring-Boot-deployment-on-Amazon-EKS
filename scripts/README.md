# scripts/ — helper scripts

**In one sentence:** creates the database Secrets the application needs, without putting passwords in any file.

**Runs before:** `chart/` (the Deployment reads these Secrets).

## Files

| File | Purpose |
|---|---|
| `create-db-secrets.sh` | Prompts for the database username and password and creates two Kubernetes Secrets |

## What `create-db-secrets.sh` does

1. Checks `kubectl` exists and the target namespace exists.
2. Prints the current Kubernetes context and namespace so you can see where it will write.
3. Asks for the username and password interactively. The password is not echoed, and the script refuses to run without a terminal.
4. Writes the values to a temporary directory with restrictive permissions, creates the Secrets, and deletes the temporary files on exit.
5. Prints a confirmation that never includes the values.

| Secret | Key | Used by the Deployment as |
|---|---|---|
| `mysql-username` | `username` | `SPRING_DATASOURCE_USERNAME` |
| `mysql-root-password` | `password` | `SPRING_DATASOURCE_PASSWORD` |

The Secret names are fixed by `chart/templates/deployment.yaml`. `mysql-root-password` holds the database password for whichever user you enter, despite its name.

## Run it

```bash
kubectl config current-context        # confirm this is the cluster you intend to change
kubectl create namespace richard-springboot-app --dry-run=client -o yaml | kubectl apply -f -
bash scripts/create-db-secrets.sh richard-springboot-app
```

The namespace argument defaults to `richard-springboot-app`. Running the script again updates the Secrets.

## Check

```bash
kubectl get secret mysql-username mysql-root-password -n richard-springboot-app
```

This lists the Secrets without showing their values.

## Common problems

| Message | Meaning |
|---|---|
| `Run this script in an interactive terminal` | It was piped or run without a terminal. Run it directly |
| `namespace ... not found` | Create the namespace first |
| Pod `CreateContainerConfigError` after install | The Secrets are missing or were created in a different namespace |

## Safety notes

- An existing Helm release that used to own these Secrets needs an ownership migration before an upgrade, because removing a resource from a chart can delete it.
- Removing a password from current files does not remove it from older Git commits. Rotate any credential that was ever committed and is still valid.
