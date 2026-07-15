# K-01: Container-Orchestrierung – Warum Kubernetes?

## NovaTech-Szenario
NovaTechs IoT-Plattform läuft als Docker-Compose-Stack auf einem einzelnen Server. Bei der Hannover Messe melden 12 Messestand-Kunden gleichzeitig Sensordaten – der API-Server ist überlastet, das Dashboard zeigt nur Ladebalken. Docker Compose kann nicht automatisch skalieren, nicht selbst heilen und keine Zero-Downtime-Updates durchführen.

## Lernziele
- Die Grenzen von Docker Compose für Produktionsumgebungen erkennen
- Container-Orchestrierung als Konzept erklären
- Die Kubernetes-Architektur (Control Plane, Worker Nodes) verstehen
- Kubernetes im Ökosystem der Orchestrierungstools einordnen

## Voraussetzungen

- GitHub-Konto
- Zugriff auf GitHub Codespaces
- Grundlegende Kenntnisse im Umgang mit dem Terminal

Docker, kubectl, minikube und Helm werden automatisch
in der Cloud-Entwicklungsumgebung bereitgestellt.
Eine lokale Installation ist nicht notwendig.

### Entwicklungsumgebung starten

1. Öffne das Repository auf GitHub
2. Klicke auf **Code** → **Codespaces** → **Create codespace on main**
3. Die Entwicklungsumgebung wird automatisch vorbereitet. Der erste Start und das Einrichten des Kubernetes-Clusters können einige Minuten dauern.


## Aufgaben

### Aufgabe 1: Docker Compose Grenzen erleben
Starte das NovaTech Docker-Compose-Setup aus `aufgaben/docker-compose.yml` und simuliere die Messe-Situation. Dokumentiere die Probleme.

### Aufgabe 2: Architektur-Vergleich
Fülle die Vergleichstabelle in `aufgaben/architektur_vergleich.md` aus: Docker Compose vs. Kubernetes.

### Aufgabe 3: Kubernetes-Komponenten zuordnen
Ordne in `aufgaben/komponenten_zuordnung.md` die Kubernetes-Komponenten den NovaTech-Anforderungen zu.

### Aufgabe 4: Migrationsbewertung
Erstelle eine Entscheidungsvorlage für Lisa (CTO): Warum sollte NovaTech auf Kubernetes migrieren?

## Lösung
Musterlösungen im Ordner `loesung/`.
