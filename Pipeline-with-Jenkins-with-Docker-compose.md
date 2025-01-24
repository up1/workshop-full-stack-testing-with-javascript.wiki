# Pipeline with Jenkins with Docker compose

## 0. Clone or download project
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

## 4. Create Frontend service
```
$docker compose down
$export FRONTEND_PORT=3000
$docker compose build frontend
$docker compose up -d frontend

$docker compose ps
NAME              IMAGE           COMMAND                  SERVICE    CREATED         STATUS                 PORTS
cicd-backend-1    cicd-backend    "docker-entrypoint.s…"   backend    1 hours ago     Up 1 hours (healthy)   0.0.0.0:5001->5000/tcp
cicd-frontend-1   cicd-frontend   "/docker-entrypoint.…"   frontend   5 seconds ago   Up 3 seconds           0.0.0.0:3000->80/tcp
cicd-postgres-1   postgres:13     "docker-entrypoint.s…"   postgres   1 hours ago     Up 1 hours (healthy)   0.0.0.0:5432->5432/tcp
```

List of URLs
* http://localhost:3000
* Login with
  * user=demo1
  * password=n0te$App!23


## 5. Frontend testing with playwright
```
$docker compose up frontend_test --abort-on-container-exit --build
```

Report file in folder `frontend-test-report/`

## 6. Delete all resources
```
$docker compose down
$docker volume prune
```
