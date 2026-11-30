# Prometheus Monitoring

A monitoring project using Prometheus and Node Exporter to collect and monitor Linux system metrics.

## Technologies

- Docker
- Docker Compose
- Prometheus
- Node Exporter
- PromQL

## Architecture

- **Prometheus:** Collects and stores metrics as time series data.
- **Node Exporter:** Exposes Linux system metrics such as CPU, memory, filesystem, and network statistics.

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

- Prometheus: http://localhost:9090
- Node Exporter Metrics: http://localhost:9100/metrics

## Alerting

Configured a Prometheus alert rule to detect high memory usage.

- **Alert name:** `HighMemoryUsage`
- **Condition:** Memory usage above 90%
- **Duration:** 2 minutes
- **Severity:** Warning

The alert transitions through Inactive, Pending, and Firing states based on the configured condition.

## Project Status

- [x] Run Prometheus with Docker Compose
- [x] Run Node Exporter
- [x] Configure Prometheus scrape targets
- [x] Query Linux system metrics using PromQL
- [x] Configure Prometheus alerting rules
- [ ] Integrate Grafana dashboards
