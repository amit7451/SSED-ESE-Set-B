# Verification Evidence

All outputs in this directory were captured from real local executions on 2026-12-18.

## Captured Artifacts

| File | Description |
|---|---|
| `backend-tests.txt` | `mvn test` output (`FoodApiApplicationTests`: 6/6 passing tests using H2 in MySQL mode) |
| `frontend-build.txt` | `npm run typecheck` and `ng build --configuration production` output (`0` errors) |
| `docker-images.txt` | Local multi-stage builds `food-ordering-backend:local` (373 MB / 122 MB) and `food-ordering-frontend:local` (73.9 MB / 21 MB) |
| `mysql-persistence.txt` | Live MySQL 8.0 query output (`menu_items`, `orders`, `order_items`) verified after restarting the backend container |
| `smoke-test-output.txt` | `scripts/smoke-test.sh` verification against `http://localhost:8081` and `http://localhost:9090` |
| `prometheus-targets.json` | Prometheus `/api/v1/targets` showing `food-ordering-backend` (`http://backend:8080/actuator/prometheus`) `up` |
| `prometheus-queries.json` | Live PromQL query outputs for `up`, HTTP request rate, p95 latency, and HTTP 5xx error rate |
| `grafana-dashboard-live.json` | Provisioned `Food Ordering Application Performance` dashboard returned from Grafana `/api/dashboards/uid/food-ordering-perf` |
| `grafana-alert-normal.json` | Grafana Unified Alerting rule `Food Ordering - High API Latency` (`$A > 1 && $B > 0.01`, `for: 2m`, `interval: 30s`) evaluating in `Normal` state |
| `grafana-alert-firing.json` | Controlled demonstration (temporary `$A > 0.005` threshold on a test container) showing the 2-minute `Pending` -> `Alerting` (`firing`) transition; final repository rule remains at `1` second |

## Remaining Cluster & Browser Evidence to Capture After Installing Minikube/Kind

No local Kubernetes cluster (`minikube` / `kind` / Docker Desktop Kubernetes) or Chrome remote-debugging session was active during this run. Once Minikube/Kind is installed and deployed, capture:

1. `kubectl get pods,deployments,svc,pvc -n food-ordering` showing all Pods `Ready` and `mysql-pvc` `Bound`.
2. Browser screenshots of:
   - Campus Eats UI (`http://localhost:8081`) with menu loaded and a placed order reference (`FOOD-...`).
   - Prometheus Targets (`http://localhost:9090/targets`) and PromQL Graph queries.
   - Grafana `Food Ordering Application Performance` dashboard and `Food Ordering - High API Latency` alert rule state.
