# Kubernetes-Komponenten – Musterlösung

## Control Plane
| Komponente         | Funktion                                          | NovaTech-Relevanz                                    |
|--------------------|---------------------------------------------------|------------------------------------------------------|
| API Server         | Zentrales Gateway, alle Kommunikation läuft hierüber | Tom steuert über kubectl, CI/CD sendet Deployments  |
| etcd               | Key-Value-Store, speichert Cluster-Zustand        | "3 API-Pods sollen laufen" wird hier gespeichert     |
| Scheduler          | Entscheidet, auf welchem Node ein Pod läuft       | Verteilt API-Pods gleichmäßig auf Nodes              |
| Controller Manager | Reconciliation-Loop: Soll vs. Ist angleichen      | Self-Healing: Pod stirbt → neuer wird erstellt       |

## Worker Nodes
| Komponente         | Funktion                                          | NovaTech-Relevanz                                    |
|--------------------|---------------------------------------------------|------------------------------------------------------|
| kubelet            | Agent auf jedem Node, startet/überwacht Pods      | Startet die API-Container, meldet Health-Status      |
| kube-proxy         | Netzwerkregeln, Service-Implementierung           | Verteilt Traffic auf die 3 API-Pods                  |
| Container Runtime  | Startet Container (containerd)                    | Führt die Docker-Images aus (OCI-kompatibel)         |
