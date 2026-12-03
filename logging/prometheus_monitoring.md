# Prometheus Monitoring

## What is Prometheus?

Prometheus is an open-source monitoring and alerting toolkit used to collect and analyze metrics from applications and infrastructure.

It is widely used in cloud-native and Kubernetes environments.

## Main Features

- Time-series database.
- Metric collection.
- Powerful query language.
- Alerting support.
- Service discovery.
- Integration with Grafana.

## How Prometheus Works

1. Applications expose metrics through HTTP endpoints.
2. Prometheus periodically scrapes these endpoints.
3. Metrics are stored in its time-series database.
4. Users query metrics using PromQL.
5. Alertmanager handles configured alerts.

## Important Components

| Component | Purpose |
|---|---|
| Prometheus Server | Collects and stores metrics |
| Exporters | Expose metrics |
| PromQL | Query language |
| Alertmanager | Manages alerts |
| Grafana | Visualizes metrics |

## Example Metrics

- CPU usage
- Memory consumption
- HTTP request count
- Network traffic
- Application response time

## Example PromQL Query

```promql
up
