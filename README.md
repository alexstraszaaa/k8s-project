# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```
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


![Architecture](architecture.png)

![ArgoCD](222.png)
![ArgoCD](333.png)
eus
Kubernetes --> Promtail
Promtail --> Loki
Prometheus --> Grafana
Loki --> Grafana
Prometheus --> Alertmanager
Alertmanager --> Telegram[Telegram Alerts]
