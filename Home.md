90-Days-Observability-Mastery/
│
├── README.md
├── docs/
│   ├── Day-01-Monitoring-vs-Observability.md
│   ├── Day-02-Logs-Metrics-Traces.md
│   ├── Day-03-Golden-Signals.md
│   ├── Day-04-SLI-SLO-SLA.md
│   ├── Day-05-Telemetry-Pipeline.md
│   ├── ...
│   ├── ...
│   ├── Day-90-Capstone-Observability-Platform.md
│
├── diagrams/
│   ├── telemetry-pipeline.drawio
│   ├── apm-architecture.png
│   ├── distributed-tracing.png
│   ├── dashboard-design.png
│   ├── observability-platform-architecture.png
│
├── scripts/
│   ├── prometheus/
│   │   ├── prometheus.yml
│   │   ├── alert-rules.yml
│   │   ├── node-exporter.service
│   │
│   ├── grafana/
│   │   ├── dashboard-json/
│   │   ├── provisioning/
│   │
│   ├── app-insights/
│   │   ├── sample-kql-queries.kql
│   │   ├── synthetic-monitoring-scripts.kql
│   │
│   ├── loki/
│       ├── loki-config.yaml
│       ├── promtail-config.yaml
│
├── examples/
│   ├── kql/
│   │   ├── cpu-metrics.kql
│   │   ├── apim-errors.kql
│   │   ├── sql-deadlocks.kql
│   │   ├── synthetic-http-test.kql
│   │
│   ├── promql/
│   │   ├── node-cpu.promql
│   │   ├── pod-restarts.promql
│   │   ├── request-latency.promql
│   │
│   ├── dashboards/
│       ├── vm-health.json
│       ├── api-health.json
│       ├── kubernetes-overview.json
│       ├── business-kpi.json
│
└── capstone/
    ├── architecture/
    │   ├── final-observability-platform.drawio
    │
    ├── terraform/
    │   ├── main.tf
    │   ├── grafana-provision.tf
    │   ├── prometheus.tf
    │
    ├── kubernetes/
    │   ├── thanos/
    │   ├── tempo/
    │   ├── loki/
    │
    ├── README.md
