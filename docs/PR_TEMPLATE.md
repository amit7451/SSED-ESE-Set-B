## Student Details
- **Name:** Amit Kumar
- **University Roll Number:** 2400291530030
- **University Registration No:** 202401100400031
- **Branch:** CSE(AIML) Sec A
- **Forked Repository URL:** https://github.com/amit7451/SSED-ESE-Set-B

## Deployment Details
- **Kubernetes Cluster:** Minikube (Docker driver)
- **Namespace:** `food-ordering`
- **Frontend Image:** `amit7451/food-ordering-frontend:1.0.0` (https://hub.docker.com/r/amit7451/food-ordering-frontend)
- **Backend Image:** `amit7451/food-ordering-backend:1.0.0` (https://hub.docker.com/r/amit7451/food-ordering-backend)
- **Application Access URL:** `http://localhost:8081` (or NodePort `30080` / `http://food-ordering.local`)
- **Prometheus URL:** `http://localhost:9090`
- **Grafana URL:** `http://localhost:3000`

## Summary of Completed Tasks
- Implemented layered Spring Boot backend (`controller`, `service`, `repository`, `dto`) with Spring JDBC and MySQL persistence (`menu_items`, `orders`, `order_items`) plus idempotent menu seeding.
- Updated Angular 18 standalone frontend (`Campus Eats`) with loading/error/order states, `proxy.conf.json`, committed `package-lock.json`, and Nginx reverse proxy (`/api/`, `/actuator/`, `/health`).
- Created multi-stage Dockerfiles (`backend/Dockerfile`, `frontend/Dockerfile`), `docker-compose.yml`, and `scripts/build-push.sh`.
- Authored Kubernetes manifests in `k8s/` (Namespace, ConfigMap, Secret, MySQL PVC + Deployment/Service, Backend Deployment/Service with `/health` probes and initContainer, Frontend Deployment/NodePort Service, optional Ingress).
- Deployed Prometheus scraping `/actuator/prometheus` and Grafana with auto-provisioned datasource, `Food Ordering Application Performance` dashboard (`grafana/dashboards/food-ordering-dashboard.json`), and `Food Ordering - High API Latency` alert rule.
- Verified automated backend/frontend tests, Minikube deployment, MySQL PVC persistence across pod restarts, Prometheus metrics/targets, Grafana dashboard & alert rule, and `scripts/smoke-test.sh`; attached outputs in `evidence/`.
