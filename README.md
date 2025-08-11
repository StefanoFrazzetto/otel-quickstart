OTel Quickstart
====

Setup
---
```bash
git clone http://github.com/StefanoFrazzetto/otel-quickstart.git
cd otel-quickstart/backend && npm install
cd .. && docker compose up -d
```

Backend
---
URL: http://localhost:8080/
Source: https://opentelemetry.io/docs/languages/js/getting-started/nodejs/

Prometheus
---
URL: http://localhost:9090/
Targets: http://localhost:9090/targets

Grafana
---
URL: http://localhost:3000/
