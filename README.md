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
    └── prometheus.yml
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

## Example PromQL Queries

Check target availability:

```promql
up
```

Check total system memory:

```promql
node_memory_MemTotal_bytes
```

Check CPU idle time:

```promql
node_cpu_seconds_total{mode="idle"}
```

Calculate memory usage percentage:

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

## Project Status

- [x] Run Prometheus with Docker Compose
- [x] Run Node Exporter
- [x] Configure Prometheus scrape targets
- [x] Query Linux system metrics using PromQL
- [ ] Configure Prometheus alerting rules
- [ ] Integrate Grafana dashboards
