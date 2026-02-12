# Kubernetes Applications

Kubernetes-Manifeste für Immich und zugehörige Services. Diese Anwendungen werden von **ArgoCD** überwacht und automatisch synchronisiert.

## Struktur

### root/
ArgoCD Application-Definitionen (Meta-Layer):
- **immich-application.yaml** - ArgoCD App für Immich-Deployment
- **cnpg-application.yaml** - ArgoCD App für CloudNativePG Operator
- **prometheus-application.yaml** - ArgoCD App für Monitoring
- **loki-application.yaml** - ArgoCD App für Loki Logging
- **promtail-application.yaml** - ArgoCD App für Promtail Log Collector
- **cloudflare-tunnel-application.yaml** - ArgoCD App für Cloudflare Tunnel
- **tailscale-helm-application.yaml** - ArgoCD App für Tailscale Helm Chart

Diese Dateien definieren, welche Git-Repositories ArgoCD überwachen soll.

### immich/
Kubernetes-Manifeste für die Immich-Anwendung:

- **namespace.yaml** - Namespace-Definition
- **database-cluster.yaml** - PostgreSQL-Cluster (CNPG)
- **proxygroup.yaml** - Tailscale ProxyGroup für Service-Zugriff

#### immich/server/
Immich Backend-Server:
- **deployment.yaml** - Haupt-Deployment
- **service.yaml** - Kubernetes Service
- **pvc.yaml** - Persistent Volume Claim für Uploads
- **config.yaml** - ConfigMap für Server-Konfiguration
- **hpa.yaml** - Horizontal Pod Autoscaler
- **monitor.yaml** - ServiceMonitor für Prometheus

#### immich/machine-learning/
Immich ML-Service für Gesichtserkennung und Objekterkennung:
- **deployment.yaml** - ML-Deployment
- **service.yaml** - Kubernetes Service
- **pvc.yaml** - Model-Cache Storage

#### immich/valkey/
Valkey (Redis-Fork) für Caching:
- **deployment.yaml** - Valkey-Deployment
- **service.yaml** - Kubernetes Service
- **pvc.yaml** - Persistent Storage
- **monitor.yaml** - ServiceMonitor für Prometheus

#### immich/grafana/
Grafana-Dashboards für Monitoring:
- **configmap.yaml** - ConfigMap für Dashboard-Konfiguration
- **dashboard-immich.yaml** - Immich-Monitoring Dashboard
- **dashboard-valkey.yaml** - Valkey-Monitoring Dashboard

#### immich/tailscale/
Tailscale-Ingress-Konfigurationen:
- **immich.yaml** - Tailscale Ingress für Immich-Frontend
- **prometheus.yaml** - Tailscale Ingress für Prometheus
- **grafana.yaml** - Tailscale Ingress für Grafana
- **alertmanager.yaml** - Tailscale Ingress für Alertmanager

## GitOps-Workflow

Alle Änderungen an den Manifesten in diesem Ordner werden automatisch von ArgoCD erkannt und auf den Cluster angewendet:

1. Manifeste im Git-Repository ändern
2. Änderungen committen und pushen
3. ArgoCD synchronisiert automatisch (oder manuell triggern)
4. Änderungen werden auf den Cluster deployed

## Sync-Einstellungen

- **Auto-Prune**: Aktiviert - Ressourcen werden gelöscht, wenn sie aus Git entfernt werden
- **Self-Heal**: Aktiviert - Manuelle Änderungen am Cluster werden automatisch zurückgesetzt
- **Server-Side Apply**: Aktiviert - Reduziert Konflikte bei gleichzeitigen Änderungen
