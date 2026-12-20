# Kafka 구축 및 실습 정리

## 1. 실습 목표

kind Kubernetes 클러스터에 Strimzi Kafka Operator를 설치하고, 단일 노드
Kafka 클러스터를 구성한 뒤 Topic 생성과 Producer/Consumer 메시지
송수신을 검증했다.

이번 실습은 데이터 플랫폼의 기본 파이프라인 구축에 필요한 Kafka 기능
확인에 초점을 둔다. Partition별 분산, Consumer Group, Offset 세부 실습
등은 후속 고급 실습으로 미룬다.

## 2. 구축 환경

  항목               구성
  ------------------ ------------------------------------------
  Kubernetes 환경    kind
  Context            `kind-k-cluster`
  Kubernetes 버전    `v1.34.0`
  노드               control-plane 1개, worker 2개
  Namespace          `platform-streaming`
  Strimzi Operator   Helm Chart `1.3.1`
  Kafka              `4.3.2`
  StorageClass       `standard` (`rancher.io/local-path`)
  Kafka 구성         단일 Combined Node (Broker + Controller)
  Listener           내부 통신 `9092`, TLS 미사용

> **주의:** 학습용 단일 노드 구성이다. Broker와 Controller가 같은
> 노드에서 실행되고 복제 계수도 1이므로 고가용성(HA)을 제공하지 않는다.
> 운영 환경에서는 다중 노드, 역할 분리, 복제 및 장애 대응 구성을 별도로
> 설계해야 한다.

## 3. Strimzi Operator 설치

``` bash
helm install strimzi \
  oci://quay.io/strimzi-helm/strimzi-kafka-operator \
  --version 1.3.1 \
  --namespace platform-streaming \
  --set watchAnyNamespace=false
```

확인 명령:

``` bash
helm list -n platform-streaming
kubectl get pods -n platform-streaming
kubectl get crds | grep kafka.strimzi.io
```

Operator가 설치되면 Kafka, KafkaNodePool, KafkaTopic 등의 Kubernetes
Custom Resource를 선언적으로 관리할 수 있다.

## 4. Kafka 클러스터 구성

파일: `~/data-platform/k8s/kafka/kafka-cluster.yaml`

``` yaml
apiVersion: kafka.strimzi.io/v1
kind: Kafka
metadata:
  name: kafka-cluster
  namespace: platform-streaming
  annotations:
    strimzi.io/node-pools: enabled
    strimzi.io/kraft: enabled
spec:
  kafka:
    version: 4.3.2
    listeners:
      - name: internal
        port: 9092
        type: internal
        tls: false
    config:
      offsets.topic.replication.factor: 1
      transaction.state.log.replication.factor: 1
      transaction.state.log.min.isr: 1
      default.replication.factor: 1
      min.insync.replicas: 1
  entityOperator:
    topicOperator: {}
    userOperator: {}

---
apiVersion: kafka.strimzi.io/v1
kind: KafkaNodePool
metadata:
  name: combined
  namespace: platform-streaming
  labels:
    strimzi.io/cluster: kafka-cluster
spec:
  replicas: 1
  roles:
    - controller
    - broker
  storage:
    type: persistent-claim
    size: 5Gi
    class: standard
    kraftMetadata: shared
    deleteClaim: false
```

주요 설정:

  설정                               의미
  ---------------------------------- ------------------------------------------------
  `strimzi.io/node-pools: enabled`   KafkaNodePool 사용
  `strimzi.io/kraft: enabled`        ZooKeeper 대신 KRaft 사용
  `version: 4.3.2`                   Kafka 버전
  `type: internal`                   Kubernetes 내부 통신용 Listener
  `tls: false`                       실습용 평문 통신
  `replicas: 1`                      Kafka 노드 1개
  `roles`                            한 노드가 Broker와 Controller 역할을 함께 수행
  `size: 5Gi`                        Kafka 데이터 PVC 용량
  `deleteClaim: false`               NodePool 삭제 시 PVC 자동 삭제 방지

복제 계수 관련 값을 1로 설정한 것은 Broker가 하나뿐인 실습 환경에 맞추기
위해서다. `deleteClaim: false`는 PVC 보호 설정이지만 PVC를 직접 삭제하는
경우까지 막아 주지는 않는다. 현재 StorageClass의 reclaimPolicy는
`Delete`이므로 PVC/PV 삭제 전 반드시 데이터 영향을 확인한다.

### 서버 측 사전 검증

``` bash
kubectl apply --dry-run=server \
  -f ~/data-platform/k8s/kafka/kafka-cluster.yaml
```

확인 결과:

``` text
kafka.kafka.strimzi.io/kafka-cluster created (server dry run)
kafkanodepool.kafka.strimzi.io/combined created (server dry run)
```

### 실제 배포 및 상태 확인

``` bash
kubectl apply -f ~/data-platform/k8s/kafka/kafka-cluster.yaml
kubectl get pods -n platform-streaming -w
```

최종적으로 다음 Pod가 정상 실행되었다.

  Pod                                   READY 상태
  ----------------------------------- ------- ---------
  `kafka-cluster-combined-0`              1/1 Running
  `kafka-cluster-entity-operator-*`       2/2 Running
  `strimzi-cluster-operator-*`            1/1 Running

Kafka Ready 및 내부 Bootstrap 주소 확인:

``` bash
kubectl get kafka kafka-cluster -n platform-streaming \
  -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}{"\n"}{.status.listeners[?(@.name=="internal")].bootstrapServers}{"\n"}'
```

실제 결과:

``` text
True
kafka-cluster-kafka-bootstrap.platform-streaming.svc:9092
```

`Ready=True`는 Strimzi가 Kafka 클러스터를 준비 완료 상태로 판단했다는
의미다. Bootstrap 주소는 Kubernetes 내부 애플리케이션이 Kafka에 접속할
때 사용한다.

## 5. Kafka Topic 생성

파일: `~/data-platform/k8s/kafka/topics/topics.yaml`

``` yaml
apiVersion: kafka.strimzi.io/v1
kind: KafkaTopic
metadata:
  name: usage-events
  namespace: platform-streaming
  labels:
    strimzi.io/cluster: kafka-cluster
spec:
  partitions: 3
  replicas: 1
  config:
    retention.ms: 604800000
---
apiVersion: kafka.strimzi.io/v1
kind: KafkaTopic
metadata:
  name: pipeline-status
  namespace: platform-streaming
  labels:
    strimzi.io/cluster: kafka-cluster
spec:
  partitions: 1
  replicas: 1
  config:
    retention.ms: 604800000
```

  Topic               용도                       Partition   Replication   보존 기간
  ------------------- ------------------------ ----------- ------------- -----------
  `usage-events`      장비 사용량 이벤트                 3             1         7일
  `pipeline-status`   파이프라인 상태 이벤트             1             1         7일

`604800000ms`는 7일이다.

생성 및 확인:

``` bash
kubectl apply -f ~/data-platform/k8s/kafka/topics/topics.yaml
kubectl get kafkatopics -n platform-streaming
```

실제 확인 결과:

``` text
NAME              CLUSTER         PARTITIONS   REPLICATION FACTOR   READY
pipeline-status   kafka-cluster   1            1                    True
usage-events      kafka-cluster   3            1                    True
```

두 Topic 모두 `READY=True`였다. Strimzi Topic Operator가 Kubernetes의
`KafkaTopic` 리소스를 실제 Kafka Topic과 동기화한 상태다.

## 6. Producer / Consumer 메시지 송수신 테스트

### 테스트용 Kafka Client Pod 실행

사용한 이미지:

``` text
quay.io/strimzi/kafka:1.3.1-kafka-4.3.2
```

실행:

``` bash
kubectl run kafka-client \
  -n platform-streaming \
  --image=quay.io/strimzi/kafka:1.3.1-kafka-4.3.2 \
  --restart=Never \
  --command -- sleep 3600
```

확인:

``` bash
kubectl get pod kafka-client -n platform-streaming
```

최종 결과는 `1/1 Running`이었다.

> 최초 사용한 `quay.io/strimzi/kafka:0.46.0-kafka-4.3.2` 태그는
> 레지스트리에 존재하지 않아 `ErrImagePull`이 발생했다. Pod Events에서
> `not found`를 확인하고 `1.3.1-kafka-4.3.2` 태그로 변경해 해결했다.

### Producer로 메시지 발행

``` bash
kubectl exec -it kafka-client -n platform-streaming -- \
  bin/kafka-console-producer.sh \
  --bootstrap-server kafka-cluster-kafka-bootstrap:9092 \
  --topic usage-events
```

Producer 프롬프트에서 한 줄씩 입력:

``` json
{"event_id":1,"device":"excavator-001","usage_hours":125.5}
{"event_id":2,"device":"excavator-002","usage_hours":87.2}
{"event_id":3,"device":"excavator-003","usage_hours":210.0}
```

입력을 마친 후 `Ctrl+C`로 Producer를 종료한다.

### Consumer로 메시지 수신

``` bash
kubectl exec -it kafka-client -n platform-streaming -- \
  bin/kafka-console-consumer.sh \
  --bootstrap-server kafka-cluster-kafka-bootstrap:9092 \
  --topic usage-events \
  --from-beginning
```

실제 수신 결과:

``` text
The consumer rebalance protocol (KIP-848) is production-ready! Set group.protocol=consumer to try it out. See https://kafka.apache.org/documentation/#consumer_rebalance_protocol
{"event_id":1,"device":"excavator-001","usage_hours":125.5}
{"event_id":2,"device":"excavator-002","usage_hours":87.2}
{"event_id":3,"device":"excavator-003","usage_hours":210.0}
```

메시지 3건 모두 정상 수신되었다. KIP-848 문구는 Consumer Rebalance
Protocol 관련 안내이며 오류가 아니다. `--from-beginning`은 Topic의
처음부터 메시지를 읽도록 하는 옵션이다. Consumer 종료는 `Ctrl+C`로
수행한다.

## 7. 최종 구축 상태

  -------------------------------------------------------------------------------------------------
  구성요소                            확인 결과
  ----------------------------------- -------------------------------------------------------------
  Strimzi Operator                    Running

  Kafka Broker + Controller           Running

  Entity Operator                     2/2 Running

  Kafka Cluster                       `Ready=True`

  Bootstrap Service                   `kafka-cluster-kafka-bootstrap.platform-streaming.svc:9092`

  `usage-events`                      Ready=True, Partition 3

  `pipeline-status`                   Ready=True, Partition 1

  Kafka Client                        Running

  Producer → Consumer                 메시지 3건 수신 성공
  -------------------------------------------------------------------------------------------------

## 8. 데이터 플랫폼에서 Kafka의 역할

``` text
이벤트 Producer
      |
      v
Kafka Broker
      |
      +-- usage-events
      |
      +-- pipeline-status
      |
      v
Spark Structured Streaming
      |
      v
Iceberg Table
      |
      v
Object Storage (MinIO 또는 선택한 S3 호환 스토리지)
      |
      v
Trino (SQL Query)
```

-   `usage-events`: 장비 사용량 등의 업무 이벤트 전달
-   `pipeline-status`: 파이프라인 실행 상태와 처리 결과 전달
-   Spark Structured Streaming: Kafka Topic을 읽어 데이터를 처리하고
    Iceberg 테이블에 적재할 예정

## 9. 다음 실습 단계

Kafka 기본 구축 및 메시지 송수신 검증을 완료했다. 다음 순서는 Object
Storage 구축이다.

1.  MinIO 계열 또는 다른 S3 호환 Object Storage 설치
2.  Bucket 및 접근 계정 구성
3.  Spark에서 Object Storage 연결
4.  Lakekeeper를 통한 Iceberg Catalog 구성
5.  Trino에서 Iceberg 테이블 조회
6.  Kafka → Spark → Iceberg/Object Storage → Trino 통합 검증

## 10. 운영 환경 적용 시 추가 검토

이번 구성은 kind 기반 단일 노드 학습 환경이다. 운영 환경에 적용하기 전
다음 사항을 검토해야 한다.

-   Kafka Broker 및 Controller 다중 노드 구성과 장애 도메인
-   Topic replication factor 및 `min.insync.replicas`
-   TLS 및 인증·인가(SCRAM 또는 OAuth 등)
-   Persistent Volume 성능, 백업, 복구 및 노드 장애 대응
-   CPU/메모리 requests 및 limits
-   Kafka 메트릭, 알림 및 로그 모니터링
-   Topic별 보존 정책, 파티션 수, 메시지 크기 및 처리량 산정
