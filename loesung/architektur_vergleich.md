# Architektur-Vergleich – Musterlösung

| Anforderung              | Docker Compose                               | Kubernetes                                    |
|--------------------------|----------------------------------------------|-----------------------------------------------|
| Horizontale Skalierung   | `--scale api=3` (kein LB, kein Auto-Scaling) | Deployment replicas + HPA (lastbasiert)       |
| Self-Healing             | `restart: always` (nur Neustart)             | Liveness/Readiness Probes, automatischer Ersatz|
| Zero-Downtime-Updates    | `docker compose up -d` (kurze Downtime)      | Rolling Updates mit maxSurge/maxUnavailable   |
| Multi-Host / Cluster     | Nur ein einzelner Server                     | Cluster mit beliebig vielen Nodes             |
| Service Discovery        | DNS im Compose-Netzwerk                      | CoreDNS + Services (ClusterIP, Headless)      |
| Auto-Scaling             | Nicht möglich                                | HPA + Cluster Autoscaler                      |
| Load Balancing           | Kein intelligentes LB                        | Service (ClusterIP), Ingress Controller       |
| Rollback bei Fehlern     | Manuell                                      | `kubectl rollout undo` (automatisch möglich)  |

## Reflexion
Docker Compose reicht für: kleine Teams (<5 Entwickler), geringe Last (<100 concurrent users), Entwicklung/Testing, einzelne Server. Kubernetes lohnt sich bei: Hochverfügbarkeitsanforderungen, variabler Last, Multi-Service-Architekturen, mehreren Umgebungen (Dev/Staging/Prod), Compliance-Anforderungen (Audit, RBAC).
