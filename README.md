# Production Observability Stack — Kubernetes (ArgoCD GitOps)

This repository is the **GitOps source of truth** for the production observability stack.
All changes are applied to the cluster by ArgoCD — **no manual `kubectl apply` needed**.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Kubernetes Cluster                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────────────┐         ┌─────────────────────┐                     │
│  │   monitoring NS     │         │   node-metrics NS   │                     │
│  │   (restricted)      │         │   (baseline)        │                     │
│  │                     │         │                     │                     │
│  │  ┌───────────────┐  │         │  ┌───────────────┐  │                     │
│  │  │   Prometheus  │◄─┼─────────┼──│ Node Exporter │  │                     │
│  │  │  StatefulSet  │  │  scrape │  │  DaemonSet    │  │                     │
│  │  │  :9090        │  │         │  │  :9100        │  │                     │
│  │  └───────┬───────┘  │         │  └───────────────┘  │                     │
│  │          │          │         └─────────────────────┘                     │
│  │  ┌───────▼───────┐  │                                                      │
│  │  │    Grafana    │  │  query                                               │
│  │  │  Deployment   │──┼──► Prometheus :9090                                 │
│  │  │  :3000        │  │                                                      │
│  │  └───────────────┘  │                                                      │
│  └─────────────────────┘                                                      │
│                                                                               │
│  Also scraped by Prometheus:                                                  │
│    Jenkins (jenkins NS) · Ingress-Nginx · Kubelet · cAdvisor · kube-apiserver│
└───────────────────────────────────────────────────────────────────────────────┘
```

## Component Versions

| Component     | Version      |
|---------------|--------------|
| Node Exporter | v1.13.1      |
| kube-state-metrics | v2.20.0 |
| Prometheus    | v3.16.0      |
| Alertmanager  | v0.35.1      |
| Grafana       | 13.3.2       |

---

## GitOps Workflow (ArgoCD)

```
Git Push → ArgoCD detects diff → syncs to cluster (automated)
```

All resources are managed by the root Application:

```
observability-root (argocd/01-app-of-apps.yaml)
└── argocd/apps/ (recursive Kubernetes manifests)
```

Filename prefixes document the intended apply order; storage and namespace
managers should remain available before StatefulSets are reconciled.

---

## Bootstrap (First-Time Setup)

> Only needed once. After this, ArgoCD manages everything automatically.

### Prerequisites

- ArgoCD installed and running in your cluster (`argocd` namespace)
- `kubectl` configured against your cluster
- This repository pushed to your Git remote

### Step 1 — Update the repo URL

Replace `REPLACE_WITH_YOUR_REPO_URL` in every file under `argocd/` with your actual Git remote, e.g.:

```bash
find argocd/ -name "*.yaml" -exec sed -i \
  's|REPLACE_WITH_YOUR_REPO_URL|https://github.com/YOUR_ORG/prod-observability-v2.git|g' {} +
```

### Step 2 — Update the PersistentVolume node name

The PVs in `argocd/apps/20-local-pvs.yaml` are pinned to `k8s-worker1`. If your worker has a different hostname, update the `values` entries:

```bash
kubectl get nodes  # find your worker node name
```

### Step 3 — Apply the AppProject and Root Application

```bash
# Create the ArgoCD project
kubectl apply -f argocd/00-project.yaml

# Bootstrap the App of Apps (this one-time apply triggers everything else)
kubectl apply -f argocd/01-app-of-apps.yaml
```

ArgoCD will now reconcile the full `argocd/apps` directory automatically.

### Step 4 — Watch the sync

```bash
# Via CLI
argocd app list
argocd app get observability-root

# Via UI — open the ArgoCD dashboard and look for the observability-root app
```

---

## Making Changes

```bash
# 1. Edit the manifests in this repo
vi argocd/apps/20-configmap.yaml

# 2. Commit and push
git add -A && git commit -m "feat: add alertmanager scrape target"
git push

# 3. ArgoCD auto-syncs within 3 minutes (default polling interval)
#    Or trigger immediately:
argocd app sync observability-root
```

---

## Accessing Services

### NodePort

| Service | NodePort | Cluster URL |
|---|---:|---|
| Prometheus | `32090` | `http://<NODE_IP>:32090` |
| Grafana | `32000` | `http://<NODE_IP>:32000` |
| Alertmanager | `32093` | `http://<NODE_IP>:32093` |

Restrict firewall or load-balancer access with your organization's approved
source CIDRs. Prometheus, Grafana, and the Alertmanager API should not be
exposed to untrusted networks without authentication.

### Port Forward (local access)

```bash
kubectl port-forward -n monitoring svc/prometheus 9090:9090
kubectl port-forward -n monitoring svc/grafana 3000:3000
kubectl port-forward -n monitoring svc/alertmanager 9093:9093
```

---

## Directory Structure

```
prod-observability-v2/
├── .argocdignore                    ← tells ArgoCD what NOT to apply
├── argocd/
│   ├── 00-project.yaml             ← AppProject (observability)
│   ├── 01-app-of-apps.yaml         ← Root Application — bootstrap this once
│   └── apps/
│       ├── 00-*.yaml               ← namespaces and default-deny policy
│       ├── 10-*.yaml               ← storage, RBAC, Secrets, and network policies
│       ├── 15-*.yaml               ← kube-state-metrics and additional RBAC
│       ├── 20-*.yaml               ← Prometheus, Alertmanager, and Grafana config
│       ├── 30-*.yaml               ← Services and storage claims
│       ├── 40-*.yaml               ← workloads and PodDisruptionBudgets
│       └── 50-service.yaml         ← Grafana Service
```

---

## Alerting

Alert routing, thresholds (per-pod CPU and memory at 50% warning and 70% critical,
delivered to Slack and email), required manual steps, and the end-to-end delivery
test are documented in [ALERTING.md](ALERTING.md). Read it before the first deploy:
the Slack webhook must be rotated and the SMTP credentials must be set.

---

## Security Notes

### Secret Management

`argocd/apps/10-secret.yaml` and `argocd/apps/10-alertmanager-secret.yaml`
contain operator-supplied credential placeholders. Replace them and preferably
move them to one of:

- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) — encrypt secrets in Git
- [External Secrets Operator](https://external-secrets.io/) — pull secrets from Vault / AWS SSM
- ArgoCD Vault Plugin — render secrets at sync time

### Pod Security

- All containers run as non-root with read-only root filesystems
- `ALL` capabilities dropped
- Seccomp `RuntimeDefault` profiles applied
- Network Policies restrict inter-namespace traffic

---

## Troubleshooting

```bash
# Check ArgoCD sync status
argocd app list
argocd app get observability-root

# Force a sync
argocd app sync observability-root --prune

# Check pod status
kubectl get pods -n monitoring
kubectl get pods -n node-metrics
kubectl get pvc -n monitoring

# View logs
kubectl logs -n monitoring statefulset/prometheus
kubectl logs -n monitoring deployment/grafana
kubectl logs -n monitoring statefulset/alertmanager --tail=200
kubectl logs -n node-metrics ds/node-exporter

# Check PVC binding
kubectl get pvc -A
```

---

## Environment Variables (PV Configuration)

Edit `argocd/apps/20-local-pvs.yaml` and replace the `values` hostname directly.
The old `WORKER_NODE_NAME` shell variable from `apply-all.sh` is no longer used.

```yaml
values: ["k8s-worker1"]   # kubernetes.io/hostname label from: kubectl get nodes
```
