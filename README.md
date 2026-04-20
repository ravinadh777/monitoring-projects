# monitoring-projects
# 🔭 Kubernetes Monitoring Stack
### Prometheus · Alertmanager · Grafana · PromQL · Webhook Alerting

> Complete monitoring setup for a Kubernetes cluster using `kube-prometheus-stack` on AWS EC2 with Kind — from zero to firing alerts with webhook notifications.

---

## 📋 Table of Contents

- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Component Details](#component-details)
- [Alerting Setup](#alerting-setup)
- [PromQL Query Reference](#promql-query-reference)
- [Grafana Dashboards](#grafana-dashboards)
- [Accessing the UIs](#accessing-the-uis)
- [Troubleshooting](#troubleshooting)
- [Production Checklist](#production-checklist)

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        AWS EC2 Instance                         │
│                                                                 │
│   ┌─────────────────── Kind Cluster ──────────────────────┐    │
│   │                                                        │    │
│   │   ┌──────────────┐     scrapes      ┌──────────────┐  │    │
│   │   │ Node Exporter│◄────────────────│              │  │    │
│   │   │  :9100       │                 │  Prometheus  │  │    │
│   │   └──────────────┘                 │   Server     │  │    │
│   │                                    │   :9090      │  │    │
│   │   ┌──────────────┐     scrapes     │              │  │    │
│   │   │ kube-state-  │◄────────────────│              │  │    │
│   │   │ metrics :8080│                 └──────┬───────┘  │    │
│   │   └──────────────┘                        │          │    │
│   │                                    fires alerts       │    │
│   │   ┌──────────────┐                        │          │    │
│   │   │  Grafana     │                        ▼          │    │
│   │   │  :3000       │              ┌──────────────────┐ │    │
│   │   └──────────────┘              │  Alertmanager    │ │    │
│   │                                 │  :9093           │ │    │
│   │   ┌──────────────┐              └────────┬─────────┘ │    │
│   │   │  Prometheus  │                       │           │    │
│   │   │  Operator    │              webhook POST         │    │
│   │   └──────────────┘                       │           │    │
│   └───────────────────────────────────────── │ ──────────┘    │
│                                              ▼                 │
└─────────────────────────────────────────────────────────────────┘
                                    ┌──────────────────┐
                                    │   webhook.site   │
                                    │  (or Slack /     │
                                    │   PagerDuty)     │
                                    └──────────────────┘
```

### Data Flow

```
Node Exporter (9100)  ──► Prometheus scrapes every 15s
kube-state-metrics    ──► Prometheus stores in TSDB
                              │
                              ▼
                    Evaluates PrometheusRules every 1m
                              │
                    inactive → pending → firing
                              │
                              ▼
                        Alertmanager (9093)
                              │
                    groups → deduplicates → routes
                              │
                              ▼
                    Webhook POST (JSON payload)
```

---

## ✅ Prerequisites

| Tool | Purpose | Install |
|------|---------|---------|
| Docker | Container runtime for Kind | `sudo apt install -y docker.io` |
| Kind | Kubernetes IN Docker | See install script |
| kubectl | Kubernetes CLI | See install script |
| Helm | Package manager | See install script |
| AWS EC2 | Ubuntu 22.04, t2.medium+ | 2 vCPU, 4GB RAM minimum |

### One-shot install script

```bash
#!/bin/bash
set -e

# System update
sudo apt update -y

# Docker
sudo apt install -y docker.io
sudo systemctl start docker && sudo systemctl enable docker
sudo usermod -aG docker $USER && newgrp docker

# kubectl
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s \
  https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# Kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x kind && sudo mv kind /usr/local/bin/

# Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

---

## 🚀 Quick Start

### 1. Create Kubernetes cluster

```bash
kind create cluster --name demo-cluster
kubectl get nodes
kubectl cluster-info --context kind-demo-cluster
```

### 2. Deploy monitoring stack

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack

# Watch pods come up (takes ~3 minutes)
kubectl get pods -w
```

### 3. Configure webhook alerting

```bash
kubectl create secret generic \
  alertmanager-monitoring-kube-prometheus-alertmanager \
  --from-literal=alertmanager.yaml='
global:
  resolve_timeout: 5m
route:
  group_by: ["alertname"]
  group_wait: 10s
  group_interval: 5m
  repeat_interval: 1h
  receiver: webhook
receivers:
  - name: webhook
    webhook_configs:
      - url: "https://webhook.site/YOUR-UNIQUE-ID"
        send_resolved: true
' \
  --dry-run=client -o yaml | kubectl apply -f -

# Restart alertmanager to pick up config
kubectl rollout restart statefulset/alertmanager-monitoring-kube-prometheus-alertmanager
```

> Get a free webhook URL from [webhook.site](https://webhook.site)

### 4. Create a CPU alert rule

```bash
cat <<EOF | kubectl apply -f -
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: cpu-alert
  namespace: default
  labels:
    release: monitoring        # MUST match helm release name
spec:
  groups:
    - name: node.rules
      rules:
        - alert: HighCPUUsage
          expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 20
          for: 30s
          labels:
            severity: warning
          annotations:
            summary: "High CPU on {{ \$labels.instance }}"
            description: "CPU usage is above 20% on {{ \$labels.instance }}"
EOF
```

### 5. Trigger a test alert

```bash
sudo apt install stress -y
stress --cpu 4 --timeout 120
```

Then check your webhook.site URL — you'll see a `POST` with `"status": "firing"`.

---

## 🧩 Component Details

### Prometheus Server
- **Port:** 9090
- **Role:** Scrapes metrics, stores TSDB, evaluates alert rules, serves PromQL API
- **Scrape interval:** 15s (default)
- **Evaluation interval:** 1m (default)
- **Storage:** Local TSDB, default retention 15 days

### Node Exporter
- **Port:** 9100
- **Role:** Exposes OS-level metrics — CPU, memory, disk, network
- **Runs as:** DaemonSet (one per node)
- **Endpoint:** `http://NODE_IP:9100/metrics`

### kube-state-metrics
- **Port:** 8080
- **Role:** Exposes Kubernetes API state — pod status, deployment replicas, resource requests/limits
- **Key metrics:** `kube_pod_status_phase`, `kube_deployment_spec_replicas`, `kube_node_status_condition`

### Alertmanager
- **Port:** 9093
- **Role:** Receives firing alerts from Prometheus, deduplicates, groups, routes to receivers
- **Config:** Stored in Kubernetes Secret `alertmanager-<release>-kube-prometheus-alertmanager`

### Grafana
- **Port:** 3000
- **Role:** Visualization layer, connects to Prometheus as datasource
- **Default login:** `admin` / get password with command below

```bash
kubectl get secret monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode
```

### Prometheus Operator
- **Role:** Watches for CRDs (`PrometheusRule`, `ServiceMonitor`, `PodMonitor`) and auto-loads them into Prometheus without restarts

---

## 🔔 Alerting Setup

### Alert Lifecycle

```
inactive  →  pending  →  firing  →  resolved
              (for: 30s)    │
                             └──► Alertmanager ──► Webhook POST
```

| State | Meaning |
|-------|---------|
| `inactive` | Expression is false. No alert. |
| `pending` | Expression is true, waiting for `for` duration to confirm. |
| `firing` | Confirmed. Alert sent to Alertmanager. |
| `resolved` | Was firing, now false. Resolution notification sent if `send_resolved: true`. |

### Production Alert Rules

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: infrastructure-alerts
  namespace: default
  labels:
    release: monitoring
spec:
  groups:
    - name: node.rules
      rules:

        - alert: HighCPUUsage
          expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 80
          for: 2m
          labels:
            severity: warning
          annotations:
            summary: "High CPU on {{ $labels.instance }}"

        - alert: HighMemoryUsage
          expr: 100 * (1 - node_memory_MemAvailable_bytes/node_memory_MemTotal_bytes) > 85
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "High memory on {{ $labels.instance }}"

        - alert: DiskWillFillIn4Hours
          expr: predict_linear(node_filesystem_avail_bytes[1h], 4*3600) < 0
          for: 30m
          labels:
            severity: critical
          annotations:
            summary: "Disk predicted to fill in 4 hours"

        - alert: PodCrashLooping
          expr: increase(kube_pod_container_status_restarts_total[1h]) > 3
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Pod {{ $labels.pod }} is crash-looping"
```

### Webhook Payload

When an alert fires, your webhook receives:

```json
{
  "receiver": "webhook",
  "status": "firing",
  "alerts": [
    {
      "status": "firing",
      "labels": {
        "alertname": "HighCPUUsage",
        "severity": "warning",
        "instance": "10.244.0.5:9100"
      },
      "annotations": {
        "summary": "High CPU on 10.244.0.5:9100",
        "description": "CPU usage is above 20%"
      },
      "startsAt": "2026-04-20T13:22:00Z",
      "fingerprint": "a6f3c8d2e1b4"
    }
  ],
  "groupLabels": { "alertname": "HighCPUUsage" },
  "commonLabels": { "severity": "warning" }
}
```

---

## 📊 PromQL Query Reference

### CPU

```promql
# CPU usage % per node
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Filter to specific mode
node_cpu_seconds_total{mode="idle"}

# Top 5 pods by CPU
topk(5, rate(container_cpu_usage_seconds_total{container!=""}[5m]))

# CPU throttling % (detect containers hitting limits)
rate(container_cpu_cfs_throttled_seconds_total[5m])
/ rate(container_cpu_cfs_periods_total[5m]) * 100
```

### Memory

```promql
# Memory used %
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)

# Memory used in GB
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / 1024 / 1024 / 1024

# Top 5 pods by memory
topk(5, container_memory_working_set_bytes{container!=""})

# OOMKilled in last hour
increase(kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}[1h]) > 0
```

### Disk

```promql
# Disk used % per mount
100 * (1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}
       / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"})

# Predict disk full (in 4 hours)
predict_linear(node_filesystem_avail_bytes[1h], 4 * 3600) < 0

# Disk read rate
rate(node_disk_read_bytes_total[5m])

# Disk write rate
rate(node_disk_written_bytes_total[5m])
```

### Network

```promql
# Receive rate (bytes/sec)
rate(node_network_receive_bytes_total{device!~"lo|veth.*"}[5m])

# Transmit rate (bytes/sec)
rate(node_network_transmit_bytes_total{device!~"lo|veth.*"}[5m])
```

### Kubernetes

```promql
# Running pods per namespace
count by(namespace) (kube_pod_status_phase{phase="Running"})

# Pods NOT running
kube_pod_status_phase{phase!="Running", phase!="Succeeded"}

# Deployment replicas mismatch
kube_deployment_status_replicas_available != kube_deployment_spec_replicas

# Node not ready
kube_node_status_condition{condition="Ready", status!="true"}

# Pods restarting
increase(kube_pod_container_status_restarts_total[1h]) > 3

# Node CPU pressure (requested vs allocatable)
sum by(node) (kube_pod_container_resource_requests{resource="cpu"})
/ sum by(node) (kube_node_status_allocatable{resource="cpu"}) * 100
```

### Label Matching Cheatsheet

| Syntax | Meaning |
|--------|---------|
| `{label="value"}` | Exact match |
| `{label!="value"}` | Not equal |
| `{label=~"val.*"}` | Regex match |
| `{label!~"val.*"}` | Regex not match |
| `by(label1, label2)` | Keep these labels in aggregation |
| `without(label)` | Drop this label, keep all others |

---

## 📈 Grafana Dashboards

### Pre-built (included with kube-prometheus-stack)

| Dashboard | ID | What it shows |
|-----------|-----|--------------|
| Node Exporter Full | `1860` | CPU, memory, disk, network per node |
| K8s Compute / Cluster | built-in | Cluster-wide resource usage by namespace |
| K8s Compute / Pod | built-in | Per-pod CPU/memory vs limits |
| Alertmanager | built-in | Active alerts, silences |

**Import dashboard 1860:**
> Dashboards → Import → Enter `1860` → Select Prometheus datasource → Import

### Key Panels to Build

```promql
# CPU Gauge
avg(100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100))

# Memory Time Series
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)

# Pod Count by Phase
count by(phase) (kube_pod_status_phase)

# Active Alerts Count
count(ALERTS{alertstate="firing"})
```

---

## 🖥️ Accessing the UIs

```bash
# Prometheus UI
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 --address 0.0.0.0
# → http://YOUR-EC2-IP:9090

# Grafana
kubectl port-forward svc/monitoring-grafana 3000:80 --address 0.0.0.0
# → http://YOUR-EC2-IP:3000

# Alertmanager
kubectl port-forward svc/monitoring-kube-prometheus-alertmanager 9093:9093 --address 0.0.0.0
# → http://YOUR-EC2-IP:9093

# Run in background (nohup)
nohup kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 --address 0.0.0.0 > prometheus.log 2>&1 &
```

> **AWS tip:** Open ports `9090`, `9093`, `3000` in your EC2 Security Group inbound rules.

---

## 🔧 Troubleshooting

| Symptom | Where to look | Fix |
|---------|--------------|-----|
| Alert not firing | Prometheus UI → Alerts tab | Check `release: monitoring` label on PrometheusRule matches helm release name |
| Alert stuck in pending | Prometheus UI → Alerts tab | Reduce `for` duration for testing, or check expression evaluates correctly |
| Alertmanager not receiving | `kubectl logs statefulset/alertmanager-...` | Verify secret name: `alertmanager-<release>-kube-prometheus-alertmanager` |
| Webhook not receiving POST | Alertmanager UI → Status → Config | Check route receiver name matches exactly |
| Grafana shows no data | Connections → Datasources → Test | Use internal URL: `http://prometheus-operated:9090` |
| Pod crashlooping | `kubectl describe pod <name>` | Usually resource limits — check events for OOMKilled |

### Useful debug commands

```bash
# Check alertmanager config was applied
kubectl get secret alertmanager-monitoring-kube-prometheus-alertmanager \
  -o jsonpath='{.data.alertmanager\.yaml}' | base64 --decode

# Check PrometheusRules were loaded
kubectl get prometheusrules

# Check alertmanager logs
kubectl logs statefulset/alertmanager-monitoring-kube-prometheus-alertmanager -f

# Check prometheus operator logs
kubectl logs deployment/monitoring-kube-prometheus-operator -f

# Manually test PromQL expression
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090
# Visit http://localhost:9090 → Graph → paste expression
```

---

## ✅ Production Checklist

### Storage
- [ ] Mount PVC for Prometheus (data lost on pod restart without it)
- [ ] Set retention: `--storage.tsdb.retention.time=30d`
- [ ] For long-term storage: add Thanos/Cortex sidecar with S3

### High Availability
- [ ] Prometheus: 2 replicas
- [ ] Alertmanager: 3 replicas (clustering)
- [ ] Grafana: external PostgreSQL instead of SQLite

### Security
- [ ] Expose UIs behind ingress with TLS — not raw port-forward
- [ ] Store webhook URLs in Kubernetes Secrets or Vault
- [ ] Apply network policies to restrict /metrics access

### Alert Quality
- [ ] Every alert has a `runbook` URL in annotations
- [ ] `for` duration ≥ 2m for CPU, ≥ 5m for memory (prevents flapping)
- [ ] `inhibit_rules` configured (suppress warning when critical fires for same instance)
- [ ] Dead man's switch alert configured (always-firing alert to confirm alerting works)
- [ ] Every rule tested by manually triggering the condition

---

## 📁 File Structure

```
.
├── README.md
├── install.sh                  # One-shot prerequisite installer
├── alerts/
│   ├── cpu-alert.yaml          # HighCPUUsage PrometheusRule
│   ├── memory-alert.yaml       # HighMemoryUsage PrometheusRule
│   └── infrastructure-alerts.yaml  # Full production alert set
└── alertmanager/
    └── alertmanager-config.yaml    # Alertmanager webhook config
```

---

## 🔗 References

- [kube-prometheus-stack Helm chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
- [Prometheus Operator docs](https://prometheus-operator.dev/)
- [PromQL docs](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/)
- [Grafana dashboard import](https://grafana.com/dashboards)
- [webhook.site — free webhook testing](https://webhook.site)

---

> Built and tested on: Kind cluster · AWS EC2 ap-south-1 · kube-prometheus-stack · Alertmanager/0.32.0
