# SET B — ESE Question Paper SSED (AI316B)

## Task: Deployment of Fullstack Applications in Kubernetes

| Particular | Details |
|---|---|
| Task | Deployment and Monitoring of an Online Food Ordering System |
| Duration | 3 Hours |
| Maximum Marks | 100 |
| Questions | 2 (50 marks each) |

## General Instructions

1. Attempt both questions. Both questions are based on the **same Online Food Ordering application** supplied in the Set B starter project.
2. Use Minikube, Kind, or any available Kubernetes cluster.
3. Build and push application images to Docker Hub or another accessible container registry.
4. Use standard Kubernetes resources and YAML manifests. Do not use cloud-provider-specific services.
5. Use Ingress where available; otherwise use NodePort or `kubectl port-forward`.
6. Use the supplied Angular frontend, Java Spring Boot backend, and MySQL database as the application baseline.
7. You may modify the supplied source code and configuration to complete the tasks.
8. Submit source code, Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard export, screenshots, and a README containing commands and URLs.
9. **Fork the Repository:** Before cloning the starter project, students must fork the official Set A repository into their own GitHub account.

10. **Clone Your Fork:** Clone the forked repository to your local system. Do not directly clone the instructor's original repository.

11. **Work on Your Fork:** Complete all tasks, including Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard exports, and documentation, within your forked repository.

12. **Commit and Push:** Commit your changes regularly with meaningful commit messages and push them to your forked GitHub repository.

13. **Create a Pull Request:** Once all tasks are completed, create a Pull Request (PR) from your forked repository to the original instructor repository.

14. **PR Documentation:** Include your name, university roll number, deployment details, application URL, and a summary of completed tasks in the Pull Request description.

15. **Final Submission:** Submit the following on Moodle:
    - GitHub repository URL (forked repository).
    - Pull Request URL.
    - Completed project source code and configuration files.
    - Screenshots and evidence of successful deployment and monitoring.
    - README.md containing setup instructions, application URLs, and verification steps.

**Important:** Submission through a GitHub Pull Request is mandatory. Submissions without a valid Pull Request will be considered incomplete.

---

# Q1. Containerization and Kubernetes Deployment of the Online Food Ordering System (50 Marks)

## Scenario

A food delivery company wants to deploy an Online Food Ordering System. Customers can browse a sample menu, select food items, and place demo orders.

The supplied starter application contains:

- **Frontend:** Angular application.
- **Backend:** Java Spring Boot REST API.
- **Database:** MySQL configuration and service.
- **API endpoints:** `/api/menu`, `/api/orders`, `/health`, and `/actuator/prometheus`.

Your task is to containerize the application and deploy it on Kubernetes.

### Part A — Docker Containerization (10 Marks)

1. Review the supplied Angular and Spring Boot source code.
2. Create or optimize Dockerfiles for the Angular frontend and Spring Boot backend.
3. Use multi-stage builds to separate build-time and runtime environments.
4. Build and tag both images.
5. Push both images to Docker Hub or another accessible registry.
6. Configure the backend's MySQL connection using environment variables.

### Part B — Kubernetes Deployment (30 Marks)

Create and apply Kubernetes manifests to deploy the application.

1. Create a Namespace named `food-ordering`.
2. Create Deployments for frontend, backend, and MySQL.
3. Create ClusterIP Services for backend and MySQL.
4. Expose the frontend using Ingress or NodePort.
5. Create a ConfigMap for non-sensitive configuration such as database host, database name, and application port.
6. Create a Secret for MySQL credentials.
7. Create a PVC for MySQL data persistence.
8. Configure CPU and memory requests and limits for frontend and backend.
9. Configure liveness and readiness probes for the Spring Boot backend using `/health`.
10. Configure the backend to use Kubernetes Service DNS to connect to MySQL.
11. Verify that the frontend can retrieve the menu and submit a demo order through the backend.

### Verification

- `kubectl get pods -n food-ordering` shows the application Pods Running/Ready.
- `kubectl get svc -n food-ordering` shows the expected Services.
- `kubectl get pvc -n food-ordering` shows the database PVC Bound, where dynamic provisioning is available.
- The frontend is accessible through the configured URL or port-forward.
- The menu loads and a demo order request returns a successful response.

### Q1 Deliverables

- Angular and Spring Boot Dockerfiles.
- Docker image names and registry links.
- Namespace, Deployment, Service, ConfigMap, Secret, PVC, and Ingress/NodePort manifests.
- Screenshots or command output showing successful deployment.
- Application URL and test evidence for menu retrieval and demo order submission.

**Expected Outcome:** The Online Food Ordering frontend, backend, and MySQL database are containerized and deployed on Kubernetes, with working service connectivity, configuration, health probes, and persistent database storage.

### Q1 Marking Scheme

| Component | Marks |
|---|---:|
| Frontend and backend Dockerfiles/builds | 6 |
| Image tagging and registry push | 4 |
| Namespace, Deployments and Services | 10 |
| ConfigMap and Secret | 4 |
| MySQL PVC and persistence configuration | 4 |
| Ingress/NodePort and application connectivity | 4 |
| Resource requests/limits and health probes | 4 |
| Demonstration and deployment evidence | 4 |
| Documentation and submission quality | 4 |
| **Total** | **50** |

---

# Q2. Performance Monitoring, Dashboarding and Alerting for the Online Food Ordering System (50 Marks)

## Scenario

The Online Food Ordering System has been deployed successfully. The company wants to monitor API traffic, response latency, and server errors to ensure a responsive customer experience.

Continue working with the **same Online Food Ordering deployment from Q1**. Do not create a different application.

### Part A — Application Metrics and Prometheus (20 Marks)

1. Verify that the Spring Boot application exposes Prometheus-compatible metrics at `/actuator/prometheus`.
2. Ensure Spring Boot Actuator and the Micrometer Prometheus registry are enabled.
3. Configure Prometheus to scrape the backend Service in the `food-ordering` Namespace.
4. Verify that the backend scrape target is `UP`.
5. Execute and explain these PromQL queries. The metric names below are standard Micrometer HTTP server metric names; adapt them only if the deployed instrumentation differs.

**Query 1 — HTTP request rate**
```promql
sum(rate(http_server_requests_seconds_count[5m]))
```

**Query 2 — 95th percentile HTTP response latency**
```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_requests_seconds_bucket[5m])
  )
)
```

**Query 3 — HTTP 5xx response rate**
```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
```

### Part B — Grafana Dashboard (15 Marks)

Connect Grafana to Prometheus and create a dashboard named **Food Ordering Application Performance**.

Include the following panels:

1. HTTP request rate over time.
2. 95th percentile HTTP response latency.
3. HTTP 5xx response rate.
4. Backend Pod availability or readiness, if kube-state-metrics is available.

For each panel, provide a meaningful title, correct query, and suitable visualization.

### Part C — Alerting (10 Marks)

Create one Grafana alert rule:

- Alert condition: 95th percentile HTTP response latency exceeds 1 second for 2 consecutive minutes.
- Use a minimum-traffic condition or explain how you avoid false alerts when there are no requests.
- Configure an alert evaluation interval and a meaningful rule name.
- Demonstrate the alert rule using a controlled test condition or simulated metric if necessary. External email delivery is not required.

### Part D — Verification and Documentation (5 Marks)

1. Demonstrate the Prometheus target status.
2. Demonstrate all dashboard panels with collected data.
3. Show the configured alert rule and its evaluation status.
4. Submit the Prometheus configuration, Grafana dashboard JSON export, screenshots, and PromQL queries.

### Q2 Deliverables

- Spring Boot metrics endpoint evidence.
- Prometheus scrape configuration.
- Three PromQL queries and their output screenshots.
- Grafana dashboard JSON export.
- Dashboard screenshots showing the required panels.
- Alert rule configuration and screenshot.
- Short README explaining how to reproduce the monitoring setup.

**Expected Outcome:** The deployed Online Food Ordering application is monitored through Prometheus, visualized in Grafana, and protected by a latency alert rule.

### Q2 Marking Scheme

| Component | Marks |
|---|---:|
| Spring Boot Actuator and Prometheus metrics | 6 |
| Prometheus scrape configuration and target verification | 6 |
| Three PromQL queries and interpretation | 8 |
| Grafana data source and dashboard panels | 15 |
| Alert rule configuration and demonstration | 10 |
| Documentation and evidence | 5 |
| **Total** | **50** |

---

## Examiner Notes

1. Students may use `kube-prometheus-stack` or manually deployed Prometheus and Grafana.
2. Prometheus must be able to reach the Spring Boot metrics endpoint through a Kubernetes Service or another documented in-cluster target.
3. Micrometer metric names and labels may vary with application versions and configuration. Accept equivalent working PromQL queries when students document the metrics exposed by their application.
4. Pod readiness metrics may require kube-state-metrics. If it is not available in the examination cluster, assess the application metrics panels and allow students to document the missing cluster-level exporter.
5. HPA is not required in this Set B paper.
6. Use the cluster's default StorageClass for PVC provisioning where available. If dynamic provisioning is unavailable, assess the PVC manifest and documented storage limitation fairly.
7. Award marks for working, verifiable configurations rather than the mere presence of YAML files.


---

# Implementation & Monitoring Guide (Q1 & Q2)

## 1. Repository Artifacts Added / Updated

- **Containerization (`backend/`, `frontend/`)**
  - `backend/Dockerfile`, `backend/.dockerignore` — Multi-stage Maven (`maven:3.9.9-eclipse-temurin-17-alpine`) + JRE 17 (`eclipse-temurin:17-jre-alpine`) image (`akashbhartii/food-ordering-backend:1.0`).
  - `frontend/Dockerfile`, `frontend/.dockerignore`, `frontend/nginx.conf` — Multi-stage Node 20 (`ng build --configuration=production` copying `dist/food-ui/browser`) + Nginx 1.27 runtime image (`akashbhartii/food-ordering-frontend:1.0`) proxying `/api/` and `/actuator/` to `http://backend:8080`.
- **Kubernetes Application Manifests (`k8s/`)**
  - `k8s/00-namespace.yaml` (`food-ordering`)
  - `k8s/01-configmap.yaml` (`food-config`: `DB_HOST`, `DB_PORT`, `DB_NAME`, `SERVER_PORT`, `SPRING_DATASOURCE_URL`)
  - `k8s/02-secret.yaml` (`mysql-secret`: `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD`)
  - `k8s/03-database-pvc.yaml` (`mysql-pvc`: `ReadWriteOnce`, `1Gi`)
  - `k8s/04-database.yaml` (`mysql` Deployment + `ClusterIP` Service on `3306`)
  - `k8s/05-backend.yaml` (`backend` Deployment with `/health` probes + resource limits + `ClusterIP` Service `backend` on `8080`)
  - `k8s/06-frontend.yaml` (`frontend` Deployment + `NodePort` Service `frontend` on `80` / `nodePort: 30080`)
  - `k8s/07-ingress.yaml` (`food-ordering-ingress` routing `/` to `frontend:80`)
- **Monitoring & Alerting (`prometheus/`, `monitoring/`, `grafana/`)**
  - `backend/src/main/resources/application.properties` — Exposes `health,info,prometheus`, enables Kubernetes health probes, and enables `management.metrics.distribution.percentiles-histogram.http.server.requests=true`.
  - `prometheus/prometheus.yml` — Scrapes `backend.food-ordering.svc.cluster.local:8080` at `/actuator/prometheus` every `15s`.
  - `monitoring/k8s-prometheus-grafana.yaml` — Deploys Prometheus (`NodePort: 30090`) and Grafana (`NodePort: 30300`, pre-provisioned Prometheus datasource) into the `monitoring` namespace.
  - `monitoring/servicemonitor.yaml` — Optional `ServiceMonitor` for clusters running `kube-prometheus-stack`.
  - `grafana/food-ordering-dashboard.json` — Importable Grafana dashboard titled **Food Ordering Application Performance**.
  - `grafana/alert-rule-p95-latency.json` — Reference Grafana Unified Alerting rule for `p95 latency > 1s for 2m`.

---

## 2. Q1 Build, Push, and Kubernetes Deployment Commands

```bash
# Build & test locally, then push images
docker build -t akashbhartii/food-ordering-backend:1.0 ./backend
docker build -t akashbhartii/food-ordering-frontend:1.0 ./frontend
docker push akashbhartii/food-ordering-backend:1.0
docker push akashbhartii/food-ordering-frontend:1.0

# Deploy application to Kubernetes
kubectl apply -f k8s/

# Verify resources
kubectl get pods,svc,pvc,ingress -n food-ordering
```

**Access URLs (depending on cluster type):**
- **NodePort**: `http://<node-or-minikube-ip>:30080` (or `minikube service frontend -n food-ordering --url`)
- **Ingress**: `http://<ingress-ip>/`
- **Port-Forward**: `kubectl port-forward svc/frontend 8080:80 -n food-ordering` -> `http://localhost:8080`

---

## 3. Q2 Prometheus & Grafana Setup Instructions

### Option A — Deploy Prometheus & Grafana Manifests (Provided)

```bash
kubectl apply -f monitoring/k8s-prometheus-grafana.yaml
kubectl get pods,svc -n monitoring
```

- **Prometheus UI**: `http://<node-ip>:30090` (or `kubectl port-forward svc/prometheus 9090:9090 -n monitoring`)
- **Grafana UI**: `http://<node-ip>:30300` (or `kubectl port-forward svc/grafana 3000:3000 -n monitoring`), default credentials `admin` / `admin`.
  - The Prometheus datasource (`http://prometheus.monitoring.svc.cluster.local:9090`) is auto-provisioned via `grafana-datasources` ConfigMap.

### Option B — Deploy via `kube-prometheus-stack` (Includes `kube-state-metrics`)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace
kubectl apply -f monitoring/servicemonitor.yaml
```

> **Note on `kube-state-metrics`**: `kube_pod_status_ready` requires `kube-state-metrics` (included in Option B). In Option A (minimal Prometheus + Grafana), use `up{job="food-ordering-spring"}` to verify backend availability if `kube-state-metrics` is not installed separately.

---

## 4. Importing the Grafana Dashboard

1. Open Grafana (`http://localhost:3000` or NodePort `30300`) and sign in.
2. Go to **Dashboards -> New -> Import**.
3. Upload `grafana/food-ordering-dashboard.json`.
4. Select your **Prometheus** datasource when prompted (`DS_PROMETHEUS`) and click **Import**.
5. Confirm the dashboard title is **Food Ordering Application Performance** with all four panels:
   - **Request Rate** (`reqps`)
   - **P95 Response Latency** (`s`, with 1s threshold line)
   - **HTTP 5xx Error Rate** (`reqps`)
   - **Backend Pod Availability / Readiness** (`stat`)

---

## 5. PromQL Queries

These queries match the Micrometer metrics exposed by Spring Boot 3.3.5 at `/actuator/prometheus` (with `http.server.requests` histogram buckets enabled) and `kube-state-metrics`:

1. **HTTP Request Rate**
   ```promql
   sum(rate(http_server_requests_seconds_count[5m]))
   ```
   *Explanation*: Aggregates the per-second rate of all HTTP requests handled by Spring Boot over a 5-minute sliding window.

2. **95th Percentile HTTP Response Latency**
   ```promql
   histogram_quantile(
     0.95,
     sum by (le) (
       rate(http_server_requests_seconds_bucket[5m])
     )
   )
   ```
   *Explanation*: Computes the 95th percentile latency (in seconds) across all endpoints from `http_server_requests_seconds_bucket` histogram counters.

3. **HTTP 5xx Error Rate**
   ```promql
   sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) or vector(0)
   ```
   *Explanation*: Measures server-side 5xx errors per second. `or vector(0)` prevents empty graphs when no 5xx responses have occurred yet.

4. **Backend Pod Availability / Readiness (`kube-state-metrics`)**
   ```promql
   sum(kube_pod_status_ready{namespace="food-ordering", pod=~"backend-.*", condition="true"})
   ```
   *Fallback without `kube-state-metrics`*: `up{job="food-ordering-spring"}` (reports `1` when Prometheus successfully scrapes `backend.food-ordering.svc.cluster.local:8080`).

---

## 6. Grafana Latency Alert Configuration

Reference export: `grafana/alert-rule-p95-latency.json`

- **Rule Name**: `High Backend P95 Latency (>1s)`
- **Folder / Group**: `Food Ordering` / `food-ordering-alerts`
- **Query A (PromQL)**:
  ```promql
  histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))
    and on() (sum(rate(http_server_requests_seconds_count[5m])) > 0.01)
  ```
- **Reduce (`B`)**: `Last` of `A`
- **Threshold (`C`)**: `B` **IS ABOVE** `1` (1 second)
- **Evaluation interval**: `30s`
- **Pending period (`for`)**: `2m` (2 consecutive minutes)
- **Avoiding False Alerts on Idle Traffic**:
  - `and on() (sum(rate(http_server_requests_seconds_count[5m])) > 0.01)` ensures the query only emits a value when request traffic exceeds `0.01 req/s`.
  - Setting **Alert state if no data or all values are null** (`noDataState`) to **`OK`** guarantees that `0` traffic / `NaN` histogram windows stay `Normal` instead of firing falsely.

---

## 7. Verification Steps

1. **Spring Boot Metrics Endpoint**
   ```bash
   kubectl port-forward svc/backend 8080:8080 -n food-ordering
   curl -s http://localhost:8080/health
   curl -s http://localhost:8080/actuator/prometheus | grep http_server_requests_seconds_bucket
   ```
   Confirm `http_server_requests_seconds_bucket` lines with `le="..."` are returned after hitting `/api/menu` or `/api/orders`.
2. **Prometheus Target Status**
   - Open Prometheus UI -> **Status -> Targets** and verify `food-ordering-spring` (`http://backend.food-ordering.svc.cluster.local:8080/actuator/prometheus`) is **`UP`**.
   - Run the three PromQL queries under **Graph** after generating traffic:
     ```bash
     for i in $(seq 1 30); do curl -s http://localhost:8080/api/menu > /dev/null; done
     ```
3. **Grafana Dashboard & Alert Rule**
   - Open **Food Ordering Application Performance** in Grafana and verify panels display live points.
   - To verify the alert rule (`>1s` for `2m`) under a controlled test without altering production endpoints, you can temporarily lower the threshold or test against a controlled latency condition / simulated series in Grafana Alerting's **Preview** and evaluation state view, then restore `> 1` second and capture the `Firing` state screenshot.

---

## 8. Screenshots & Evidence Checklist

- [ ] `docker build` and `docker push` outputs for `akashbhartii/food-ordering-backend:1.0` and `akashbhartii/food-ordering-frontend:1.0`
- [ ] `kubectl get pods,svc,pvc,ingress -n food-ordering` showing `Running`/`Ready` and `Bound` PVC
- [ ] Browser screenshot of Campus Eats UI loading `/api/menu` and placing a demo order (`POST /api/orders`)
- [ ] `/actuator/prometheus` output showing `http_server_requests_seconds_count` and `http_server_requests_seconds_bucket`
- [ ] Prometheus **Targets** page showing `food-ordering-spring` as `UP`
- [ ] Prometheus **Graph** screenshots for Request Rate, P95 Latency, and 5xx Error Rate
- [ ] Grafana **Food Ordering Application Performance** dashboard showing all panels with data
- [ ] Grafana **Alert Rules** view showing `High Backend P95 Latency (>1s)` rule configuration and `Firing` evaluation status
