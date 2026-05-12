# Prometheus + Grafana Monitoring Stack Lab

A comprehensive, production-ready monitoring and alerting stack for learning, testing, and deploying observability solutions. This project demonstrates a complete Prometheus ecosystem with metrics collection, visualization, alert management, and multi-channel notifications.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Components](#components)
- [Configuration Details](#configuration-details)
- [Metrics & Alerting](#metrics--alerting)
- [Accessing Services](#accessing-services)
- [Customization Guide](#customization-guide)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Overview

This is a complete **observability stack** that monitors infrastructure and applications in real-time. It includes:

- **Prometheus** — Time-series database for collecting and storing metrics
- **Grafana** — Visualization platform for dashboards and analysis
- **Alertmanager** — Intelligent alert routing and deduplication with Slack integration
- **Multiple Exporters** — Collect metrics from various sources (system, application, endpoints)
- **Pre-configured Rules** — Alert conditions and metric recording rules
- **Docker Compose** — Single-command deployment

**Use cases:**
- Monitor system performance (CPU, memory, disk, network)
- Track application-specific metrics (requests, latency, temperature, errors)
- Perform endpoint health checks and uptime monitoring
- Route and manage alerts across teams via Slack
- Learn monitoring architecture and observability patterns

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Prometheus (9090)                      │
│                   Time-Series Database                      │
│         Collects, stores, and evaluates metrics             │
└────────────────────────┬────────────────────────────────────┘
         │                │                │
         ▼                ▼                ▼
    ┌─────────┐      ┌──────────┐    ┌──────────────┐
    │  Node   │      │ Python   │    │   Blackbox   │
    │Exporter │      │   App    │    │  Exporter    │
    │ (9100)  │      │ (8000)   │    │   (9115)     │
    └─────────┘      └──────────┘    └──────────────┘
    System metrics   Custom metrics   Endpoint checks
    CPU, memory,     Requests,        HTTP availability
    disk, network    temperature,
                     latency


    ┌──────────────────────┐         ┌──────────────────────┐
    │  Alertmanager (9093) │         │   Grafana (3000)     │
    │ Alert routing &      │────────►│ Visualization &      │
    │ deduplication        │         │ Dashboard            │
    └──────────┬───────────┘         └──────────────────────┘
               │
         Slack Channels
         • #critical  (severity: critical)
         • #warning   (severity: warning)
         • #alerts    (default)
```

---

## Project Structure

```
prometheus-grafana-lab-UTChairman/
│
├── docker-compose.yml              # Service orchestration (Prometheus, Grafana, exporters)
├── README.md                        # This file
│
├── prometheus/
│   ├── prometheus.yml              # Prometheus scrape configuration (jobs, targets)
│   ├── alert_rules.yml             # Alert conditions (CPU, temperature, endpoint health)
│   └── recording_rules.yml         # Precomputed metrics for efficiency
│
├── alertmanager/
│   ├── alertmanager.yml            # Alert routing rules and Slack receivers
│   └── templates/
│       └── slack.tmpl              # Slack message templates
│
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── datasource.yml      # Prometheus data source configuration
│   │   └── dashboards/
│   │       └── dashboards.yml      # Dashboard file provider
│   └── dashboards/
│       └── node_exporter_dashboard.json  # Example dashboard (system metrics)
│
├── app/
│   └── python-exporter/
│       ├── app.py                  # Python app exposing custom metrics
│       ├── Dockerfile              # Container image definition
│       └── requirements.txt        # Python dependencies
│
├── exporters/
│   └── blackbox_exporter/
│       └── blackbox.yml            # Blackbox HTTP probe configuration
│
└── k8s/                             # (Optional) Kubernetes manifests
└── scripts/                         # (Optional) Helper scripts
```

---

## Quick Start

### Prerequisites

- **Docker** (v20.0+)
- **Docker Compose** (v1.29+)

### 1. Clone & Setup

```bash
git clone https://github.com/UTChairman/prometheus-grafana-lab-UTChairman.git
cd prometheus-grafana-lab-UTChairman
```

### 2. Configure Slack Webhooks (Optional)

To enable Slack alerting, set environment variables:

```bash
export SLACK_WEBHOOK="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
```

Or create a `.env` file:

```
SLACK_WEBHOOK=https://hooks.slack.com/services/YOUR/WEBHOOK/URL
```

### 3. Start the Stack

```bash
docker-compose up -d
```

This command:
- Pulls official images for Prometheus, Grafana, and exporters
- Builds the Python exporter container
- Creates a shared Docker network (`monitor-net`)
- Starts all services

### 4. Verify Services

```bash
docker-compose ps
```

Expected output:
```
NAME              STATUS         PORTS
prometheus        Up             0.0.0.0:9090->9090/tcp
grafana           Up             0.0.0.0:3000->3000/tcp
alertmanager      Up             0.0.0.0:9093->9093/tcp
node-exporter     Up             0.0.0.0:9100->9100/tcp
python-app        Up             0.0.0.0:8000->8000/tcp
blackbox          Up             0.0.0.0:9115->9115/tcp
```

### 5. Access the Services

| Service | URL | Credentials |
|---------|-----|-------------|
| **Prometheus** | http://localhost:9090 | No auth |
| **Grafana** | http://localhost:3000 | admin / admin |
| **Alertmanager** | http://localhost:9093 | No auth |
| **Python App Metrics** | http://localhost:8000/metrics | No auth |
| **Node Exporter** | http://localhost:9100/metrics | No auth |
| **Blackbox Exporter** | http://localhost:9115/metrics | No auth |

---

## Components

### 1. **Prometheus** (Time-Series Database & Metrics Engine)

**Port:** 9090

**Purpose:** Collects, stores, and evaluates metrics from all exporters and evaluates alert rules.

**Key Features:**
- Scrapes metrics from configured targets every 15 seconds
- Stores metrics with 15-second resolution for up to 30 days (default)
- Evaluates alert rules every 15 seconds
- Provides a web UI for querying metrics using PromQL

**Configuration:** [prometheus/prometheus.yml](prometheus/prometheus.yml)

**Scrape Jobs:**
- `prometheus` — Self-monitoring
- `node` — System metrics from node-exporter
- `python-app` — Custom application metrics
- `datalake-stats` — External monitoring target (149.40.228.124:6500)
- `blackbox` — HTTP probe checks

### 2. **Grafana** (Visualization & Dashboarding)

**Port:** 3000

**Purpose:** Create and manage dashboards to visualize metrics over time.

**Key Features:**
- Pre-configured Prometheus data source (http://prometheus:9090)
- Auto-provisioned dashboards from JSON files
- Interactive visualizations (graphs, gauges, heatmaps)
- Alert management and notification integration
- Multi-user support and role-based access control

**Default Credentials:** admin / admin (changeable in docker-compose.yml)

**Provisioning:** Dashboards and datasources are automatically loaded from:
- Datasources: [grafana/provisioning/datasources/datasource.yml](grafana/provisioning/datasources/datasource.yml)
- Dashboards: [grafana/dashboards/](grafana/dashboards/)

### 3. **Alertmanager** (Alert Routing & Deduplication)

**Port:** 9093

**Purpose:** Routes alerts from Prometheus to appropriate receivers (Slack channels) based on severity and labels.

**Key Features:**
- Groups related alerts together
- Deduplicates repeated alerts
- Routes to appropriate Slack channels based on severity
- Customizable retry logic and repeat intervals
- Template-based alert messages

**Configuration:** [alertmanager/alertmanager.yml](alertmanager/alertmanager.yml)

**Alert Routes:**
- **Critical** → #critical (immediate, no wait)
- **Warning** → #warning (grouped, 30s delay)
- **Info** → #all-mlopsspring2025 (grouped)
- **Default** → #alerts (fallback)

### 4. **Node Exporter** (System Metrics)

**Port:** 9100

**Purpose:** Collects system-level metrics from the host machine.

**Metrics Collected:**
- CPU usage (user, system, idle, iowait)
- Memory usage (available, cached, buffers)
- Disk I/O and usage
- Network interface statistics
- System load average
- Process information

**Image:** `prom/node-exporter:latest`

### 5. **Python Application Exporter** (Custom Metrics)

**Port:** 8000

**Purpose:** Demonstrates how to instrument a custom application with Prometheus metrics.

**Source:** [app/python-exporter/app.py](app/python-exporter/app.py)

**Metrics Exposed:**
- `app_requests_total` (Counter) — Total requests since startup
- `app_temperature_celsius` (Gauge) — Simulated temperature (30–80°C)
- `app_latency_seconds` (Histogram) — Request latency with buckets [0.05s, 0.1s, 0.2s, 0.5s, 1s, 2s]

**How It Works:**
- Runs a background thread that increments requests, updates temperature, and measures latency
- Starts an HTTP server on port 8000 exposing `/metrics` endpoint
- Uses the `prometheus_client` Python library for instrumentation

### 6. **Blackbox Exporter** (Endpoint Health Checks)

**Port:** 9115

**Purpose:** Performs HTTP/TCP/DNS probes on targets to verify availability and collect probe-specific metrics.

**Configuration:** [exporters/blackbox_exporter/blackbox.yml](exporters/blackbox_exporter/blackbox.yml)

**Module: `http_2xx`**
- Tests HTTP endpoints for status codes 200 or 302
- Validates HTTP/1.1 and HTTP/2
- 5-second timeout

**Targets:**
- www.google.com (external endpoint)
- 172.20.160.21 (internal endpoint)

**Metrics:**
- `probe_success` — 1 if probe succeeded, 0 if failed
- `probe_http_status_code` — HTTP response code
- `probe_duration_seconds` — Time taken for probe

---

## Configuration Details

### Prometheus Configuration

**File:** [prometheus/prometheus.yml](prometheus/prometheus.yml)

```yaml
global:
  scrape_interval: 15s        # How often to scrape targets
  evaluation_interval: 15s    # How often to evaluate alert rules

rule_files:
  - "/etc/prometheus/alert_rules.yml"          # Alert definitions
  - "/etc/prometheus/recording_rules.yml"      # Precomputed metrics

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']       # Send alerts here

scrape_configs:
  # Each job defines metrics to collect and how to reach them
  - job_name: "node"
    static_configs:
      - targets: ["node-exporter:9100"]
  # ... more jobs
```

### Alert Rules

**File:** [prometheus/alert_rules.yml](prometheus/alert_rules.yml)

Three alert groups are defined:

#### 1. **HighCPUUsage** (Warning)
- **Condition:** CPU usage > 80% for 2+ minutes
- **Severity:** warning
- **Target:** Node exporter
- **Triggers when:** System CPU exceeds 80%

#### 2. **PythonAppHighTemp** (Critical)
- **Condition:** `app_temperature_celsius > 75` for 1+ minute
- **Severity:** critical
- **Target:** Python exporter
- **Triggers when:** Application temperature exceeds 75°C

#### 3. **EndpointDown** (Critical)
- **Condition:** `probe_success == 0` for 1+ minute
- **Severity:** critical
- **Target:** Blackbox exporter
- **Triggers when:** HTTP probes fail

### Recording Rules

**File:** [prometheus/recording_rules.yml](prometheus/recording_rules.yml)

- `job:node_cpu_seconds:rate1m` — Precomputed 1-minute CPU rate (improves query performance)

### Alertmanager Configuration

**File:** [alertmanager/alertmanager.yml](alertmanager/alertmanager.yml)

```yaml
route:
  receiver: 'default-slack'
  group_wait: 30s             # Wait 30s to group alerts
  group_interval: 5m          # Regroup every 5 minutes
  repeat_interval: 1h         # Resend every 1 hour

  routes:
    - match:
        severity: critical
      receiver: 'critical-slack'
    - match:
        severity: warning
      receiver: 'warning-slack'
    - match:
        severity: info
      receiver: 'info-slack'

receivers:
  - name: 'critical-slack'
    slack_configs:
      - api_url: "${SLACK_WEBHOOK}"
        channel: '#critical'
```

**Environment Variable:**
- `SLACK_WEBHOOK` — Set via `.env` or `export` command

### Grafana Provisioning

**Datasource:** [grafana/provisioning/datasources/datasource.yml](grafana/provisioning/datasources/datasource.yml)
- Automatically configures Prometheus as a data source at http://prometheus:9090

**Dashboard Provider:** [grafana/provisioning/dashboards/dashboards.yml](grafana/provisioning/dashboards/dashboards.yml)
- Watches [grafana/dashboards/](grafana/dashboards/) for JSON files
- Auto-imports and updates dashboards every 30 seconds

---

## Metrics & Alerting

### Key Metrics

| Metric | Source | Type | Description |
|--------|--------|------|-------------|
| `node_cpu_seconds_total` | Node Exporter | Counter | CPU time by mode (user, system, etc.) |
| `node_memory_MemAvailable_bytes` | Node Exporter | Gauge | Available memory in bytes |
| `node_disk_io_time_seconds_total` | Node Exporter | Counter | Time spent in disk I/O |
| `app_requests_total` | Python App | Counter | Total app requests |
| `app_temperature_celsius` | Python App | Gauge | Application temperature |
| `app_latency_seconds` | Python App | Histogram | Request latency distribution |
| `probe_success` | Blackbox | Gauge | Endpoint probe result (0/1) |
| `probe_http_status_code` | Blackbox | Gauge | HTTP status code of probe |

### PromQL Query Examples

Access Prometheus at http://localhost:9090 and try:

```promql
# CPU usage in percentage
100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage in MB
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / 1024 / 1024

# Application requests per second
rate(app_requests_total[1m])

# Request latency (95th percentile)
histogram_quantile(0.95, app_latency_seconds_bucket)

# Endpoint availability over 5 minutes
100 * avg_over_time(probe_success[5m])
```

### Alert Query Evaluation

Prometheus evaluates alert rules every 15 seconds:
1. Evaluates the PromQL expression
2. Compares result to threshold
3. If threshold exceeded and condition lasts `for` duration, alert fires
4. Alert is sent to Alertmanager
5. Alertmanager routes to appropriate Slack channel

---

## Accessing Services

### Prometheus

**URL:** http://localhost:9090

**What you can do:**
- Query metrics using PromQL
- View scrape targets and their status
- Check alert rule status
- View service configuration
- Search metric names and labels

**Key pages:**
- Targets: http://localhost:9090/targets
- Alerts: http://localhost:9090/alerts
- Graph: http://localhost:9090/graph

### Grafana

**URL:** http://localhost:3000

**Default Credentials:**
```
Username: admin
Password: admin
```

**What you can do:**
- Create and edit dashboards
- Set up alerts and notification channels
- Explore metrics with the query builder
- Manage user accounts and permissions
- Configure data sources

**Pre-configured:**
- Prometheus data source (ready to use)
- Example dashboards in the dashboards folder

### Alertmanager

**URL:** http://localhost:9093

**What you can do:**
- View active alerts and their status
- See grouping and alert history
- Manage alert silences
- View routing configuration

**Key pages:**
- Alerts: http://localhost:9093/#/alerts
- Status: http://localhost:9093/#/status

### Python App Metrics

**URL:** http://localhost:8000/metrics

**Raw Prometheus metrics output:**
```
# TYPE app_requests_total counter
app_requests_total 123.0

# TYPE app_temperature_celsius gauge
app_temperature_celsius 45.3

# TYPE app_latency_seconds histogram
app_latency_seconds_bucket{le="0.05"} 10
app_latency_seconds_bucket{le="0.1"} 45
app_latency_seconds_bucket{le="0.2"} 89
...
```

---

## Customization Guide

### Adding a New Scrape Target

Edit [prometheus/prometheus.yml](prometheus/prometheus.yml):

```yaml
scrape_configs:
  - job_name: "my-app"
    static_configs:
      - targets: ["my-app-host:8080"]
    scrape_interval: 10s                      # Override global interval
```

Restart Prometheus:
```bash
docker-compose restart prometheus
```

### Adding Custom Alerts

Edit [prometheus/alert_rules.yml](prometheus/alert_rules.yml):

```yaml
- alert: MyCustomAlert
  expr: some_metric > 100
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "My custom alert fired"
    description: "Details: {{ $value }}"
```

Reload alert rules (Prometheus reloads automatically on file change, or restart):
```bash
docker-compose restart prometheus
```

### Adding a Slack Receiver

Edit [alertmanager/alertmanager.yml](alertmanager/alertmanager.yml):

```yaml
receivers:
  - name: 'my-channel'
    slack_configs:
      - api_url: "${SLACK_WEBHOOK}"
        channel: '#my-slack-channel'
        title: 'Alert: {{ .CommonAnnotations.summary }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'

route:
  routes:
    - match:
        alertname: MyCustomAlert
      receiver: 'my-channel'
```

Restart Alertmanager:
```bash
docker-compose restart alertmanager
```

### Creating a Custom Dashboard

1. Open Grafana at http://localhost:3000
2. Click **+** → **Dashboard**
3. Click **Add Panel**
4. Select Prometheus as data source
5. Write PromQL query
6. Customize visualization (graph, gauge, table, etc.)
7. Save dashboard
8. Export JSON and save to [grafana/dashboards/](grafana/dashboards/)

### Instrumenting a Custom Application

Use the Python app as a template. Add the `prometheus_client` library:

```python
from prometheus_client import start_http_server, Counter, Gauge, Histogram
import time

# Define metrics
requests = Counter("my_app_requests_total", "Total requests")
processing_time = Histogram("my_app_processing_seconds", "Processing time")

# In your application
requests.inc()
with processing_time.time():
    # Your code here
    pass

# Start metrics server
if __name__ == '__main__':
    start_http_server(8080)
    # Your app logic
```

Then add to Prometheus scrape config:
```yaml
- job_name: "my-app"
  static_configs:
    - targets: ["my-app:8080"]
```

---

## Troubleshooting

### Services not starting

**Check logs:**
```bash
docker-compose logs [service-name]
```

**Common issues:**
- Port conflicts: Change ports in docker-compose.yml
- Insufficient disk space: Clean up docker: `docker system prune`
- File permissions: Ensure config files are readable

### Prometheus showing "DOWN" targets

**Check:**
1. Target service is running: `docker-compose ps`
2. Target is on the same Docker network: Verify service in docker-compose.yml has `networks: [monitor-net]`
3. Hostname is correct in prometheus.yml (should match container name)
4. Port is correct and service is listening

**Example:** For `node-exporter:9100`, ensure:
- Service `node-exporter` exists in docker-compose.yml
- It listens on port 9100
- It's connected to `monitor-net`

### Alerts not firing

**Check:**
1. Prometheus is scraping targets (visit http://localhost:9090/targets)
2. Alert rule syntax is valid (check Prometheus logs)
3. PromQL expression returns a value > 0
4. `for` duration has elapsed without resolution

**Debug:** In Prometheus at http://localhost:9090/alerts, check:
- Alert rule is listed and active
- Evaluation result shows the metric value

### Slack notifications not received

**Check:**
1. `SLACK_WEBHOOK` environment variable is set and valid
2. Alert rule is firing (check Alertmanager http://localhost:9093)
3. Slack channel exists and bot has permission to post
4. Alertmanager logs for errors: `docker-compose logs alertmanager`

**Verify webhook:**
```bash
curl -X POST "$SLACK_WEBHOOK" \
  -H 'Content-Type: application/json' \
  -d '{"text":"Test message"}'
```

### Metrics not appearing in Grafana

**Check:**
1. Prometheus has metrics (query in http://localhost:9090)
2. Grafana datasource is configured (Settings → Data Sources)
3. Dashboard panel query is correct
4. Time range is set correctly (top-right of dashboard)

**Test query:**
1. Go to http://localhost:3000/explore
2. Select Prometheus as data source
3. Type a metric name or PromQL query
4. Click "Run query"

### Docker container issues

**Restart everything:**
```bash
docker-compose down
docker-compose up -d
```

**View container logs:**
```bash
docker-compose logs -f [service-name]
```

**Remove persistent data (caution: deletes metrics):**
```bash
docker-compose down -v
```

---

## Docker Compose Services Reference

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| **prometheus** | prom/prometheus:latest | 9090 | Metrics DB & alerting engine |
| **grafana** | grafana/grafana:latest | 3000 | Visualization platform |
| **alertmanager** | prom/alertmanager:latest | 9093 | Alert routing |
| **node-exporter** | prom/node-exporter:latest | 9100 | System metrics |
| **python-app** | ./app/python-exporter | 8000 | Custom app metrics |
| **blackbox** | prom/blackbox-exporter:latest | 9115 | Endpoint health checks |

---

## Security Considerations

- **Default Grafana Credentials:** Change the admin password immediately in production!
  ```bash
  # In docker-compose.yml, or via Grafana UI after login
  GF_SECURITY_ADMIN_PASSWORD: your-secure-password
  ```

- **Prometheus UI:** Expose only within a firewall or VPN in production
- **Slack Webhooks:** Keep webhook URLs secret; use environment variables
- **Data Persistence:** Prometheus data is stored in containers by default; use Docker volumes for persistence
- **Network Isolation:** Services communicate over `monitor-net` bridge network

---

## Performance Tuning

- **Scrape Interval:** Decrease for more frequent updates, increase to reduce load
- **Retention:** Modify Prometheus retention: add `--storage.tsdb.retention.time=30d` to command
- **Recording Rules:** Pre-compute frequently queried metrics
- **Query Optimization:** Use PromQL aggregation instead of fetching raw metrics

---

## Learning Resources

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [Alertmanager Documentation](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [PromQL Query Language](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Exporter Best Practices](https://prometheus.io/docs/instrumenting/writing_exporters/)

---

## License

MIT
