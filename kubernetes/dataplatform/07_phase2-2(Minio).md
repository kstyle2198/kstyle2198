# MinIO(AIStor) 구축 실습 정리

## 1. 실습 목표

`kind-k-cluster` 기반 데이터 플랫폼에서 Object Storage 역할을 담당할
MinIO AIStor를 설치하고, Kubernetes 내부 서비스 및 S3 API 접근을
검증한다.

이번 실습의 범위는 MinIO 기본 구축과 S3 연결 확인까지다.
Spark·Iceberg·Lakekeeper·Trino 연동은 후속 단계에서 진행한다.

## 2. 구축 환경

  항목                     구성
  ------------------------ --------------------------------------------------
  Kubernetes               kind `kind-k-cluster`
  MinIO 배포 방식          AIStor Operator + AIStor Object Store Helm Chart
  Operator Namespace       `aistor`
  Object Store Namespace   `platform-storage`
  Operator Chart           `minio/aistor-operator` 6.3.1
  Object Store Chart       `minio/aistor-objectstore` 1.2.0
  StorageClass             `standard` (`rancher.io/local-path`)
  Object Store 이름        `minio-lab`
  Pool                     `pool-0`
  서버 수                  1
  서버당 볼륨              1
  PVC 요청 용량            10Gi
  S3 Service               `minio` (ClusterIP, 443/TCP)
  Console Service          `minio-lab-console` (ClusterIP, 9443/TCP)
  테스트 Bucket            `usage-data`

> AIStor Free 사용 조건은 라이선스 약관을 따라야 한다. 이번 실습은 개인
> 개발·테스트 환경을 전제로 하며, 상업적·운영 환경에 적용하기 전에는
> 최신 라이선스 조건을 다시 확인한다.

## 3. 기존 스토리지 보호

`platform-storage` Namespace에는 MinIO 설치 전부터 사용하던 PVC가
있었다.

  PVC                            용량 용도/상태
  ---------------------------- ------ ---------------------------
  `pvc-test`                      1Gi 기존 테스트 PVC, 유지
  `data0-minio-lab-pool-0-0`     10Gi MinIO 전용 PVC, 신규 생성

기존 `pvc-test`와 Pod는 삭제하거나 변경하지 않았다. MinIO는 별도 PVC를
사용한다.

`standard` StorageClass의 reclaimPolicy는 `Delete`이므로 PVC 삭제 시
연결된 PV 데이터가 삭제될 수 있다. MinIO PVC에는 `pvcProtection: true`를
설정했다. PVC나 Namespace를 임의로 삭제하지 않는다.

## 4. AIStor 라이선스 Secret 생성

라이선스 JWT를 Helm values에 직접 기록하지 않고 `aistor` Namespace의
Kubernetes Secret으로 저장했다.

``` bash
kubectl create namespace aistor

umask 077
LICENSE_FILE=$(mktemp)
trap 'rm -f "$LICENSE_FILE"' EXIT

read -rsp "AIStor License JWT: " MINIO_LICENSE
echo
printf '%s' "$MINIO_LICENSE" > "$LICENSE_FILE"
unset MINIO_LICENSE

kubectl create secret generic minio-license \
  -n aistor \
  --from-file=minio.license="$LICENSE_FILE"

kubectl get secret minio-license -n aistor
```

확인 결과: - Secret: `minio-license` - Namespace: `aistor` - Type:
`Opaque` - Data 항목: 1개 - Secret key: `minio.license`

JWT 값은 터미널 출력이나 채팅 공유 대상이 아니다.

## 5. AIStor Operator 설치

Helm 저장소를 등록하고 차트를 확인했다.

``` bash
helm repo add minio https://helm.min.io/
helm repo update minio
helm search repo minio
```

설치:

``` bash
helm install aistor minio/aistor-operator \
  --version 6.3.1 \
  --namespace aistor
```

설치 확인:

``` bash
helm list -n aistor
kubectl get pods -n aistor
kubectl get all -n aistor
```

확인된 상태:

  Pod                             READY STATUS
  ----------------------------- ------- ---------
  `adminjob-operator-...`           1/1 Running
  `object-store-operator-...`       1/1 Running
  `object-store-webhook-...`        1/1 Running

Helm Release 상태는 `deployed`였다.

## 6. Object Store 인증 Secret 생성

Object Store의 Root 계정은 별도 Kubernetes Secret으로 관리했다. 계정
정보는 로컬 파일 `~/.aistor-credentials`에 권한 600으로 저장했다.

``` bash
umask 077

ROOT_USER="aistoradmin$(openssl rand -hex 4)"
ROOT_PASSWORD="$(openssl rand -hex 24)"
CONFIG_FILE=$(mktemp)

printf 'export MINIO_ROOT_USER=%s\nexport MINIO_ROOT_PASSWORD=%s\n' \
  "$ROOT_USER" "$ROOT_PASSWORD" > "$CONFIG_FILE"

cat > "$HOME/.aistor-credentials" <<EOF
MINIO_ROOT_USER=$ROOT_USER
MINIO_ROOT_PASSWORD=$ROOT_PASSWORD
EOF
chmod 600 "$HOME/.aistor-credentials"

kubectl create secret generic myminio-env-configuration \
  -n platform-storage \
  --from-file=config.env="$CONFIG_FILE" \
  --dry-run=client -o yaml | kubectl apply -f -

rm -f "$CONFIG_FILE"

kubectl get secret myminio-env-configuration -n platform-storage
```

Secret에는 `config.env` 키가 포함된다. Root 계정 정보는 채팅이나 로그에
노출하지 않는다.

## 7. Object Store Helm values

파일 위치:

`~/data-platform/k8s/minio/objectstore-values.yaml`

내용:

``` yaml
secrets:
  name: myminio-env-configuration
  existingSecret: true
  disableRoot: false

objectStore:
  name: minio-lab

  pools:
    - name: pool-0
      servers: 1
      volumesPerServer: 1
      size: 10Gi
      storageClassName: standard

  services:
    console:
      serviceType: ClusterIP
    minio:
      serviceType: ClusterIP

  pvcProtection: true
```

주요 설정 의미:

-   `existingSecret: true`: 기존 Kubernetes Secret을 Object Store 인증
    환경변수로 사용한다.
-   `servers: 1`: 단일 서버 구성이다.
-   `volumesPerServer: 1`: 서버당 볼륨 하나를 사용한다.
-   `size: 10Gi`: MinIO PVC 요청 용량이다.
-   `storageClassName: standard`: 기존 local-path StorageClass를
    사용한다.
-   `serviceType: ClusterIP`: 외부 NodePort를 열지 않고 포트 포워딩으로
    접근한다.
-   `pvcProtection: true`: PVC 삭제 방지 finalizer를 적용한다.

템플릿 검증:

``` bash
helm template minio-lab minio/aistor-objectstore \
  --version 1.2.0 \
  --namespace platform-storage \
  -f ~/data-platform/k8s/minio/objectstore-values.yaml \
  > /tmp/minio-rendered.yaml
```

설치:

``` bash
helm install minio-lab minio/aistor-objectstore \
  --version 1.2.0 \
  --namespace platform-storage \
  -f ~/data-platform/k8s/minio/objectstore-values.yaml \
  --wait \
  --timeout 5m
```

## 8. Object Store 설치 결과

확인 명령:

``` bash
kubectl get pods -n platform-storage
kubectl get pvc -n platform-storage
kubectl get svc -n platform-storage
```

실제 확인 결과:

### Pod

  Pod                      READY STATUS      RESTARTS
  ---------------------- ------- --------- ----------
  `minio-lab-pool-0-0`       2/2 Running            0
  `pvc-test-pod`             1/1 Running            2

### PVC

  PVC                          STATUS     용량 StorageClass
  ---------------------------- -------- ------ --------------
  `data0-minio-lab-pool-0-0`   Bound      10Gi standard
  `pvc-test`                   Bound       1Gi standard

### Service

  Service               Type                   Cluster IP                Port
  --------------------- ---------------------- ----------------- ------------
  `minio`               ClusterIP              `10.96.207.114`            443
  `minio-lab-console`   ClusterIP              `10.96.61.49`             9443
  `minio-lab-hl`        ClusterIP (Headless)   None                9000, 4444

MinIO Pod는 `2/2 Running`, 전용 PVC는 `Bound` 상태였다. 기존
`pvc-test`도 그대로 유지됐다.

## 9. Console 접속

Console 포트 포워딩:

``` bash
kubectl port-forward \
  -n platform-storage \
  svc/minio-lab-console \
  9443:9443
```

브라우저 주소:

`https://localhost:9443`

로그인 정보는 `~/.aistor-credentials` 파일에서 확인한다.

-   Username: `MINIO_ROOT_USER`
-   Password: `MINIO_ROOT_PASSWORD`

Console 로그인 성공을 확인했다.

## 10. S3 API Health Check

S3 API 포트 포워딩:

``` bash
kubectl port-forward \
  -n platform-storage \
  svc/minio \
  9000:443
```

다른 터미널에서 Health Check:

``` bash
curl -k -i https://localhost:9000/minio/health/live
```

확인 결과:

``` text
HTTP/1.1 200 OK
Server: MinIO AIStor
```

S3 API가 정상 응답하는 것을 확인했다.

## 11. MinIO Client 설치 및 연결

시스템 아키텍처는 `x86_64`였다. 기존 `mc` 명령은 GNU Midnight
Commander이므로 충돌을 피하기 위해 MinIO Client를 별도 경로에 설치했다.

``` bash
mkdir -p ~/aistor-binaries

curl -fL \
  https://dl.min.io/aistor/mc/release/linux-amd64/mc \
  -o ~/aistor-binaries/mc

chmod +x ~/aistor-binaries/mc

~/aistor-binaries/mc --version
```

확인된 버전:

``` text
mc version RELEASE.2026-09-19T15-24-59Z
Runtime: go1.26.6 linux/amd64
MinIO Enterprise License
```

Alias 등록:

``` bash
source ~/.aistor-credentials

~/aistor-binaries/mc --insecure alias set \
  local \
  https://localhost:9000 \
  "$MINIO_ROOT_USER" \
  "$MINIO_ROOT_PASSWORD"

unset MINIO_ROOT_USER MINIO_ROOT_PASSWORD
```

서버 상태 확인:

``` bash
~/aistor-binaries/mc --insecure admin info local
```

확인 결과: - MinIO Cluster: Online - Edition: AIStor - Servers: 1 -
Drives: 1/1 Online - Pool: 1 - Object 수: 0 (Bucket 생성 전 상태)

## 12. TLS 인증서 관련 주의사항

MinIO 인증서에는 Kubernetes 서비스 DNS 이름이 등록되어 있었다. 예를 들어
`minio.platform-storage.svc.cluster.local`은 포함되지만 `localhost`는
포함되지 않았다.

따라서 로컬 포트 포워딩 주소 `https://localhost:9000`을 사용할 때 인증서
호스트 이름 검증 오류가 발생했다.

실습 환경에서는 다음과 같이 `--insecure` 옵션을 사용했다.

``` bash
~/aistor-binaries/mc --insecure ...
```

`curl`에서는 `-k` 옵션을 사용했다.

이는 TLS 암호화 자체를 끄는 옵션이 아니라 인증서 검증을 생략하는
방식이다. 운영 환경에서는 신뢰할 수 있는 인증서와 올바른 DNS 이름을
사용해야 한다.

## 13. Bucket 생성

다음 명령으로 테스트 Bucket을 생성했다.

``` bash
~/aistor-binaries/mc --insecure mb local/usage-data
~/aistor-binaries/mc --insecure ls local
```

확인 결과:

``` text
Bucket created successfully `local/usage-data`.
[2026-12-20 17:55:51 KST]     0B usage-data/
```

Bucket `usage-data` 생성 성공을 확인했다.

### 파일 업로드/다운로드 검증 상태

테스트 파일 생성 및 업로드 명령은 안내했으나, 업로드 성공 결과는 아직
확인되지 않았다. 따라서 이 실습 기록에서는 파일 업로드·다운로드를 완료된
것으로 간주하지 않는다.

후속 검증 명령:

``` bash
mkdir -p ~/minio-test

cat > ~/minio-test/usage-events.json <<'EOF'
{"event_id":1,"device":"excavator-001","usage_hours":125.5}
{"event_id":2,"device":"excavator-002","usage_hours":87.2}
{"event_id":3,"device":"excavator-003","usage_hours":210.0}
EOF

# 업로드
~/aistor-binaries/mc --insecure cp \
  ~/minio-test/usage-events.json \
  local/usage-data/

# 업로드 객체 확인
~/aistor-binaries/mc --insecure ls local/usage-data

# 다운로드
~/aistor-binaries/mc --insecure cp \
  local/usage-data/usage-events.json \
  ~/minio-test/downloaded-usage-events.json

# 원본과 다운로드 파일 비교
cmp ~/minio-test/usage-events.json \
    ~/minio-test/downloaded-usage-events.json
```

`cmp`가 아무것도 출력하지 않고 종료 코드 0을 반환하면 두 파일의 내용이
동일하다.

## 14. 용량 표시 관련 주의사항

`mc admin info local` 출력에는 다음과 같이 표시됐다.

-   Used: 20GiB / 956GiB
-   Free: 936GiB

하지만 Kubernetes PVC 요청 용량은 10GiB다.

`local-path` StorageClass에서 PVC 요청 용량이 실제 파일시스템 쓰기
쿼터로 강제되는 것은 아닐 수 있다. 따라서 `mc admin info`에 표시된
956GiB를 MinIO가 사용할 수 있는 보장 용량으로 해석하면 안 된다.

이번 실습에서는 PVC 요청 용량 10GiB를 기준으로 관리한다.

## 15. 현재 완료 상태와 미완료 항목

  항목                           상태
  ------------------------------ ------------------
  AIStor 라이선스 Secret         완료
  AIStor Operator 설치           완료
  Object Store 설치              완료
  MinIO Pod 및 PVC 확인          완료
  기존 PVC 보존 확인             완료
  Console 접속 및 로그인         완료
  S3 API Health Check            완료
  MinIO Client 설치              완료
  MinIO Alias 및 서버 연결       완료
  `usage-data` Bucket 생성       완료
  파일 업로드·다운로드 및 비교   실행 결과 미확인

## 16. 데이터 플랫폼 전체 구조에서 MinIO의 역할

MinIO는 데이터 플랫폼의 Object Storage 역할을 담당한다.

  구성 요소    역할
  ------------ ----------------------------------------------------
  Kafka        이벤트 스트리밍
  Spark        데이터 처리 및 ETL
  Iceberg      테이블 포맷, 스냅샷 및 테이블 메타데이터 구조
  MinIO        Parquet 데이터 파일과 Iceberg 메타데이터 파일 저장
  Lakekeeper   Iceberg REST Catalog
  Trino        Iceberg 테이블 SQL 조회
  Dagster      데이터 파이프라인 오케스트레이션

MinIO 자체가 Iceberg Catalog나 테이블 관리 엔진 역할을 하는 것은 아니다.
Spark와 Iceberg가 생성·관리하는 파일을 저장하고, Lakekeeper가 Catalog
역할을 수행하는 구조다.

### 권장 후속 구축 순서

1.  Spark 설치 및 MinIO S3 연결
2.  Lakekeeper 설치 및 PostgreSQL 연동
3.  Spark에서 Iceberg 테이블 생성 및 데이터 적재
4.  Trino에서 Iceberg Catalog 연결 및 SQL 조회
5.  Kafka → Spark → Iceberg/MinIO → Trino 통합 파이프라인 구성

## 17. 운영상 주의사항

-   현재 MinIO는 단일 서버·단일 볼륨이므로 고가용성 구성이 아니다.
-   kind 및 local-path 기반 실습 환경은 운영용 분산 스토리지와 동일하지
    않다.
-   Spark/Trino 등 서비스별 전용 Access Key와 최소 권한 정책을 사용하는
    것을 권장한다.
-   Root 계정을 애플리케이션 설정에 직접 사용하지 않는다.
-   운영 환경에서는 TLS 인증서 검증을 활성화한다.
-   PVC 삭제 및 Namespace 삭제는 데이터 손실 가능성을 검토한 뒤
    수행한다.
-   AIStor Free의 사용 범위와 용량 제한은 실제 적용 전에 최신 라이선스
    약관으로 재확인한다.

------------------------------------------------------------------------

**실습 결론:** AIStor Operator와 단일 노드 Object Store 구축, 영속 볼륨
연결, Console 로그인, S3 API Health Check, MinIO Client 연결 및 Bucket
생성까지 확인했다. 다음 단계는 MinIO 기능을 더 확장하는 것보다 Spark에서
MinIO를 S3 저장소로 사용하는 연동 실습이다.
