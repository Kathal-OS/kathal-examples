# Kathal-OS Examples

Ready-to-deploy examples and templates for Kathal-OS.

## 📁 Structure

```
examples/
├── quick-start/
│   ├── docker-compose.yml          # Minimal setup
│   └── README.md
├── production/
│   ├── docker-compose.yml          # Production-ready
│   ├── .env.example                # Environment template
│   ├── nginx/
│   │   └── nginx.conf              # Reverse proxy config
│   └── README.md
├── monitoring/
│   ├── docker-compose.yml          # Prometheus + Grafana
│   ├── prometheus/
│   │   └── prometheus.yml
│   ├── grafana/
│   │   ├── dashboards/
│   │   └── datasources/
│   └── README.md
├── databases/
│   ├── postgresql/
│   │   ├── docker-compose.yml
│   │   └── init.sql
│   ├── mysql/
│   │   ├── docker-compose.yml
│   │   └── init.sql
│   ├── mongodb/
│   │   └── docker-compose.yml
│   ├── redis/
│   │   └── docker-compose.yml
│   └── multi-db/
│       └── docker-compose.yml      # All databases
├── web-apps/
│   ├── wordpress/
│   │   ├── docker-compose.yml
│   │   └── .env.example
│   ├── ghost/
│   │   ├── docker-compose.yml
│   │   └── .env.example
│   ├── nextcloud/
│   │   ├── docker-compose.yml
│   │   └── .env.example
│   ├── gitea/
│   │   └── docker-compose.yml
│   └── portainer/
│       └── docker-compose.yml
├── reverse-proxy/
│   ├── caddy/
│   │   ├── Caddyfile
│   │   └── docker-compose.yml
│   ├── nginx/
│   │   ├── nginx.conf
│   │   └── docker-compose.yml
│   └── traefik/
│       ├── traefik.yml
│       └── docker-compose.yml
├── kathal-templates/
│   ├── service-templates/          # For Kathal UI
│   │   ├── postgresql.yaml
│   │   ├── mysql.yaml
│   │   ├── mongodb.yaml
│   │   ├── redis.yaml
│   │   ├── nginx.yaml
│   │   ├── wordpress.yaml
│   │   ├── ghost.yaml
│   │   ├── nextcloud.yaml
│   │   └── gitea.yaml
│   └── compose-templates/          # For Compose UI
│       ├── web-stack.yaml
│       ├── monitoring-stack.yaml
│       ├── database-stack.yaml
│       └── cms-stack.yaml
├── kubernetes/
│   ├── base/
│   │   ├── namespace.yaml
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── ingress.yaml
│   ├── overlays/
│   │   ├── dev/
│   │   ├── staging/
│   │   └── prod/
│   └── kustomization.yaml
└── scripts/
    ├── deploy.sh
    ├── backup.sh
    ├── restore.sh
    └── migrate.sh
```

## 🚀 Quick Start

### Minimal Setup
```bash
cd examples/quick-start
docker compose up -d
# Open http://localhost:8080
```

### Production Setup
```bash
cd examples/production
cp .env.example .env
# Edit .env with your values
docker compose up -d
```

## 🎯 Use Cases

| Example | Use Case |
|---------|----------|
| `quick-start` | Local development, testing |
| `production` | Production deployment with SSL |
| `monitoring` | Full observability stack |
| `databases/*` | Database deployments |
| `web-apps/*` | Popular self-hosted apps |
| `reverse-proxy/*` | TLS termination, routing |
| `kathal-templates/*` | Import into Kathal UI |
| `kubernetes/*` | K8s deployments |

## 📦 Kathal-OS Integration

### Import Service Templates
1. Open Kathal Dashboard → Templates
2. Click "Import Template"
3. Select YAML from `kathal-templates/service-templates/`

### Import Compose Templates
1. Open Kathal Dashboard → Compose
2. Click "Import Template"
3. Select YAML from `kathal-templates/compose-templates/`

## 📋 Requirements

- Docker 24+
- Docker Compose 2+
- Kathal-OS 0.1.0+ (for template imports)

## 🔗 Links

- [Main Repository](https://github.com/Kathal-OS/kathal)
- [Documentation](https://github.com/Kathal-OS/kathal-docs)
- [CI/CD Workflows](https://github.com/Kathal-OS/kathal-ci)
- [Plugins](https://github.com/Kathal-OS/kathal-plugins)