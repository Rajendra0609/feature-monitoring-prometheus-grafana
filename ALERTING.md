# Alerting

How alerting is wired in this repo, what was fixed, what you must do by hand
before it can deliver, and how to prove delivery end to end.

## Routing

| Alert(s) | Severity | Receiver | Slack | Email |
|---|---|---|---|---|
| `PodCPUUsageAbove50Percent`, `PodMemoryUsageAbove50Percent` | warning | `pod-resource-notifications` | yes | yes |
| `PodCPUUsageAbove70Percent`, `PodMemoryUsageAbove70Percent` | critical | `pod-resource-notifications` | yes | yes |
| `NodeExporterDown`, `NodeDiskSpaceLow`, `KubernetesNodeNotReady`, `PrometheusConfigReloadFailed`, `AlertmanagerDown` | critical | `critical-notifications` | yes | yes |
| `HighNodeCPUUsage`, `HighNodeMemoryUsage`, `KubernetesPodCrashLooping`, `NodePodCapacityHigh`, `PrometheusTargetMissing` | warning | `warning-notifications` | yes | no |

Pod thresholds are a percentage of each container's **limit** (`resources.limits`),
measured from cAdvisor. A container with no limit is not evaluated, because there
is nothing to measure against. The 50% and 70% thresholds are separate alert names,
so both notifications are delivered and neither suppresses the other.

## What was wrong

| # | Problem | Effect | Fix |
|---|---|---|---|
| 1 | No per-pod CPU/memory alerts existed | A pod at 50% or 70% never alerted | Added four `pod-resource-alerts` rules |
| 2 | SMTP password was `CHANGE_ME...`; from/auth/to were `example.com` | Email could never send | Documented as required manual steps (below) |
| 3 | Slack webhook URL was committed in plaintext | Credential exposed in Git history; likely revoked or invalid | Removed from the file; **rotate it** |
| 4 | Warning alerts routed to Slack only | Warnings never reached email | Pod-resource alerts route to Slack and email |
| 5 | Titles/descriptions used `.CommonAnnotations` | Grouped notifications arrived with blank summaries | Templates loop over `.Alerts`; subjects use `.GroupLabels` |
| 6 | Inhibit rule matched only `alertname`+`namespace` | One pod's critical could suppress another pod's warning | Scoped to `pod`, `container`, `instance` |
| 7 | `KubernetesPodCrashLooping`, `KubernetesNodeNotReady`, `NodePodCapacityHigh` depended on kube-state-metrics, which was never deployed | Those rules could never fire | Added `15-kube-state-metrics.yaml`; narrowed the scrape to `http-metrics` |
| 8 | `node-metrics` namespace defined twice with different Pod Security levels | Effective policy depended on apply order; `baseline` would reject node-exporter | Single definition, `privileged` |

## Values you must supply

Nothing else in the repo needs a key or token. Prometheus and the kubelet/cAdvisor
scrapes authenticate with the pod's built-in service-account token.

**Secrets** (`argocd/apps/10-alertmanager-secret.yaml`). Do not commit the real values.
Store them with Sealed Secrets, External Secrets, or ArgoCD Vault Plugin.

| Key | What to provide |
|---|---|
| `slack-webhook-url` | A new Slack Incoming Webhook URL, created after revoking the old one |
| `smtp-password` | SMTP password for your mail provider. Gmail: a 16-character App Password (2FA required). SES or SendGrid: the SMTP credential they issue |

**Non-secret settings** (`argocd/apps/20-alertmanager-configmap.yaml`)

| Setting | Current placeholder | Notes |
|---|---|---|
| `smtp_smarthost` | `smtp.gmail.com:587` | Change if you do not use Gmail |
| `smtp_from` | `alertmanager@example.com` | Sender address |
| `smtp_auth_username` | `alertmanager@example.com` | SMTP login; often the same as the sender |
| `to:` | `oncall@example.com` | Recipient. Appears once in each of three receivers (default, critical, pod-resource). Change all three |

**Cluster-specific value** (`argocd/apps/20-local-pvs.yaml`)

- `k8s-worker1` appears in all three PVs. Replace it with the hostname from `kubectl get nodes`.

**Optional**

- `channel: '#all-alert-manager'` in the Slack receivers is a label only. Slack webhooks post to the channel they were created for, so it can stay as is.
- The kube-state-metrics image (`registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.13.0` in `15-kube-state-metrics.yaml`) must be pullable from your cluster. If you use a private registry mirror, change the image path.
- The Grafana admin password in `argocd/apps/10-secret.yaml` is already set. It is not needed for alerting, but it should be rotated (see limitations below).

## Required manual steps before first deploy

1. **Supply the values above.** Rotate the Slack webhook: revoke the old one in Slack
   (Apps, Incoming Webhooks), create a new one, and store it as `slack-webhook-url`
   through Sealed Secrets, External Secrets, or ArgoCD Vault Plugin. Do not commit it.
2. **Set SMTP.** In `20-alertmanager-configmap.yaml`, set `smtp_from`,
   `smtp_auth_username`, `smtp_smarthost` if needed, and the three `to:` addresses.
   Set `smtp-password` in the secret. Until these are real, email will fail to send.
3. **Check the worker hostname.** Run `kubectl get nodes`. If it differs from
   `k8s-worker1`, update the three `values:` lines in `20-local-pvs.yaml`. Otherwise
   Prometheus and Alertmanager stay `Pending` and nothing is sent.
4. **Create the host directories** `/mnt/k8s-data/{prometheus,grafana,alertmanager}`
   on that node, owned by uid 65534 (`chown 65534:65534`), since the pods run as
   that user.
5. **Confirm kube-state-metrics is not already installed** in `kube-system`. If it
   is, delete `15-kube-state-metrics.yaml` to avoid two competing deployments.

## Applying changes

ConfigMap edits do not reload automatically. Prometheus and Alertmanager read their
config at startup, so after ArgoCD syncs, trigger a reload:

```bash
kubectl -n monitoring port-forward svc/prometheus 9090:9090 &
kubectl -n monitoring port-forward svc/alertmanager 9093:9093 &
curl -s -X POST http://localhost:9090/-/reload   # Prometheus (lifecycle is enabled)
curl -s -X POST http://localhost:9093/-/reload   # Alertmanager
```

## Verification

**1. Platform health**

```bash
kubectl get nodes -o wide
kubectl get ns node-metrics --show-labels          # expect pod-security...enforce=privileged
kubectl -n monitoring get pods
kubectl -n node-metrics get pods -o wide           # one node-exporter per node
kubectl -n kube-system get deploy kube-state-metrics
```

**2. Prometheus targets and rules.** Open `http://localhost:9090/targets` and confirm
`node-exporter`, `kube-state-metrics`, `cadvisor`, `kubelet`, and `alertmanager` are
UP. Open `http://localhost:9090/rules` and confirm the `pod-resource-alerts` group
loaded with no errors. Then check `http://localhost:9090/api/v1/alertmanagers`: the
Alertmanager must be listed as `active`, or Prometheus is not sending alerts at all.

**3. See what the pod alerts evaluate.** Paste this into the Prometheus UI to see
each container's current CPU percentage of its limit. The alert uses the same
expression with `> 50` / `> 70` appended:

```promql
sum by (namespace, pod, container) (rate(container_cpu_usage_seconds_total{container!="", container!="POD"}[5m]))
/
(
  max by (namespace, pod, container) (container_spec_cpu_quota{container!="", container!="POD"} > 0)
  /
  max by (namespace, pod, container) (container_spec_cpu_period{container!="", container!="POD"})
)
* 100
```

Memory, as a percentage of limit:

```promql
sum by (namespace, pod, container) (container_memory_working_set_bytes{container!="", container!="POD"})
/
max by (namespace, pod, container) (container_spec_memory_limit_bytes{container!="", container!="POD"} > 0)
* 100
```

**4. Find pods that the pod alerts cannot see** (no CPU or memory limit):

```bash
kubectl get pods -A -o json | jq -r '.items[] | .metadata.namespace as $ns | .metadata.name as $p
  | .spec.containers[] | select(.resources.limits.cpu==null or .resources.limits.memory==null)
  | "\($ns)/\($p)/\(.name)"'
```

**5. End-to-end delivery test.** This sends a real Slack message and a real email
labelled as a test. It resolves automatically after 5 minutes and sends a resolved
notice:

```bash
curl -s -X POST http://localhost:9093/api/v2/alerts -H 'Content-Type: application/json' -d '[
  {"labels":{"alertname":"PodCPUUsageAbove70Percent","severity":"critical",
             "category":"pod-resources","namespace":"test","pod":"delivery-test","container":"test"},
   "annotations":{"summary":"DELIVERY TEST - ignore","description":"Synthetic alert to verify Slack and email delivery."}}
]'
```

If Slack or email does not receive it, read the reason in the Alertmanager logs:

```bash
kubectl -n monitoring logs statefulset/alertmanager --tail=200 | grep -iE "notify|error"
```

Typical causes:

- Slack `404`, `invalid_token`, `channel_not_found`, or `410`: the webhook is revoked or wrong. Create a new one.
- SMTP `535` (auth failed): wrong App Password or username.
- SMTP `550`/`553` (sender or recipient rejected): `smtp_from` or `to` is invalid for that provider.
- TLS or connection errors: check `smtp_smarthost`, port 587, and the NetworkPolicy egress rules.

## Known limitations and recommendations (not changed)

- **Alertmanager outages cannot alert on themselves.** `AlertmanagerDown` is delivered
  through Alertmanager, so it fails silently when Alertmanager is the thing that is
  down. Add an external dead-man's switch: a `Watchdog` alert that always fires, sent to
  a heartbeat service (healthchecks.io, Cronitor, etc.) that pages you when it stops.
- **Alertmanager and Prometheus are exposed on NodePorts (32093, 32090) to `0.0.0.0/0`.**
  The Alertmanager API has no authentication, so anyone who can reach it can create or
  expire silences and suppress alerts. Restrict the source CIDR, or switch to ClusterIP
  and use port-forward.
- **Grafana admin password is committed in plaintext** (`argocd/apps/10-secret.yaml`).
  Rotate it and move it to a secrets manager. This is outside alerting but has the same
  exposure.
- **The Prometheus egress policy ends with `- {}`**, which allows all egress, so the
  specific egress rules above it have no effect. Tighten it if you need that restriction.
- **Pods without limits are not covered** by the pod alerts. Use check 4 above to find
  them. Either set limits, or add an alert based on node capacity.
- **Percent of limit, not request.** If you meant percent of *request*, switch the
  denominator to `kube_pod_container_resource_requests` (now available via kube-state-metrics).
- **`for: 1m`** on the pod alerts suppresses single-sample spikes. Set `for: 0m` for
  notifications the moment a threshold is crossed.
- **Node-level thresholds are unchanged** (CPU 85%, memory 90%). Only pod-level alerts
  use 50% and 70%.
- **Documentation drift.** The README and `.argocdignore` refer to a `02-monitoring/`
  layout and `argocd/01-app-of-apps.yaml`, which are not in this repository. The ArgoCD
  root application definitions were not in the upload, so I could not verify sync
  waves or the application source path.
- **Jenkins metrics Service** selects `app: jenkins`. Confirm that matches your pod labels
  (`kubectl -n jenkins get pods --show-labels`), or the `jenkins` scrape job has no targets.
