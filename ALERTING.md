# Alerting

This repository deploys Prometheus, Alertmanager, and delivery rules for Slack
and SMTP email. Alertmanager notification delivery requires provider credentials
and cluster-specific settings that cannot be invented safely by automation.

## Routing

| Alert(s) | Severity | Receiver | Slack | Email |
|---|---|---|---|---|
| `PodCPUUsageAbove50Percent`, `PodMemoryUsageAbove50Percent` | warning | `pod-resource-notifications` | yes | yes |
| `PodCPUUsageAbove70Percent`, `PodMemoryUsageAbove70Percent` | critical | `pod-resource-notifications` | yes | yes |
| `NodeExporterDown`, `NodeDiskSpaceLow`, `KubernetesNodeNotReady`, `PrometheusConfigReloadFailed`, `AlertmanagerDown`, `PrometheusNotConnectedToAlertmanager`, `AlertmanagerNotificationsFailed` | critical | `critical-notifications` | yes | yes |
| `HighNodeCPUUsage`, `HighNodeMemoryUsage`, `KubernetesPodCrashLooping`, `NodePodCapacityHigh`, `PrometheusTargetMissing` | warning | `warning-notifications` | yes | yes |
| Other alerts | default | `default-notifications` | yes | yes |

Pod CPU and memory use each container's configured limit. Containers without a
CPU or memory limit are not evaluated by those rules.

## Root-cause fixes already applied

- Restored the NodePorts for external operator access:
  Prometheus `32090`, Grafana `32000`, and Alertmanager `32093`.
  Firewall access at the node, cloud, or network layer with approved source CIDRs.
- Removed the catch-all Prometheus and Grafana egress rules and replaced them
  with namespace and port-specific allow rules.
- Removed the Slack `channel` override. Incoming Webhooks deliver to the channel
  configured in Slack, avoiding `channel_not_found` from arbitrary channel names.
- Added email delivery to warning notifications.
- Added explicit Prometheus rules for no active Alertmanager target and failed
  Alertmanager Slack/SMTP notifications.
- Added startup, readiness, liveness, and disruption handling to the workloads.
- Added `kube-state-metrics` v2.20.0 and pinned every monitoring image.
- Replaced direct kubelet/cAdvisor TLS bypasses with Kubernetes API proxy scrapes
  and the service-account CA.

## Slack delivery restrictions

An Incoming Webhook is workspace- and channel-specific. Delivery can be blocked by:

- A revoked or expired webhook URL.
- Slack app removal or an organization policy that disables Incoming Webhooks.
- A workspace that requires apps to be explicitly approved.
- A channel deleted, archived, private to another app, or outside the app scope.
- Slack webhook rate limiting or the organization limiting notification volume.

The Slack Incoming Webhook URL must be created after revoking any previously
committed URL. Store only the new URL as
`argocd/apps/10-alertmanager-secret.yaml` key `slack-webhook-url`, then prefer
Sealed Secrets, External Secrets Operator, or ArgoCD Vault Plugin.

The Alertmanager NetworkPolicy permits TCP 443 egress. DNS remains permitted
to CoreDNS on UDP/TCP 53. Alertmanager logs should show `notify attempt` and
provider errors rather than silent routing failures.

Alertmanager groups notifications and applies these delivery limits:

- `group_wait`: 30 seconds, except critical groups: 10 seconds.
- `group_interval`: 5 minutes.
- Pod resources repeat every hour.
- Other routes repeat every 1-4 hours.

These limits reduce Slack flooding but do not change webhook authentication.

## Email delivery restrictions

Update all real SMTP values before first deployment:

- `smtp_smarthost`: provider relay and port.
- `smtp_from`: an address permitted to send for the provider.
- `smtp_auth_username`: provider-approved login.
- `smtp_auth_password_file`: `/etc/alertmanager/secrets/smtp-password`.
- Every `to:` address in the Alertmanager receivers.

The bundled Gmail example requires STARTTLS on port 587 and a provider App
Password or equivalent SMTP credential. Plain example.com addresses and
`CHANGE_ME_SMTP_APP_PASSWORD` cannot deliver mail.

Providers can reject mail for wrong sender identity, authentication, TLS,
recipient policy, DNS reputation, or relay restrictions. SMTP 535 means failed
authentication; 550/553 means a sender or recipient was rejected.

## Operator inputs

### Secrets

Edit or replace `argocd/apps/10-alertmanager-secret.yaml`:

| Key | Value |
|---|---|
| `slack-webhook-url` | New Slack Incoming Webhook URL |
| `smtp-password` | SMTP/App Password for the configured provider |

Edit or replace `argocd/apps/10-secret.yaml` for the Grafana admin credentials.
The Grafana password placeholder must be rotated before exposing Grafana.

### Cluster-specific settings

The PVs in `argocd/apps/20-local-pvs.yaml` are pinned to `k8s-worker1`.
If your worker node differs, update the hostname using the value returned by:

```bash
kubectl get nodes -o wide
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.labels.kubernetes\.io/hostname}{"\n"}{end}'
```

Create and set ownership of the local directories on that node:

```bash
sudo mkdir -p /mnt/k8s-data/{prometheus,grafana,alertmanager}
sudo chown -R 65534:65534 /mnt/k8s-data/{prometheus,grafana,alertmanager}
```

If the cluster has dynamic block/file storage, use that StorageClass instead of
the local PV manifests. Local storage ties each StatefulSet/PVC to one node and
is not highly available.

## Required deployment checks

```bash
kubectl get nodes -o wide
kubectl get ns monitoring node-metrics --show-labels
kubectl -n monitoring get pods,pvc
kubectl -n node-metrics get pods -o wide
kubectl -n kube-system get deploy kube-state-metrics
```

Port-forward for local verification:

```bash
kubectl -n monitoring port-forward svc/prometheus 9090:9090 &
kubectl -n monitoring port-forward svc/alertmanager 9093:9093 &
```

Open Prometheus and confirm:

- `node-exporter`, `kube-state-metrics`, `cadvisor`, `kubelet`, and
  `alertmanager` targets are UP.
- `/api/v1/alertmanagers` lists Alertmanager as `active`.
- `/rules` loads the alert rule groups without errors.

Reload configuration after a ConfigMap or Secret update:

```bash
curl -sS -X POST http://localhost:9090/-/reload
curl -sS -X POST http://localhost:9093/-/reload
```

## End-to-end delivery test

This synthetic critical alert goes through the pod-resource route and sends Slack
and email notifications:

```bash
curl -sS -X POST http://localhost:9093/api/v2/alerts \
  -H 'Content-Type: application/json' \
  -d '[
    {
      "labels": {
        "alertname": "PodCPUUsageAbove70Percent",
        "severity": "critical",
        "category": "pod-resources",
        "namespace": "test",
        "pod": "delivery-test",
        "container": "test"
      },
      "annotations": {
        "summary": "DELIVERY TEST - ignore",
        "description": "Synthetic alert to verify Slack and email delivery."
      }
    }
  ]'
```

Read the provider result:

```bash
kubectl -n monitoring logs statefulset/alertmanager --tail=300
kubectl -n monitoring get pods
```

Typical log signatures:

- Slack `404`, `invalid_token`, `channel_not_found`, or `410`: the webhook is
  revoked, wrong, or the app/channel can no longer receive it.
- Slack `429`: the provider rate limit was hit. Check grouping and repeat intervals.
- SMTP `535`: authentication failed.
- SMTP `550` or `553`: sender or recipient was rejected.
- DNS or connection timeout: verify DNS and the SMTP/HTTPS NetworkPolicy egress.
- `unsupported protocol scheme`: the webhook value is placeholder or malformed.

## Remaining production recommendations

- Source all credentials from a secrets manager; never commit real tokens or
  passwords.
- Run Alertmanager, Prometheus, and Grafana with an HA-capable StorageClass and
  cluster for higher availability. The bundled local-PV design is intentionally
  single-node.
- Add an external heartbeat/watchdog receiver for `Watchdog` because an
  Alertmanager or Prometheus outage cannot reliably deliver an alert about itself.
- Add an authenticated Ingress or gateway if UI/API access beyond port-forward
  is required.
- Confirm the Jenkins pod labels match `app: jenkins` before relying on Jenkins
  scrape coverage.
