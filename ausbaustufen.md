# Ausbaustufen

## Stufe 1 - Technisches Setup

TowerB wird aus technischer Sicht zuersteinmal als Git-Projekt entwickelt. In der ersten Ausbaustufe soll eine lokale Infrastruktur aufgesetzt werden, in der:

1. Ein GIT-Commit eine Jenkins Pipeline triggert die das Projekt lokal baut
2. Auf Basis einer im Projekt vorhandenen Vorlage ein Docker Image baut und in einem lokalen Verzeichnis ablegt
3. Dieses Image aus dem lokalen Verzeichnis nimmt und mit Hilfe eines Helm-Charts (dass auch im Projekt vorhanden ist)
auf einem lokalen Kubernetes Cluster so deployt, dass auf die Anwendung lokal zugegriffen werden kann

Als Technologie für das Projekt wird benutzt:

1. Spring Boot 4 und Spring Framework 7 als Backend Technologie
2. Angular in der neuesten Version als Frontend Technologie
3. Docker fürs bauen des Docker-File
4. Helm für das deklarative Steuern des Kubernetes Deployments
5. Jenkins zur Realisierung der CI/CD Pipeline
6. Minikube zur Realisierung eines lokalen Kubernetes Clusters

Abgrenzung zu späteren Ausbaustufen:

1. Noch keine Checks wie Sonar in der CI/CD Pipeline
2. Noch keine Persistenz in einer Datenbank