# Pipeline with Jenkins with Docker compose

## 0. Clone project
```
$git clone git@github.com:up1/workshop-full-stack-testing-with-javascript.git demo01
$cd demo01
```

## 1. Create database and initial data for test
```
$docker compose up -d postgres
$docker compose ps
NAME              IMAGE         COMMAND                  SERVICE    CREATED         STATUS                   PORTS
cicd-postgres-1   postgres:13   "docker-entrypoint.s…"   postgres   7 seconds ago   Up 7 seconds (healthy)   0.0.0.0:5432->5432/tcp
```

## 2. Create Backend service
```
$export BACKEND_PORT=5001
$docker compose build backend
$docker compose up -d backend

$docker compose ps
NAME              IMAGE          COMMAND                  SERVICE    CREATED          STATUS                    PORTS
cicd-backend-1    cicd-backend   "docker-entrypoint.s…"   backend    37 seconds ago   Up 7 seconds (healthy)    0.0.0.0:5001->5000/tcp
cicd-postgres-1   postgres:13    "docker-entrypoint.s…"   postgres   42 minutes ago   Up 42 minutes (healthy)   0.0.0.0:5432->5432/tcp
```
List of URLs
* http://localhost:5001/health

## 3. Backend testing with postman
```
$docker compose up backend_test --abort-on-container-exit --build
```

Report file in folder `postman-test-report/`
