# Spark on Kubernetes 연동 테스트 정리

-   작업 일자: 2026-12-25
-   프로젝트 경로: `~/data-platform`
-   Kubernetes Context: `kind-k-cluster`
-   Namespace: `platform-processing`
-   Spark 버전: `3.5.7`

## 1. 테스트 목적

Kubernetes 환경에서 Spark 애플리케이션을 실행하고 다음 항목을 검증했다.

1.  Harbor에 저장된 Spark 커스텀 이미지를 Kubernetes 노드에서 Pull
2.  Spark Driver가 Kubernetes API를 사용해 애플리케이션 리소스 생성
3.  Executor Pod 2개 생성 및 분산 배치
4.  Spark Pi 예제 애플리케이션 정상 종료

이번 단계에서는 MinIO 및 Iceberg 연동은 수행하지 않았다.

## 2. 테스트 환경

  항목                구성
  ------------------- -------------------------------------------------
  Kubernetes          kind, Kubernetes v1.34.0
  Cluster Context     `kind-k-cluster`
  Worker 노드         `k-cluster-worker`, `k-cluster-worker2`
  Namespace           `platform-processing`
  Spark               3.5.7
  Scala               2.12.18
  Java                OpenJDK 17.0.16
  컨테이너 이미지     `172.26.188.189:8080/data-platform/spark:3.5.7`
  Registry            Harbor
  Image Pull Secret   `harbor-pull-secret`

### 2.1 Spark 이미지 구성

Dockerfile: `k8s/spark/Dockerfile`

``` dockerfile
FROM apache/spark:3.5.7-java17-python3

USER root

# Hadoop S3A 및 AWS SDK 라이브러리 추가
COPY --chown=spark:spark jars/hadoop-aws-3.3.4.jar /opt/spark/jars/
COPY --chown=spark:spark jars/aws-java-sdk-bundle-1.12.262.jar /opt/spark/jars/

# Spark 실행 경로 등록
ENV SPARK_HOME=/opt/spark
ENV PATH="${SPARK_HOME}/bin:${PATH}"

USER spark
```

현재 이미지에 포함된 추가 라이브러리:

-   `hadoop-aws-3.3.4.jar`
-   `aws-java-sdk-bundle-1.12.262.jar`

Iceberg Runtime JAR는 아직 포함하지 않았다.

### 2.2 이미지 및 예제 확인

``` bash
docker run --rm data-platform-spark:3.5.7 \
  bash -lc '
    spark-submit --version
    ls -l /opt/spark/examples/src/main/python/pi.py
    ls -l /opt/spark/examples/jars/
  '
```

확인 결과:

-   Spark 3.5.7
-   Scala 2.12.18
-   Java 17.0.16
-   Python Pi 예제 존재
-   `spark-examples_2.12-3.5.7.jar` 존재

## 3. Harbor 접근 및 이미지 Pull

Harbor는 `platform-devops` Namespace에 설치되어 있다.

Docker Desktop과 Kubernetes 노드의 이미지 접근 경로를 구분해 사용했다.

-   Docker Desktop: WSL IP의 Harbor Port-forward 주소 사용
-   Kubernetes 노드: containerd가 접근 가능한 Harbor 주소 사용
-   Kubernetes Pod: `harbor-pull-secret`으로 Registry 인증

Harbor Port-forward:

``` bash
kubectl port-forward --address 0.0.0.0 \
  -n platform-devops svc/harbor 8080:80
```

Registry 연결 확인:

``` bash
curl -I http://localhost:8080/v2/
```

HTTP `401 Unauthorized`가 반환되었다. 이는 인증이 필요한 Registry API에
도달했다는 의미이며 연결 자체는 정상이다.

## 4. Spark Driver RBAC 구성

Spark Driver는 Kubernetes API를 사용해 Driver 관련 리소스와 Executor
Pod를 관리한다. 따라서 전용 ServiceAccount와 Namespace 범위의
Role/RoleBinding을 구성했다.

파일: `k8s/spark/spark-rbac.yaml`

``` yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: spark-driver
  namespace: platform-processing
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: spark-driver-role
  namespace: platform-processing
rules:
  - apiGroups: [""]
    resources: [pods]
    verbs: [create, get, list, watch, delete]
  - apiGroups: [""]
    resources: [services]
    verbs: [create, get, patch, delete]
  - apiGroups: [""]
    resources: [configmaps]
    verbs: [create, get, patch, delete]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: spark-driver-rolebinding
  namespace: platform-processing
subjects:
  - kind: ServiceAccount
    name: spark-driver
    namespace: platform-processing
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: spark-driver-role
```

적용:

``` bash
kubectl apply -f k8s/spark/spark-rbac.yaml
```

권한 검증:

``` bash
kubectl auth can-i create pods \
  --as=system:serviceaccount:platform-processing:spark-driver \
  -n platform-processing

kubectl auth can-i get pods \
  --as=system:serviceaccount:platform-processing:spark-driver \
  -n platform-processing

kubectl auth can-i create services \
  --as=system:serviceaccount:platform-processing:spark-driver \
  -n platform-processing

kubectl auth can-i create configmaps \
  --as=system:serviceaccount:platform-processing:spark-driver \
  -n platform-processing
```

초기 검증에서는 위 권한이 모두 `yes`였다. 실제 Spark 제출 중 Service와
ConfigMap에 대한 `PATCH` 권한이 추가로 필요하다는 오류가 확인되어 Role에
`patch`를 추가했다.

추가 검증:

``` bash
kubectl auth can-i patch services \
  --as=system:serviceaccount:platform-processing:spark-driver \
  -n platform-processing

kubectl auth can-i patch configmaps \
  --as=system:serviceaccount:platform-processing:spark-driver \
  -n platform-processing
```

두 항목 모두 `yes`로 확인했다.

> RBAC 권한은 실제 실행 오류를 근거로 보완했다. 추후 Spark 기능이나
> 버전에 따라 추가 API 권한이 필요할 수 있으므로, 오류 발생 시 필요한
> 권한만 검토해 추가한다.

## 5. Spark 제출용 임시 Pod

WSL에서 확인한 Kubernetes API 주소는 `https://127.0.0.1:34279`였다. 이
주소는 클러스터 내부 Pod에서 사용할 수 있는 주소가 아니므로, 클러스터
내부에서 Spark를 제출하도록 임시 클라이언트 Pod를 생성했다.

``` bash
kubectl run spark-submit-client \
  -n platform-processing \
  --image=172.26.188.189:8080/data-platform/spark:3.5.7 \
  --image-pull-policy=IfNotPresent \
  --overrides='{
    "spec": {
      "serviceAccountName": "spark-driver",
      "imagePullSecrets": [
        {"name": "harbor-pull-secret"}
      ]
    }
  }' \
  --command -- sleep 3600
```

Pod 상태 확인:

``` bash
kubectl get pods -n platform-processing -o wide
```

확인 결과 `spark-submit-client`가 `Running` 상태였다.

## 6. Spark Pi 실행

실행 명령:

``` bash
kubectl exec -it -n platform-processing \
  spark-submit-client -- \
  /opt/spark/bin/spark-submit \
  --master k8s://https://kubernetes.default.svc:443 \
  --deploy-mode cluster \
  --name spark-pi \
  --class org.apache.spark.examples.SparkPi \
  --conf spark.executor.instances=2 \
  --conf spark.kubernetes.namespace=platform-processing \
  --conf spark.kubernetes.container.image=172.26.188.189:8080/data-platform/spark:3.5.7 \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark-driver \
  --conf spark.kubernetes.container.image.pullSecrets=harbor-pull-secret \
  local:///opt/spark/examples/jars/spark-examples_2.12-3.5.7.jar
```

주요 설정:

  -----------------------------------------------------------------------------------------------
  설정                                                        설명
  ----------------------------------------------------------- -----------------------------------
  `--master`                                                  Kubernetes API Service 주소

  `--deploy-mode cluster`                                     Driver를 Kubernetes Pod로 실행

  `spark.executor.instances=2`                                Executor 2개 요청

  `spark.kubernetes.namespace`                                실행 Namespace

  `spark.kubernetes.container.image`                          Spark 컨테이너 이미지

  `spark.kubernetes.authenticate.driver.serviceAccountName`   Driver ServiceAccount

  `spark.kubernetes.container.image.pullSecrets`              Harbor 인증 Secret

  `local:///...`                                              컨테이너 이미지 내부의 Spark
                                                              Examples JAR
  -----------------------------------------------------------------------------------------------

## 7. 실행 결과

### 7.1 Driver

확인된 Driver Pod:

``` text
spark-pi-b96072a2ad568440-driver
```

-   Namespace: `platform-processing`
-   Node: `k-cluster-worker2`
-   ServiceAccount: `spark-driver`
-   최종 상태: `Succeeded`
-   Container exit code: `0`

### 7.2 Executor

실행 결과 조회:

``` bash
kubectl get pods -n platform-processing \
  -l spark-app-selector=spark-bf1deae17b67459893dad450d61785b6 \
  -o wide
```

확인 결과:

  --------------------------------------------------------------------------------------------------------
  구성 요소     Pod                                  Node                  상태                     재시작
  ------------- ------------------------------------ --------------------- ------------- -----------------
  Driver        `spark-pi-b96072a2ad568440-driver`   `k-cluster-worker2`   Completed                     0

  Executor 1    `spark-pi-47cf70a2ad56a9e9-exec-1`   `k-cluster-worker`    Completed                     0

  Executor 2    `spark-pi-47cf70a2ad56a9e9-exec-2`   `k-cluster-worker2`   Completed                     0
  --------------------------------------------------------------------------------------------------------

Driver 1개와 Executor 2개가 생성되었으며, Executor는 서로 다른 Worker
노드에 배치되었다.

`Completed`는 작업이 정상 종료된 상태다. Pod가 `Running` 상태로 계속
유지되지 않는 것은 배치형 Spark 작업의 정상적인 동작이다.

### 7.3 최종 검증 결과

  검증 항목                      결과
  ------------------------------ ------
  Spark 이미지 실행              성공
  Harbor 이미지 Pull             성공
  Driver RBAC                    성공
  Driver Pod 생성 및 실행        성공
  Executor 2개 생성              성공
  Worker 노드 간 Executor 배치   확인
  Driver/Executor 정상 종료      확인
  Driver 종료 코드 0             확인

Spark Pi 로그에서 계산 결과 문자열(`Pi is roughly ...`)을 별도로 확인한
출력은 이 문서 작성 시점에 확보되지 않았다. 따라서 애플리케이션의 정상
종료 및 Executor 생성은 확인했지만, 계산 결과 값 자체는 별도 로그 확인
대상으로 남긴다.

로그 확인 명령:

``` bash
kubectl logs -n platform-processing \
  spark-pi-b96072a2ad568440-driver
```

## 8. 현재 한계 및 다음 단계

이번 테스트는 Spark가 Kubernetes에서 실행되는 기본 구조를 검증한 단계다.

아직 다음 항목은 검증하지 않았다.

-   Spark에서 MinIO로 S3A 쓰기/읽기
-   MinIO 인증정보의 Kubernetes Secret 연동
-   Iceberg Catalog 구성
-   Iceberg Runtime JAR 추가 및 테이블 읽기/쓰기
-   Spark Structured Streaming 연동

현재 Spark 이미지에는 Hadoop S3A 관련 JAR가 포함되어 있지만 Iceberg
Runtime JAR는 없다.

### 다음 단계: Spark + MinIO 연동

권장 진행 순서:

1.  `platform-storage` Namespace의 MinIO Service와 ObjectStore 상태 확인
2.  Spark Pod에서 접근할 MinIO Endpoint 확인
3.  MinIO Access Key/Secret Key를 Kubernetes Secret으로 안전하게 연결
4.  Spark Hadoop 설정에 S3A Endpoint, Path-style access, SSL 설정 적용
5.  Spark 작업으로 테스트 데이터를 Parquet 형식으로 MinIO에 저장
6.  MinIO 객체 목록 및 Spark 재읽기로 저장 결과 검증

MinIO 연동이 완료된 후 Spark 버전 및 Scala 버전에 맞는 Iceberg Runtime
JAR를 추가하고 Iceberg Catalog 연동을 진행한다.

## 9. 테스트 리소스 정리 시 주의사항

현재 테스트용 리소스는 다음과 같다.

-   `spark-submit-client` 임시 Pod
-   Spark Pi Driver 및 Executor Pod
-   Spark가 생성한 Driver Service 및 ConfigMap(존재 여부는 조회 필요)

리소스 확인:

``` bash
kubectl get pods,svc,configmaps -n platform-processing
```

임시 제출용 Pod를 더 이상 사용하지 않을 때만 삭제한다.

``` bash
kubectl delete pod spark-submit-client \
  -n platform-processing
```

Spark Pi Pod는 디버깅과 로그 확인이 끝난 뒤 정리한다. Namespace 전체
삭제는 수행하지 않는다.

------------------------------------------------------------------------

**요약:** Harbor 이미지와 전용 RBAC를 사용해 Spark 3.5.7 애플리케이션을
kind Kubernetes 클러스터에서 실행했다. Driver 1개와 Executor 2개가
정상적으로 생성·종료되었고, Executor가 두 Worker 노드에 분산 배치되는
것을 확인했다. 다음 단계는 Spark와 MinIO 간 S3A 데이터 입출력 검증이다.
