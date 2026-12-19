# PostgreSQL 실습 정리

## 1. 실습 목표

Kubernetes `kind` 클러스터에 PostgreSQL을 StatefulSet으로 배포하고, 영구
스토리지를 연결한 뒤 플랫폼 서비스별 데이터베이스와 계정을 분리한다.

이번 실습에서 구성한 서비스별 데이터베이스는 다음과 같다.

  서비스       데이터베이스   사용자
  ------------ -------------- -------------------
  공통 관리    `platform`     `platform_admin`
  Keycloak     `keycloak`     `keycloak_user`
  Lakekeeper   `lakekeeper`   `lakekeeper_user`
  Dagster      `dagster`      `dagster_user`

## 2. 배포 환경 및 구성

-   Kubernetes: kind 클러스터 `k-cluster`
-   Namespace: `platform-system`
-   PostgreSQL 이미지: `postgres:17-alpine`
-   실제 확인된 PostgreSQL 버전: `17.12`
-   배포 방식: StatefulSet, replicas 1
-   Service: Headless Service (`clusterIP: None`)
-   데이터 저장소: `standard` StorageClass (`local-path`)
-   PVC 요청 용량: 5Gi
-   접근 포트: TCP 5432

### 리소스 구조

``` text
platform-system
├── Service: postgres
│   └── Headless Service, port 5432
├── StatefulSet: postgres
│   └── Pod: postgres-0
│       └── PostgreSQL 17.12
└── PVC: postgres-data-postgres-0 (5Gi)
    └── PV: pvc-288be4c2-30d2-4f7f-bee4-29769059be0c
```

Pod는 실습 당시 `k-cluster-worker2` 노드에 배치되었다.

## 3. Kubernetes Secret 생성

PostgreSQL 관리자 비밀번호를 YAML에 직접 기록하지 않고 Kubernetes
Secret으로 생성했다.

``` bash
read -s -p "PostgreSQL Password: " POSTGRES_PASSWORD
echo

kubectl create secret generic postgres-credentials \
  --namespace platform-system \
  --from-literal=POSTGRES_PASSWORD="$POSTGRES_PASSWORD"

unset POSTGRES_PASSWORD
```

생성 확인:

``` bash
kubectl get secret postgres-credentials -n platform-system
```

확인 결과 Secret `postgres-credentials`가 생성되었으며 데이터 항목은
1개였다.

> Kubernetes Secret은 값이 Base64로 표현된다는 이유만으로 암호화가
> 보장되는 것은 아니다. 운영 환경에서는 API 서버의 Encryption at Rest,
> 접근 제어, 외부 Secret Manager 등을 함께 검토해야 한다.

## 4. PostgreSQL StatefulSet 배포

파일 경로:

``` text
infrastructure/postgresql/postgres.yaml
```

배포 매니페스트:

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: platform-system
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: platform-system
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:17-alpine
          ports:
            - name: postgres
              containerPort: 5432
          env:
            - name: POSTGRES_USER
              value: platform_admin
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-credentials
                  key: POSTGRES_PASSWORD
            - name: POSTGRES_DB
              value: platform
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command:
                - sh
                - -c
                - pg_isready -U platform_admin -d platform
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            exec:
              command:
                - sh
                - -c
                - pg_isready -U platform_admin -d platform
            initialDelaySeconds: 30
            periodSeconds: 10
  volumeClaimTemplates:
    - metadata:
        name: postgres-data
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: standard
        resources:
          requests:
            storage: 5Gi
```

적용:

``` bash
cd ~/data-platform
kubectl apply -f infrastructure/postgresql/postgres.yaml
```

### 주요 설정 설명

  설정                     의미
  ------------------------ ----------------------------------------------
  StatefulSet              안정적인 Pod 이름과 스토리지 연결을 제공
  `replicas: 1`            PostgreSQL Pod 한 개 운영
  Headless Service         StatefulSet Pod의 안정적인 DNS identity 제공
  `volumeClaimTemplates`   Pod별 PVC를 자동 생성
  `ReadWriteOnce`          한 노드에서 읽기/쓰기 마운트
  `PGDATA`                 실제 PostgreSQL 데이터 디렉터리
  `readinessProbe`         접속 요청을 받을 준비가 되었는지 확인
  `livenessProbe`          PostgreSQL 프로세스의 정상 동작 여부 확인

`postgres-0`의 DNS 이름은 클러스터 내부에서 다음과 같이 사용할 수 있다.

``` text
postgres-0.postgres.platform-system.svc.cluster.local
```

Service 이름 `postgres`를 통한 접속 주소는 다음과 같다.

``` text
postgres.platform-system.svc.cluster.local:5432
```

## 5. 배포 상태 검증

실행 명령:

``` bash
kubectl get statefulset -n platform-system
kubectl get pods -n platform-system -o wide
kubectl get svc -n platform-system
kubectl get pvc -n platform-system
kubectl get pv
```

실습 당시 확인한 핵심 결과:

  리소스        이름                                         결과
  ------------- -------------------------------------------- ------------------------------------
  StatefulSet   `postgres`                                   `1/1 Ready`
  Pod           `postgres-0`                                 `Running`, `1/1 Ready`, 재시작 0회
  Service       `postgres`                                   Headless, 5432/TCP
  PVC           `postgres-data-postgres-0`                   `Bound`, 5Gi
  PV            `pvc-288be4c2-30d2-4f7f-bee4-29769059be0c`   `Bound`, 5Gi

Pod는 확인 당시 `k-cluster-worker2`에 배치되었고 Pod IP는
`10.0.1.167`이었다.

기존 스토리지 실습용 PVC `platform-storage/pvc-test` 및 해당 PV도 그대로
유지되었다.

## 6. PostgreSQL 접속 및 초기 데이터베이스 확인

Pod 내부에서 PostgreSQL에 접속:

``` bash
kubectl exec -it postgres-0 -n platform-system -- \
  psql -U platform_admin -d platform
```

버전 확인:

``` sql
SELECT version();
```

실습 결과:

``` text
PostgreSQL 17.12 on x86_64-pc-linux-musl
```

접속 정보 확인:

``` sql
\conninfo
```

실습 결과 관리자 계정 `platform_admin`으로 `platform` 데이터베이스에
접속한 것을 확인했다.

데이터베이스 목록 확인:

``` sql
\l
```

초기에는 다음 데이터베이스가 존재했다.

-   `platform`
-   `postgres`
-   `template0`
-   `template1`

psql 종료:

``` sql
\q
```

## 7. 서비스별 사용자(Role) 생성

관리자 계정으로 접속한 상태에서 서비스별 로그인 계정을 생성했다.

``` sql
CREATE ROLE keycloak_user LOGIN;
CREATE ROLE lakekeeper_user LOGIN;
CREATE ROLE dagster_user LOGIN;
```

각 계정의 비밀번호는 psql의 `\password` 명령으로 설정했다.

``` sql
\password keycloak_user
\password lakekeeper_user
\password dagster_user
```

`\password` 명령은 비밀번호를 SQL 문장에 직접 입력하지 않고 대화형으로
설정할 수 있게 한다.

계정 확인:

``` sql
\du
```

실습 결과:

  Role                권한
  ------------------- --------------------------------------
  `keycloak_user`     일반 로그인
  `lakekeeper_user`   일반 로그인
  `dagster_user`      일반 로그인
  `platform_admin`    Superuser, Create role, Create DB 등

서비스별 계정에는 슈퍼유저 권한을 부여하지 않았다.

## 8. 서비스별 데이터베이스 생성

각 데이터베이스의 소유자를 해당 서비스 계정으로 지정했다.

``` sql
CREATE DATABASE keycloak
    OWNER keycloak_user
    ENCODING 'UTF8';

CREATE DATABASE lakekeeper
    OWNER lakekeeper_user
    ENCODING 'UTF8';

CREATE DATABASE dagster
    OWNER dagster_user
    ENCODING 'UTF8';
```

생성 결과 확인:

``` sql
\l
```

실습 결과:

  데이터베이스   Owner               Encoding
  -------------- ------------------- ----------
  `platform`     `platform_admin`    UTF8
  `keycloak`     `keycloak_user`     UTF8
  `lakekeeper`   `lakekeeper_user`   UTF8
  `dagster`      `dagster_user`      UTF8

데이터베이스 소유자는 해당 데이터베이스의 스키마와 객체를 관리할 수
있다. 서비스별 데이터베이스와 계정을 분리하면 서비스 간 데이터 및 권한
경계를 명확하게 유지할 수 있다.

## 9. 서비스 계정 TCP 접속 검증

단순히 Pod 내부 Unix Domain Socket으로 접속하는 것이 아니라, Kubernetes
Service `postgres`를 통해 TCP 접속을 테스트했다.

### Keycloak

``` bash
kubectl exec -it postgres-0 -n platform-system -- \
  psql -h postgres -p 5432 -U keycloak_user -d keycloak -W
```

``` sql
SELECT current_user, current_database();
```

확인 결과:

``` text
 current_user  | current_database
---------------+-----------------
 keycloak_user | keycloak
```

### Lakekeeper

``` bash
kubectl exec -it postgres-0 -n platform-system -- \
  psql -h postgres -p 5432 -U lakekeeper_user -d lakekeeper -W
```

``` sql
SELECT current_user, current_database();
```

확인 결과:

``` text
 current_user   | current_database
----------------+-----------------
 lakekeeper_user | lakekeeper
```

### Dagster

``` bash
kubectl exec -it postgres-0 -n platform-system -- \
  psql -h postgres -p 5432 -U dagster_user -d dagster -W
```

``` sql
SELECT current_user, current_database();
```

확인 결과:

``` text
 current_user | current_database
--------------+-----------------
 dagster_user | dagster
```

세 서비스 계정 모두 비밀번호 인증과 TCP 접속에 성공했다.

## 10. 최종 구성 요약

``` text
Kubernetes kind cluster: k-cluster
└── Namespace: platform-system
    ├── Service: postgres (5432/TCP)
    ├── StatefulSet: postgres (1 replica)
    │   └── Pod: postgres-0
    │       └── PostgreSQL 17.12
    ├── Secret: postgres-credentials
    └── PVC: postgres-data-postgres-0 (5Gi)
        └── PV: 5Gi
```

PostgreSQL 데이터베이스 구성:

``` text
PostgreSQL
├── platform
│   └── platform_admin
├── keycloak
│   └── keycloak_user
├── lakekeeper
│   └── lakekeeper_user
└── dagster
    └── dagster_user
```

## 11. 운영 및 실습 시 주의사항

### 11.1 PostgreSQL 환경 변수는 최초 초기화에 적용

공식 PostgreSQL 이미지의 `POSTGRES_USER`, `POSTGRES_PASSWORD`,
`POSTGRES_DB` 환경 변수는 데이터 디렉터리가 비어 있을 때 최초 초기화
과정에서 사용된다.

이미 초기화된 PVC를 재사용하는 경우 Kubernetes Secret의 비밀번호만
변경해도 PostgreSQL 내부 계정 비밀번호가 자동으로 변경되지 않는다. 실제
DB 비밀번호 변경은 SQL의 `ALTER ROLE` 또는 `\password`로 수행해야 한다.

### 11.2 local-path 스토리지의 한계

현재 StorageClass `standard`는 `rancher.io/local-path` 기반이다.

-   데이터는 특정 kind 노드의 로컬 스토리지에 저장된다.
-   동일 노드에서 Pod가 재시작되는 경우 PVC를 통해 데이터를 다시 사용할
    수 있다.
-   노드 또는 해당 로컬 스토리지에 장애가 발생하면 데이터 접근이
    불가능해질 수 있다.
-   운영용 고가용성 공유 스토리지나 원격 스토리지와 동일한 보호 수준을
    제공하지 않는다.

### 11.3 PVC 및 PV 삭제 주의

현재 PV의 Reclaim Policy는 `Delete`다.

PVC를 삭제하면 연결된 PV와 실제 데이터가 삭제될 수 있으므로, 데이터
보존이 필요한 경우 PVC/PV 삭제 전에 반드시 백업과 영향 범위를 확인해야
한다.

StatefulSet을 삭제하는 것과 PVC를 삭제하는 것은 서로 다른 작업이다. 실습
데이터가 필요하다면 PVC를 유지해야 한다.

### 11.4 현재 구성은 실습용 단일 인스턴스

현재 PostgreSQL은 단일 Pod 구성이다.

-   PostgreSQL HA/Replication 미구성
-   자동 백업 및 복구 절차 미구성
-   운영용 스토리지 미구성
-   리소스 요청/제한은 현재 실습 환경을 고려한 값

운영 환경으로 전환할 때는 백업/복구, 장애 조치, 모니터링, 스토리지
안정성, Secret 관리 등을 추가 검토해야 한다.

## 12. 실습 완료 항목 및 후속 작업

### 완료

-   [x] `platform-system` Namespace에 PostgreSQL StatefulSet 배포
-   [x] Kubernetes Secret을 통한 관리자 비밀번호 주입
-   [x] Headless Service 생성
-   [x] PVC/PV 동적 프로비저닝 및 Bound 확인
-   [x] PostgreSQL 17.12 접속 및 버전 확인
-   [x] 서비스별 로그인 Role 생성
-   [x] 서비스별 Database 생성 및 Owner 지정
-   [x] Keycloak 계정 TCP 인증 확인
-   [x] Lakekeeper 계정 TCP 인증 확인
-   [x] Dagster 계정 TCP 인증 확인

### 후속 작업

-   [ ] 서비스별 DB 접속 정보를 각 서비스 Namespace의 Kubernetes
    Secret으로 생성
-   [ ] OpenLDAP 및 Keycloak 배포와 PostgreSQL 연동
-   [ ] Lakekeeper 배포와 PostgreSQL 연동
-   [ ] Dagster 배포와 PostgreSQL 연동
-   [ ] PostgreSQL 백업/복구 실습
-   [ ] PostgreSQL 및 PVC 모니터링 구성

> 서비스별 Kubernetes Secret은 이번 PostgreSQL 실습에서 생성하지 않았다.
> 실제 서비스를 배포하기 직전에 해당 서비스 Namespace에 별도로 생성할
> 예정이다.
