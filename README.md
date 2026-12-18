# Campus Eats — Online Food Ordering Deployment and Monitoring (Set B)

End-to-end containerized Online Food Ordering application (**Angular 18.2 + Nginx**, **Spring Boot 3.3.5 / Java 17 + Spring JDBC**, and **MySQL 8.0**) deployed with Kubernetes manifests, Prometheus scraping, a provisioned Grafana performance dashboard, and a Grafana Unified Alerting rule.

> The original Set B question paper has been preserved at [docs/SET-B-REQUIREMENTS.md](docs/SET-B-REQUIREMENTS.md).

---

## 1. Project Overview

**Campus Eats** lets users browse a persistent restaurant menu (`GET /api/menu`), place demo orders (`POST /api/orders`) with authoritative backend pricing and MySQL persistence, expose health probes (`GET /health`), and publish Micrometer/Prometheus HTTP metrics (`/actuator/prometheus`).

This repository satisfies both **Q1 (Containerization & Kubernetes Deployment)** and **Q2 (Prometheus Monitoring, Grafana Dashboarding & Alerting)** of SSED (AI316B) Set B without unnecessary infrastructure overhead.

---

## 2. Architecture

```text
                    USER / BROWSER
                          |
                          v
                  Kubernetes Ingress
               or NodePort (30080) / PF
                          |
                          v
                 FRONTEND SERVICE (frontend:80)
                          |
                          v
                Angular + Nginx Pod
                          |
                /api, /actuator, /health
                          |
                          v
                  BACKEND SERVICE (backend:8080)
                          |
                          v
                 Spring Boot Pod
                          |
                 Spring JDBC / SQL
                          |
                          v
                   MYSQL SERVICE (mysql:3306)
                          |
                          v
                   MySQL Pod (mysql:8.0)
                          |
                          v
                    MySQL PVC (mysql-pvc)


             MONITORING COMPONENTS (Namespace: food-ordering)

                  Spring Boot (backend:8080)
                       |
             /actuator/prometheus
                       |
                       v
                  Prometheus (prometheus:9090)
                       |
                       v
                    Grafana (grafana:3000)
                       |
              Dashboard + Latency Alert
```

All application and monitoring resources live in the `food-ordering` namespace and communicate via Kubernetes Service DNS (`frontend`, `backend`, `mysql`, `prometheus`, `grafana`).

---

## 3. Technologies Used

| Layer | Technology |
|---|---|
| Frontend | Angular 18.2 (standalone `AppComponent`), TypeScript 5.5, Nginx 1.27 Alpine |
| Backend | Java 17, Spring Boot 3.3.5, Spring Web, Spring JDBC (`JdbcTemplate`), Spring Boot Actuator, Micrometer Prometheus Registry |
| Database | MySQL 8.0 (`mysql:8.0`), H2 (MySQL compatibility mode for JUnit tests) |
| Containers | Docker multi-stage builds (`maven:3.9.9-eclipse-temurin-17-alpine` -> `eclipse-temurin:17-jre-alpine`, `node:20-slim` -> `nginx:1.27-alpine`) |
| Orchestration | Standard Kubernetes YAML manifests (Minikube / Kind / Docker Desktop compatible) |
| Monitoring & Alerting | Prometheus (`prom/prometheus:v2.55.1`), Grafana (`grafana/grafana:11.3.0`) with provisioned datasource, dashboard, and Unified Alerting |

---

## 4. Repository Structure

```text
SSED-ESE-Set-B/
├── README.md
├── .env.example
├── .gitignore
├── docker-compose.yml
├── backend/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/edu/lab/food/
│       │   │   ├── FoodApiApplication.java
│       │   │   ├── controller/
│       │   │   │   ├── HealthController.java
│       │   │   │   ├── MenuController.java
│       │   │   │   └── OrderController.java
│       │   │   ├── dto/
│       │   │   │   └── CreateOrderRequest.java
│       │   │   ├── repository/
│       │   │   │   ├── MenuRepository.java
│       │   │   │   └── OrderRepository.java
│       │   │   └── service/
│       │   │       ├── MenuService.java
│       │   │       └── OrderService.java
│       │   └── resources/
│       │       ├── application.properties
│       │       └── schema.sql
│       └── test/
│           ├── java/edu/lab/food/FoodApiApplicationTests.java
│           └── resources/application-test.properties
├── frontend/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── angular.json
│   ├── nginx.conf
│   ├── package.json
│   ├── package-lock.json
│   ├── proxy.conf.json
│   ├── tsconfig.json
│   ├── tsconfig.app.json
│   └── src/
│       ├── index.html
│       ├── main.ts
│       └── styles.css
├── k8s/
│   ├── 00-namespace.yaml
│   ├── 01-configmap.yaml
│   ├── 02-secret.yaml
│   ├── 03-database-pvc.yaml
│   ├── 04-database.yaml
│   ├── 05-backend.yaml
│   ├── 06-frontend.yaml
│   ├── 07-ingress.yaml
│   └── monitoring/
│       ├── prometheus.yaml
│       └── grafana.yaml
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   ├── dashboards/
│   │   └── food-ordering-dashboard.json
│   └── provisioning/
│       ├── alerting/
│       │   └── high-latency-alert.yaml
│       ├── dashboards/
│       │   └── dashboards.yaml
│       └── datasources/
│           └── datasource.yaml
├── scripts/
│   ├── build-push.sh
│   └── smoke-test.sh
├── docs/
│   └── SET-B-REQUIREMENTS.md
└── evidence/
    └── ...
```

---

## 5. Prerequisites

- Git
- Java 17 (`JAVA_HOME` configured) and Apache Maven 3.9+
- Node.js 20+ and npm (Node 20 LTS used in Docker; verified locally with Node 24 as well)
- Docker Desktop (or Docker Engine + Buildx + Compose v2)
- `kubectl`
- A local Kubernetes cluster (`minikube` or `kind`, or Docker Desktop Kubernetes)
- Docker Hub account (only if pushing images to Docker Hub)

---

