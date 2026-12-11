# Grafana

Grafana is provisioned with a Prometheus datasource and a starter dashboard for this project.

## Run

From `Docker-Compose/`:

```bash
docker compose up --build -d
```

Open Grafana: http://localhost:3001

- Username: `admin`
- Password: `admin`

## Provisioning

- Datasource: `grafana/provisioning/datasources/datasource.yml`
- Dashboard provider: `grafana/provisioning/dashboards/dashboards.yml`
- Dashboard JSON: `grafana/dashboards/distributed-sum-overview.json`

The "Distributed Sum Overview" dashboard shows:

- Current running total (Service-B)
- HTTP request rates (Service-A / Service-B)
- gRPC request rate (Service-A)
- Outbox claimed/published/failed activity (Service-A)
- Kafka consume/add activity (Service-B)