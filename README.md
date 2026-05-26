# goorm-k8s

`goorm-k8s`는 Footprint 서비스의 Kubernetes 배포 구성을 관리하기 위한 매니페스트 저장소입니다.

React 프론트엔드, Spring Boot 백엔드, MySQL 데이터베이스, Prometheus/Grafana 모니터링, Nginx Ingress 구성을 Kubernetes 환경에 배포하기 위한 YAML 리소스를 포함합니다.

이 저장소는 애플리케이션 소스 코드가 아니라, 서비스 실행에 필요한 인프라 배포 구성을 관리하는 레포지토리입니다.

---

## 구성 개요

```mermaid
flowchart LR
    User[사용자] --> Ingress[Nginx Ingress]

    Ingress --> React[React Frontend
react-service:3000]
    Ingress --> Spring[Spring Boot API
spring-service:9090]
    Ingress --> Prometheus[Prometheus
prometheus-service:9091]
    Ingress --> Grafana[Grafana
grafana-service:3033]

    Spring --> MySQL[MySQL 8.3
mysql-service:3306]

    Prometheus --> Metrics[/api/actuator/prometheus]
    Grafana --> Prometheus

    MySQL --> MySQLPVC[(mysql-pvc)]
    Prometheus --> PromPVC[(pvc-prometheus)]
    Grafana --> GrafanaPVC[(pvc-grafana)]
```

---

## 주요 기술 스택

| 영역                      | 사용 기술                                    |
| ----------------------- | ---------------------------------------- |
| Container Orchestration | Kubernetes                               |
| Manifest 관리             | Kustomize                                |
| Frontend                | React                                    |
| Backend                 | Spring Boot                              |
| Database                | MySQL 8.3.0                              |
| Monitoring              | Prometheus, Grafana                      |
| Ingress                 | Nginx Ingress                            |
| Secret 관리               | Kubernetes Secret, `.gitignore` 기반 로컬 분리 |

---

## 디렉터리 구조

```bash
.
├── .gitignore
├── goorm.manifest
└── k8s
    ├── kustomization.yaml
    ├── mysql.yaml
    ├── react.yaml
    ├── spring.yaml
    ├── configs
    │   ├── grafana-config.yaml
    │   ├── mysql-config.yaml
    │   └── prometheus-config.yaml
    ├── monitoring
    │   ├── grafana.yaml
    │   └── prometheus.yaml
    └── nginx
        ├── grafana-nginx.yaml
        ├── mysql-nginx.yaml
        ├── nginx.yaml
        ├── prometheus-nginx.yaml
        ├── react-nginx.yaml
        └── spring-nginx.yaml
```

> `nginx/nginx.yaml`은 현재 기본 Ingress 템플릿 성격의 파일이며, `kustomization.yaml`에서는 주석 처리되어 기본 배포 대상에 포함되지 않습니다.

---

## 리소스 설명

### 애플리케이션

| 파일                | 설명                                                                                                                                                       |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `k8s/react.yaml`  | React 프론트엔드 Deployment와 Service를 정의합니다. 3000번 포트를 노출합니다.                                                     |
| `k8s/spring.yaml` | Spring Boot 백엔드 Deployment와 Service를 정의합니다. 9090번 포트를 노출합니다. DB, AWS, Kakao 관련 설정은 `spring-secret`에서 주입합니다. |
| `k8s/mysql.yaml`  | MySQL 8.3.0 Deployment, Service, PVC를 정의합니다. `/var/lib/mysql`, MySQL 설정, 초기화 SQL을 볼륨으로 마운트합니다.                                                           |

### ConfigMap

| 파일                                   | 설명                                                                            |
| ------------------------------------ | ----------------------------------------------------------------------------- |
| `k8s/configs/mysql-config.yaml`      | MySQL DB 이름, 사용자, 인증 플러그인 설정, 초기화 SQL을 관리합니다.                                 |
| `k8s/configs/prometheus-config.yaml` | Prometheus scrape 설정을 관리합니다. 현재 `/api/actuator/prometheus` 경로를 수집 대상으로 사용합니다. |
| `k8s/configs/grafana-config.yaml`    | Grafana의 `root_url`, sub path 설정을 관리합니다.                                      |

### 모니터링

| 파일                               | 설명                                          |
| -------------------------------- | ------------------------------------------- |
| `k8s/monitoring/prometheus.yaml` | Prometheus Deployment, Service, PVC를 정의합니다. |
| `k8s/monitoring/grafana.yaml`    | Grafana Deployment, Service, PVC를 정의합니다.    |

### Ingress

| 파일                                | 설명                                                                                                                                 |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `k8s/nginx/react-nginx.yaml`      | `/` 경로를 React 서비스로 라우팅합니다.                                                                                                         |
| `k8s/nginx/spring-nginx.yaml`     | `/api`, `/swagger-ui`, `/v3`, `/v2` 경로를 Spring 서비스로 라우팅합니다.                                                                        |
| `k8s/nginx/prometheus-nginx.yaml` | `/prometheus` 경로를 Prometheus 서비스로 라우팅합니다.                                                                                          |
| `k8s/nginx/grafana-nginx.yaml`    | `/grafana` 경로를 Grafana 서비스로 라우팅합니다.                                                                                                |
| `k8s/nginx/mysql-nginx.yaml`      | MySQL 3306 포트 노출을 위한 Nginx TCP service mapping ConfigMap을 정의합니다. 단, 실제 외부 노출 여부는 Ingress Controller의 TCP services 설정 여부에 따라 달라집니다. |

---

## 배포 전 준비 사항

### 1. Kubernetes 클러스터 접근 권한 확인

아래 명령어가 정상 동작해야 합니다.

```bash
kubectl get nodes
kubectl get namespace
```

### 2. Secret 파일 생성

보안 정보는 저장소에 포함하지 않습니다. `.gitignore`에서 `k8s/configs/*-secret.yaml` 파일을 제외하도록 설정되어 있으므로, 배포 환경에서 직접 Secret 파일을 생성해야 합니다.

`kustomization.yaml`에서 `spring-secret.yaml`, `mysql-secret.yaml`을 참조하므로 두 파일이 없으면 `kubectl apply -k k8s` 명령은 실패합니다.

#### `k8s/configs/mysql-secret.yaml`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secrets
type: Opaque
stringData:
  MYSQL_ROOT_PASSWORD: "<mysql-root-password>"
```

#### `k8s/configs/spring-secret.yaml`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: spring-secret
type: Opaque
stringData:
  port: "9090"
  db_url: "jdbc:mysql://mysql-service:3306/footprint?serverTimezone=Asia/Seoul&characterEncoding=UTF-8"
  db_user: "<db-user>"
  db_password: "<db-password>"
  db_driver: "com.mysql.cj.jdbc.Driver"

  aws_access: "<aws-access-key>"
  aws_secret: "<aws-secret-key>"
  aws_s3: "<s3-bucket-name>"
  aws_region: "<aws-region>"
  cloud_front: "<cloudfront-domain>"

  kakao_clientId: "<kakao-client-id>"
  kakao_redirectURI: "<kakao-redirect-uri>"
  kakao_password: "<kakao-password>"
```

> `db_user`, `db_password`는 `mysql-config.yaml`의 초기화 SQL에서 생성하는 DB 사용자와 일치해야 합니다.

---

## 배포 방법

### 1. 저장소 클론

```bash
git clone https://github.com/dev-len/goorm-k8s.git
cd goorm-k8s
```

### 2. Secret 파일 생성 확인

```bash
ls k8s/configs/*-secret.yaml
```

아래 두 파일이 존재해야 합니다.

```bash
k8s/configs/mysql-secret.yaml
k8s/configs/spring-secret.yaml
```

### 3. Kustomize 기반 배포

```bash
kubectl apply -k k8s
```

### 4. 배포 상태 확인

```bash
kubectl get pods
kubectl get svc
kubectl get ingress
kubectl get pvc
```

---

## 개별 리소스 배포

전체 배포 대신 리소스를 나누어 적용하려면 아래 순서로 배포할 수 있습니다.

```bash
# ConfigMap / Secret
kubectl apply -f k8s/configs/mysql-config.yaml
kubectl apply -f k8s/configs/prometheus-config.yaml
kubectl apply -f k8s/configs/grafana-config.yaml
kubectl apply -f k8s/configs/mysql-secret.yaml
kubectl apply -f k8s/configs/spring-secret.yaml

# Application
kubectl apply -f k8s/mysql.yaml
kubectl apply -f k8s/spring.yaml
kubectl apply -f k8s/react.yaml

# Monitoring
kubectl apply -f k8s/monitoring/prometheus.yaml
kubectl apply -f k8s/monitoring/grafana.yaml

# Ingress
kubectl apply -f k8s/nginx/react-nginx.yaml
kubectl apply -f k8s/nginx/spring-nginx.yaml
kubectl apply -f k8s/nginx/prometheus-nginx.yaml
kubectl apply -f k8s/nginx/grafana-nginx.yaml
kubectl apply -f k8s/nginx/mysql-nginx.yaml
```

---

## 서비스 포트

| 서비스         |   Kubernetes Service |          포트 | 설명        |
| ----------- | -------------------: | ----------: | --------- |
| React       |      `react-service` |        3000 | 프론트엔드     |
| Spring Boot |     `spring-service` |        9090 | 백엔드 API   |
| MySQL       |      `mysql-service` |        3306 | 데이터베이스    |
| Prometheus  | `prometheus-service` | 9091 → 9090 | 메트릭 수집    |
| Grafana     |    `grafana-service` | 3033 → 3000 | 모니터링 대시보드 |

---

## 라우팅 경로

| 경로            | 대상 서비스                   |
| ------------- | ------------------------ |
| `/`           | React                    |
| `/api`        | Spring Boot              |
| `/swagger-ui` | Spring Boot Swagger UI   |
| `/v3`         | Spring Boot OpenAPI Docs |
| `/v2`         | Spring Boot API Docs     |
| `/prometheus` | Prometheus               |
| `/grafana`    | Grafana                  |


단순 실행 스크립트가 아니라 프론트엔드, 백엔드, 데이터베이스, 모니터링, Ingress를 하나의 Kubernetes 환경에서 배포하기 위한 구성 요소를 분리해 관리하는 것을 목표로 합니다.
