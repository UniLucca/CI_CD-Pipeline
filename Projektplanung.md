# Projektplanung
### Person A: Application und Container  (API, Tests, Dockerfile, Testfälle die schiefgehen würden, CodeTesting, APITesting, Unittest, EndToEndTest, Lint):
  * End-To-End Tests einrichten
  * Lint zum Codingstandard einhalten
  * Unittests
  * Einfache CRUD Applikation
### Person B: CI/CD-Pipeline (CI/CD-Pipeline & Registry (GitHub Actions/GitLab CI)):
  * Einrichtung der Pipeline
  * Einrichtung in Github Actions
  * Von Git push bis Deployment 
  * Versioncontrol
  * Testumgebung
  * Auto deployment
### Person C: Kubernetes-Deployment, Sicherheit & Rollback 
  * Rollenverteilung (Admin, Entwickler)
  * Rollback
   
### Schnittstellen:  
* Dockerfile & Tests (A zu B)
* ImageName und Tag (B zu C)
* ServiceAccount und Kubeconfig (C zu B)

### Tools:
* GitHub Actions
* GitHub (Jeder committet auf seinen eigenen Branch)
* Kubernetes
* SSH Keys
### Dokumentation:
* In .md Dateien wie Readme etc. 
