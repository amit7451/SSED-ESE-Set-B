# Verification Evidence

All outputs in this directory were captured from real executions on 2026-12-18 (local Maven/Angular builds, Docker Hub push, and live Minikube deployment in namespace `food-ordering`).

## Captured Artifacts

| File | Description |
|---|---|
| `backend-tests.txt` | `mvn test` output (`FoodApiApplicationTests`: 6/6 passing tests using H2 in MySQL mode) |
| `frontend-build.txt` | `npm run typecheck` and `ng build --configuration production` output (`0` errors) |
| `docker-images.txt` | Local multi-stage builds (`food-ordering-backend`, `food-ordering-frontend`) |
| `docker-push.txt` | `./scripts/build-push.sh` build & push to Docker Hub (`amit7451/food-ordering-backend:1.0.0`, `amit7451/food-ordering-frontend:1.0.0`) |
| `k8s-resources.txt` | Live Minikube `kubectl get namespaces` and `kubectl get pods,deployments,svc,pvc,ingress -n food-ordering -o wide` (all 5 Pods `1/1 Running`, `mysql-pvc` `Bound`) |
| `mysql-persistence.txt` | Live Minikube MySQL `menu_items`, `orders`, and `order_items` verified across `kubectl rollout restart deployment/backend` |
| `smoke-test-output.txt` | `scripts/smoke-test.sh` passing against live Minikube (`http://localhost:8081` and `http://localhost:9090`) |
| `actuator-prometheus-sample.txt` | Sample `http_server_requests_seconds_*` histogram metrics from `/actuator/prometheus` |
| `prometheus-targets.json` | Live Minikube Prometheus `/api/v1/targets` showing `food-ordering-backend` (`http://backend:8080/actuator/prometheus`) `up` |
| `prometheus-queries.json` | Live Minikube PromQL query results for `up`, request rate, p95 latency, and 5xx rate |
| `grafana-dashboard-live.json` | Provisioned `Food Ordering Application Performance` dashboard on Minikube Grafana (`/api/dashboards/uid/food-ordering-perf`) |
| `grafana-alert-normal.json` | Live Minikube Grafana Unified Alerting rule `Food Ordering - High API Latency` (`$A > 1 && $B > 0.01`, `for: 2m`, `interval: 30s`) evaluating in `Normal` state (`health: ok`) |
| `grafana-alert-firing.json` | Controlled alert demonstration (temporary `$A > 0.005` threshold on a test Grafana container) capturing the 2-minute `Pending` -> `Alerting` (`firing`) transition; final deployed rule remains at `1` second |

## Browser Screenshots to Add Before Raising the Pull Request

Take screenshots from the live running Minikube URLs (`http://localhost:8081`, `http://localhost:9090`, `http://localhost:3000`) and save them here:
- `01-k8s-pods-svc-pvc.png` — terminal output of `kubectl get pods,svc,pvc -n food-ordering`
- `02-campus-eats-order.png` — Campus Eats UI (`http://localhost:8081`) showing menu & green order reference banner
- `03-prometheus-targets.png` — Prometheus Targets (`http://localhost:9090/targets`) showing `UP`
- `04-prometheus-queries.png` — Prometheus Graph (`http://localhost:9090/graph`) showing the 3 PromQL queries
- `05-grafana-dashboard.png` — Grafana dashboard (`Food Ordering Application Performance`) with populated panels
- `06-grafana-alert-rule.png` — Grafana Alerting rule (`Food Ordering - High API Latency`) state
