---
theme: default
version: 1.0
tags: [kubernetes, kubectl, cli, reference]
plugins: [com.thoughtasylum.callout]
---

# kubectl Quick Reference

The commands and flags reached for most often when poking at a cluster.

## Core verbs

| Command                         | Does                                                                                           |
| :------------------------------ | :--------------------------------------------------------------------------------------------- |
| `kubectl get TYPE`              | List resources of a type                                                                       |
| `kubectl get TYPE NAME`         | Show one resource, summary form                                                                |
| `kubectl get TYPE -o wide`      | List with extra columns (node, IP, ...)                                                        |
| `kubectl get TYPE -o yaml`      | Full resource manifest as YAML                                                                 |
| `kubectl get TYPE -o json`      | Full resource manifest as JSON                                                                 |
| `kubectl describe TYPE NAME`    | Human-readable detail + recent events — the first thing to reach for when something's wrong    |
| `kubectl apply -f FILE.yaml`    | Create or update a resource to match a manifest (idempotent)                                   |
| `kubectl apply -f DIR/`         | Apply every manifest in a directory                                                            |
| `kubectl delete -f FILE.yaml`   | Delete whatever that manifest describes                                                        |
| `kubectl delete TYPE NAME`      | Delete a specific resource by name                                                             |
| `kubectl create -f FILE.yaml`   | Create from a manifest; errors if it already exists (`apply` is usually what you want instead) |
| `kubectl edit TYPE NAME`        | Open a resource in `$EDITOR`, apply on save                                                    |
| `kubectl logs POD`              | Show a pod's stdout/stderr                                                                     |
| `kubectl logs -f POD`           | Follow logs live                                                                               |
| `kubectl logs POD -c CONTAINER` | Logs from one container in a multi-container pod                                               |
| `kubectl logs --previous POD`   | Logs from the previous (crashed) instance of the container                                     |
| `kubectl exec -it POD -- sh`    | Open a shell inside a running pod                                                              |
| `kubectl exec POD -- CMD`       | Run a one-off command in a running pod                                                         |

## Common resource types (and their short names)

| Full name                | Short    | Notes                                                                                 |
| :----------------------- | :------- | :------------------------------------------------------------------------------------ |
| `pods`                   | `po`     | The smallest deployable unit — one or more containers                                 |
| `deployments`            | `deploy` | Manages a ReplicaSet of pods, handles rollouts                                        |
| `replicasets`            | `rs`     | Keeps N pod replicas running (usually managed by a Deployment, not hand-edited)       |
| `services`               | `svc`    | Stable network endpoint in front of a set of pods                                     |
| `ingresses`              | `ing`    | HTTP(S) routing into services from outside the cluster                                |
| `configmaps`             | `cm`     | Non-secret config data injected into pods                                             |
| `secrets`                | —        | Like a ConfigMap, but for sensitive values (base64-encoded, not encrypted by default) |
| `namespaces`             | `ns`     | Virtual cluster partition for isolating resources                                     |
| `nodes`                  | `no`     | A worker machine in the cluster                                                       |
| `persistentvolumeclaims` | `pvc`    | A pod's request for durable storage                                                   |
| `statefulsets`           | `sts`    | Like a Deployment, but with stable identities/storage per pod                         |
| `daemonsets`             | `ds`     | Runs one pod per (matching) node                                                      |
| `jobs`                   | —        | Runs pods to completion, for batch work                                               |
| `cronjobs`               | `cj`     | Runs a Job on a schedule                                                              |
| `events`                 | `ev`     | Cluster event log — `kubectl get events --sort-by=.lastTimestamp`                     |

## Context & namespace

| Command                                                 | Does                                                        |
| :------------------------------------------------------ | :---------------------------------------------------------- |
| `kubectl config get-contexts`                           | List available contexts (cluster + user + namespace combos) |
| `kubectl config current-context`                        | Show which context is active                                |
| `kubectl config use-context NAME`                       | Switch context                                              |
| `kubectl config set-context --current --namespace=NAME` | Change the current context's default namespace              |
| `kubectl get pods -n NAMESPACE`                         | Target a specific namespace for one command                 |
| `kubectl get pods -A`                                   | All namespaces (shorthand for `--all-namespaces`)           |
| `kubectl get namespaces`                                | List all namespaces in the cluster                          |

{callout type="tip"}
No namespace flag defaults to whatever the current context's namespace is set to (`default`, unless changed) — `-n` overrides it for a single command without switching context.
{/callout}

## Common flags

| Flag                         | Does                                                                  |
| :--------------------------- | :-------------------------------------------------------------------- |
| `-n, --namespace NAME`       | Target a specific namespace                                           |
| `-A, --all-namespaces`       | Target every namespace                                                |
| `-o wide\|yaml\|json\|name`  | Output format                                                         |
| `-o jsonpath='{.field}'`     | Extract a specific field                                              |
| `-l, --selector KEY=VALUE`   | Filter by label                                                       |
| `-f FILE\|DIR\|-`            | Manifest source (`-` reads stdin)                                     |
| `-w, --watch`                | Stream changes instead of a one-shot snapshot                         |
| `--dry-run=client -o yaml`   | Print what would be created/changed without applying it               |
| `--all`                      | Apply to every resource of that type                                  |
| `-k, --kustomize DIR`        | Apply via a Kustomize overlay directory                               |
| `--context NAME`             | Use a specific context for one command, without switching the default |
| `--field-selector KEY=VALUE` | Filter by a field (e.g. `status.phase=Running`)                       |

## A few useful combinations

```bash
# List every pod across all namespaces with additional columns
kubectl get pods -A -o wide

# List running pods matching the app=web label
kubectl get pods -l app=web --field-selector status.phase=Running

# Watch a deployment rollout until completion
kubectl rollout status deployment/api

# Roll back a deployment to its previous revision
kubectl rollout undo deployment/api

# Scale a deployment to three replicas
kubectl scale deployment/api --replicas=3

# Forward a local port to a service port
kubectl port-forward svc/api 8080:80

# Display live CPU and memory usage (requires metrics-server)
kubectl top pods

# Display the 20 most recent Kubernetes events
kubectl get events --sort-by=.lastTimestamp | tail -20
```
