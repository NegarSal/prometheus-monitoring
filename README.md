# Prometheus & Grafana Monitoring

A monitoring project built with Prometheus, Node Exporter, and Grafana to collect, visualize, and monitor Linux system metrics.

## Technologies

- Docker
- Docker Compose
- Prometheus
- Node Exporter
- Grafana
- PromQL

## Architecture

- **Prometheus:** Collects and stores metrics as time series data.
- **Node Exporter:** Exposes Linux system metrics, including CPU, memory, filesystem, and network statistics.
- **Grafana:** Visualizes metrics collected by Prometheus through dashboards and provides alerting capabilities.

Prometheus scrapes metrics from Node Exporter every 15 seconds.

## Project Structure

```text
prometheus-monitoring/
├── docker-compose.yml
├── .gitignore
├── README.md
└── prometheus/
    ├── prometheus.yml
    └── rules/
        └── alert-rules.yml
```

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd prometheus-monitoring
```

### 2. Start the services

```bash
docker compose up -d
```

### 3. Check running containers

```bash
docker compose ps
```

## Access Services

- **Prometheus:** http://localhost:9090
- **Node Exporter Metrics:** http://localhost:9100/metrics
- **Grafana:** http://localhost:3000

## Monitoring Dashboard

Created a Grafana dashboard named `Linux System Monitoring` with the following panels:

- CPU Usage (%)
- Memory Usage (%)
- Disk Usage (%)

Grafana uses Prometheus as its data source to visualize Linux system metrics.

## Alerting

### Prometheus Alerting

Configured a Prometheus alert rule to detect high memory usage.

- **Alert name:** `HighMemoryUsage`
- **Condition:** Memory usage above 90%
- **Duration:** 2 minutes
- **Severity:** Warning

### Grafana Alerting

Created a Grafana alert rule to monitor high CPU usage.

- **Alert name:** `HighCPUUsage`
- **Condition:** CPU usage above 80%
- **Pending period:** 2 minutes
- **Evaluation interval:** 1 minute

## Project Status

- [x] Run Prometheus with Docker Compose
- [x] Run Node Exporter
- [x] Configure Prometheus scrape targets
- [x] Query Linux system metrics using PromQL
- [x] Configure Prometheus alerting rules
- [x] Integrate Grafana with Prometheus
- [x] Create a Linux system monitoring dashboard
- [x] Configure Grafana alert rules
