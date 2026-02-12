# Immich Cloud Services

Automatisiertes Deployment von [Immich](https://immich.app/) auf einem hochverfügbaren K3s-Cluster in OpenStack mit GitOps-Ansatz.

## Überblick

Dieses Projekt stellt eine vollständige Infrastructure-as-Code (IaC) Lösung bereit, um Immich auf einem Kubernetes-Cluster zu betreiben. Die Infrastruktur wird mit Terraform provisioniert und die Anwendungen werden mit ArgoCD verwaltet.

## Komponenten

- **terraform/** - Infrastructure-as-Code für K3s-Cluster auf OpenStack
- **apps/** - Kubernetes-Manifeste für Immich und zugehörige Services (ArgoCD-verwaltet)
- **im-deploy/** - CLI-Tool (Rust) zur Vereinfachung des Deployments
- **im-deploy.sh** - Wrapper-Script zum Bauen und Ausführen des CLI-Tools

## Schnellstart

1. Terraform-Variablen anpassen:
   ```bash
   cd terraform
   cp terraform.tfvars.example terraform.tfvars
   # terraform.tfvars bearbeiten
   ```

2. Infrastruktur mit dem Rust TUI Tool deployen:
   ```bash
    ./im-deploy.sh
   ```

3. ~10 Minuten warten, bis das Cluster vollständig aufgesetzt ist und ArgoCD synchronisiert ist.

## Voraussetzungen

- Terraform/OpenTofu
- OpenStack-Zugangsdaten
- SSH-Schlüsselpaar
- (Optional) Rust für das im-deploy CLI-Tool

## Architektur

- **K3s** als leichtgewichtige Kubernetes-Distribution
- **ArgoCD** für GitOps-basiertes Deployment
- **Longhorn** für persistenten Storage
- **Tailscale** für sicheren Zugriff auf Cluster-Services
- **Cloudflare Tunnel** als Ingress-Lösung für externe Zugriffe
- **Monitoring**: Grafana, Prometheus, Alertmanager, Loki, Promtail
- **Valkey** (Redis-Fork) für Caching
- **PostgreSQL** (CNPG Operator) für Immich-Datenbank
- **Immich** als Hauptanwendung
