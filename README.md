# tumbleweed-caddy-monitoring

> Caddy web server monitoring for openSUSE Tumbleweed

Loki log pipeline and Grafana dashboard for Caddy web server.

---

## What is monitored

| Signal | Source | Tool |
|---|---|---|
| Access logs (method, status, path, duration) | Caddy structured JSON logs | Loki / Alloy |
| Error logs | Caddy structured JSON logs | Loki / Alloy |
| Prometheus metrics (if Caddy admin enabled) | Caddy metrics endpoint | Prometheus |

---

## Contents

```
tumbleweed-caddy-monitoring/
├── alloy/
│   └── pipelines.alloy          # Alloy pipeline for Caddy logs
├── grafana/
│   └── caddy-full-v1.json       # Grafana dashboard export
├── prometheus/
│   └── caddy-targets.yml        # Prometheus scrape target (optional)
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── MAINTAINERS
├── README.md
├── RELEASE
├── SECURITY.md
└── SUPPORT.md
```

---

## Requirements

- openSUSE Tumbleweed
- Caddy (`zypper in caddy`)
- Grafana Alloy v1.12+
- Loki, Grafana

## License

GNU General Public License v3.0 — see [LICENSE](./LICENSE)
