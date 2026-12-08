# Loki Logs and Prometheus Metrics

Loki for logs and Prometheus/Grafana for metrics on Kubernetes. Loki collects logs, Prometheus scrapes metrics, and Grafana visualizes both — with Loki wired in as a Grafana data source. This repo contains all the code needed to follow along with the [YouTube Tutorial](https://youtu.be/0POI5E7Uzjo) or [Written Article](https://rslim087a.github.io/rayanslim/lesson.html?course=loki-prometheus-grafana-course&lesson=introduction).

## What's in this repo

| Path | Contents |
| --- | --- |
| `loki/loki-values.yaml` | Custom values for the Loki chart: SingleBinary mode, 1 replica, auth disabled, filesystem storage, replication factor 1 |
| `prometheus/prometheus-values.yaml` | Custom values for kube-prometheus-stack: adds Loki as a Grafana data source (with the `X-Scope-OrgID: fake` header Loki expects), plus commented-out production options |
| `grafana/grafana-dashboard.json` | Grafana dashboard (Prometheus data source), including a "Request Rate by Method" panel |
| `test/fake-metrics-logs.yaml` | Test rig: a fake log generator (flog, 10 JSON lines/sec), Promtail shipping the logs to Loki with JSON parsing, and a metrics exporter with a ServiceMonitor for Prometheus to scrape |

## Prerequisites

To follow along with this tutorial, you'll need:

- kubectl installed and configured
- Helm installed

## Handy URLs

- Loki Helm Repository: https://grafana.github.io/helm-charts/
- Loki values.yaml: https://github.com/grafana/loki/blob/main/production/helm/loki/values.yaml
- Prometheus Helm Repository: https://prometheus-community.github.io/helm-charts
- Prometheus values.yaml: https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/values.yaml

## Installing Loki

```bash
helm install loki grafana/loki --version 6.29.0 --namespace monitoring \
  -f loki/loki-values.yaml
```

### Testing Loki

port-forward

```bash
kubectl port-forward --namespace monitoring svc/loki-gateway 3100:80
```

send test logs

```bash
curl -H "Content-Type: application/json" -H "X-Scope-OrgID: fake" -XPOST -s "http://localhost:3100/loki/api/v1/push" \
  --data-raw '{"streams": [{"stream": {"job": "test"}, "values": [["'$(date +%s)'000000000", "test log entry"]]}]}'
```

query for the same logs

```bash
curl -H "X-Scope-OrgID: fake" "http://localhost:3100/loki/api/v1/query_range" --data-urlencode 'query={job="test"}'
```

## Installing kube-prometheus-stack

This adds Loki as an additional data source in Grafana.

```bash
helm install prometheus prometheus-community/kube-prometheus-stack --version 45.7.1 \
  --namespace monitoring \
  -f prometheus/prometheus-values.yaml
```

### Testing Prometheus

port-forward

```bash
kubectl port-forward -n monitoring svc/prometheus-operated 9090:9090
```

### Testing Grafana

Access grafana password

```bash
kubectl get secret -n monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 --decode
```

port-forward

```bash
kubectl port-forward -n monitoring svc/grafana 3000:80
```

## Generating test data

Deploy the test rig to produce logs and metrics to look at:

```bash
kubectl apply -f test/fake-metrics-logs.yaml
```

It creates a log generator writing JSON logs to a shared volume, Promtail shipping those logs to Loki (parsing `http_method` and `http_status` into labels), and a metrics exporter scraped by Prometheus every 15s. Then import `grafana/grafana-dashboard.json` into Grafana to see the request rate by method.
