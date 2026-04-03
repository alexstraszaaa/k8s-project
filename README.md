# Kubernetes Voting App with Monitoring & GitOps

## Overview
This project deploys a voting application on Kubernetes with:

- MetalLB for LoadBalancer support
- NGINX Ingress Controller for routing
- ArgoCD for GitOps-based deployment
- GitLab CI pipeline
- Monitoring stack (Prometheus, Grafana, Loki, Alertmanager)

---
## To Run

kubectl apply -f k8s-specifications/ (Starts the app)

kubectl apply -f monitoring/ (Starts the monitoring)

---
## Architecture

User → MetalLB → NGINX Ingress → Services → Pods

---

## Components

### MetalLB
- Installed via manifest in `k8s-specification/`
- Namespace: `metallb-system`
- Components:
    - 1 controller pod
    - 2 speaker pods
- Provides external IP addresses for LoadBalancer services
- Uses:
    - IPAddressPool
    - L2Advertisement (required for announcing IPs)

---

### NGINX Ingress Controller
- Acts as the entry point to the cluster
- Routes traffic to:
    - Vote application
    - Result application
- Uses a single domain for both services
- Handles:
    - Static files (e.g. `/app.js`)
    - WebSockets (`socket.io`)

---

### Application Deployment
- Namespace: `default`


Replicas:
- vote: 2
- other services: 1

- Uses Docker images built via CI/CD
- Images tagged with:
  $CI_COMMIT_SHORT_SHA

---

### CI/CD Pipeline

Implemented using GitLab CI with Kubernetes runner.

Jobs:
- 4 × Build Docker images
- 1 × Trivy vulnerability scan
- 1 × Update manifests for ArgoCD

Workflow:
1. Build images from Dockerfiles
2. Tag with commit SHA
3. Push to DockerHub
4. Update Kubernetes manifests
5. ArgoCD syncs changes automatically

Tools:
- Docker-in-Docker (DinD)
- Trivy
- GitLab Runner (Kubernetes-Runner)

---

### ArgoCD
- Watches:
    - `k8s-specification/`
    - `monitoring/`
- Separate applications:
    - App deployment
    - Monitoring stack
- Sync policy: automatic

---

### Monitoring Stack

Includes:
- Prometheus
- Alertmanager
- Grafana
- Node Exporter
- Loki
- Promtail

#### Prometheus
- Collects metrics from:
    - cAdvisor (CPU, memory)
    - node_exporter
    - MetalLB components
- Exposed on NodePort: 32000

#### Alertmanager
- Alerts:
    - InstanceDown
    - CPU usage > 80%
- Sends notifications to Telegram
![alert](images/alert.PNG)

#### Grafana
- Exposed on NodePort: 32001
- Uses dashboard ID: 1860
- Integrates Prometheus and Loki

#### Loki & Promtail
- Promtail collects logs from pods
- Loki stores and indexes logs
- Logs included in grafana dashboard:
    - app-vote
    - app-db
    - app-result

#### RBAC
- Configured for:
    - Prometheus
    - Promtail
- Includes:
    - ServiceAccounts
    - Roles
    - RoleBindings

---

## Access

| Service     | Port  |
|------------|------|
| Prometheus | 32000 |
| Grafana    | 32001 |

Ingress provides access to:
- Vote page
- Result page

---

## Notes
- All deployments use latest images from CI pipeline
- ArgoCD ensures cluster state matches repository
- Monitoring stack can be extended with additional alerts and dashboards

---
## Links
- Vote app: http://akovaliovi.devops.tbc
- Result app: http://akovaliovi.devops.tbc/result
- Prometheus: http://172.31.100.99:32000
- Grafana: http://172.31.100.99:32001 (admin is both login and password)
- Gitlab Repo: http://gitlab.devops.tbc/akovaliovi/final-project/
- ArgoCD: http://172.31.100.99:31614 (Login: admin Pasword: mXWPIqJRNgsx8GUD)


---
## Architecture

![Architecture](images/architecture.PNG)

---
## ☸️ GitOps Deployment (ArgoCD)
We use ArgoCD for continuous delivery. Below are the healthy states of our application and monitoring stacks as seen in the ArgoCD UI.

![ArgoCD](images/222.PNG)
![ArgoCD](images/333.PNG)
---
## Grafana and Loki Dashboard
![Grafana](images/1.PNG)
