# Kubernetes Foundation 실습 진행 현황

현재까지 진행한 내용을 기준으로 클러스터 구성, Namespace 설계, Cilium
설치 및 Gateway API 활성화 상태를 정리했습니다.

## 1. 실습 환경

  항목                   구성
  ---------------------- ----------------
  Host OS                Windows
  Linux 환경             WSL2 Ubuntu
  컨테이너 환경          Docker Desktop
  Kubernetes 배포 도구   kind
  Kubernetes 버전        v1.34.0
  클러스터 이름          `k-cluster`
  CNI                    Cilium 1.20.6
  네트워크 모드          VXLAN Tunnel
  Gateway API            v1.6.3

### WSL2 리소스 설정

  항목       설정
  -------- ------
  Memory     16GB
  CPU           4
  Swap        4GB

## 2. Kubernetes 클러스터 구성

현재 클러스터는 Control Plane 1개와 Worker 2개로 구성되어 있습니다.

  노드                      역할            Internal IP   상태
  ------------------------- --------------- ------------- -------
  k-cluster-control-plane   Control Plane   172.18.0.2    Ready
  k-cluster-worker          Worker          172.18.0.4    Ready
  k-cluster-worker2         Worker          172.18.0.3    Ready

> kind 노드는 실제 물리 서버가 아닌 Docker 컨테이너입니다. 따라서 학습
> 및 기능 검증용 환경이며, 물리 서버 수준의 고가용성이나 장애 격리를
> 제공하지는 않습니다.

### 클러스터 설정 파일

경로: `~/k8s-lab/kind-config.yaml`

``` yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

name: k-cluster

nodes:
  - role: control-plane
    image: kindest/node:v1.34.0
    extraPortMappings:
      - containerPort: 30080
        hostPort: 30080
        protocol: TCP

  - role: worker
    image: kindest/node:v1.34.0

  - role: worker
    image: kindest/node:v1.34.0

networking:
  disableDefaultCNI: true
```

`disableDefaultCNI: true`를 설정한 이유는 kind 기본 CNI를 사용하지 않고
Cilium을 직접 설치하기 위해서입니다.

주요 명령:

``` bash
kind delete cluster --name k-cluster

cd ~/k8s-lab
kind create cluster --config kind-config.yaml --wait 5m

kubectl get nodes -o wide
```

## 3. Namespace 구성 계획

프로젝트의 Namespace 구성은 다음과 같습니다.

Namespace 정의 파일:

``` text
~/data-platform/infrastructure/namespaces/namespaces.yaml
```

현재 설계된 Namespace는 총 10개입니다.

  영역          Namespace                  용도
  ------------- -------------------------- ---------------------
  공통 인프라   `platform-system`          공통 플랫폼 시스템
  네트워크      `platform-network`         네트워크 관련 구성
  인증          `platform-auth`            OpenLDAP, Keycloak
  개발/배포     `platform-devops`          GitLab Runner 등
  데이터 수집   `platform-ingestion`       Kafka
  데이터 처리   `platform-processing`      Spark
  데이터 저장   `platform-storage`         MinIO, Lakekeeper
  데이터 조회   `platform-query`           Trino
  데이터 관리   `platform-orchestration`   Dagster
  모니터링      `platform-monitoring`      Prometheus, Grafana

> 위 표는 설계된 Namespace 구성입니다. 현재 클러스터에 10개 Namespace가
> 모두 재적용된 상태는 아닙니다.

Namespace 적용 명령:

``` bash
kubectl apply -f ~/data-platform/infrastructure/namespaces/namespaces.yaml

kubectl get namespaces
```

## 4. Cilium 설치 및 구성

### 4.1 Cilium 설치

Cilium 1.20.6을 Helm으로 설치했습니다.

``` bash
helm repo add cilium https://helm.cilium.io/
helm repo update

helm install cilium cilium/cilium \
  --version 1.20.6 \
  --namespace kube-system \
  --set kubeProxyReplacement=true \
  --wait \
  --timeout 10m
```

### 4.2 주요 구성요소 상태

  구성요소           상태
  ------------------ -------------
  Cilium DaemonSet   3/3 Running
  Cilium Operator    2/2 Running
  Cilium Envoy       3/3 Running
  CoreDNS            2/2 Running
  Kubernetes Nodes   3/3 Ready

### 4.3 Cilium 주요 설정

  항목                          상태
  ----------------------------- ----------
  CNI                           Cilium
  KubeProxyReplacement          True
  eBPF Service Load Balancing   활성화
  Routing                       VXLAN
  IPAM                          IPv4
  Hubble                        활성화
  Hubble Metrics                비활성화

확인 명령:

``` bash
cilium status --verbose

kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl get ds -n kube-system
```

> `KubeProxyReplacement=True`는 Cilium의 kube-proxy 대체 기능이
> 활성화되었다는 의미입니다. 현재 kube-proxy DaemonSet은 아직 남아
> 있으므로, kube-proxy 프로세스가 완전히 제거된 상태와는 구분해야
> 합니다. 실제 제거 여부는 별도 검증 후 결정합니다.

### 4.4 Hubble 상태

Hubble은 활성화되어 네트워크 흐름을 관측할 수 있는 상태입니다. 다만
Hubble Metrics는 아직 비활성화되어 있어 Prometheus 연동을 위한 메트릭
설정은 추후 진행할 예정입니다.

## 5. Gateway API 및 Cilium Controller

### 5.1 Gateway API CRD 설치

Gateway API v1.6.3 Standard CRD를 설치했습니다.

확인 명령:

``` bash
kubectl api-resources --api-group=gateway.networking.k8s.io
```

현재 조회 결과:

  Resource           Namespaced   의미
  ------------------ ------------ -----------------------
  GatewayClass       false        클러스터 범위 리소스
  Gateway            true         Namespace 범위 리소스
  HTTPRoute          true         Namespace 범위 리소스
  GRPCRoute          true         Namespace 범위 리소스
  TLSRoute           true         Namespace 범위 리소스
  BackendTLSPolicy   true         Namespace 범위 리소스
  ReferenceGrant     true         Namespace 범위 리소스

`GatewayClass`의 `NAMESPACED=false`는 정상입니다. GatewayClass는 특정
Namespace에 속하지 않고 클러스터 전체에서 Gateway 구현체를 정의하는
Cluster-scoped 리소스입니다.

### 5.2 Cilium Gateway Controller 활성화

기존 Cilium Helm Release를 업그레이드했습니다.

``` bash
helm upgrade cilium cilium/cilium \
  --version 1.20.6 \
  --namespace kube-system \
  --reuse-values \
  --set gatewayAPI.enabled=true \
  --set gatewayAPI.hostNetwork.enabled=true
```

설정 의미:

-   `gatewayAPI.enabled=true`: Cilium Gateway API Controller 활성화
-   `gatewayAPI.hostNetwork.enabled=true`: Gateway Envoy가 노드의 Host
    Network를 사용하도록 설정

kind에는 기본 LoadBalancer 구현이 없기 때문에 이번 실습에서는 Host
Network 방식을 선택했습니다.

### 5.3 GatewayClass 확인

실제 조회 결과:

``` text
NAME     CONTROLLER                     ACCEPTED   AGE
cilium   io.cilium/gateway-controller   True       42s
```

`ACCEPTED=True`는 Cilium Gateway Controller가 해당 GatewayClass를
정상적으로 수락했다는 의미입니다.

확인 명령:

``` bash
kubectl get gatewayclass
```

현재 Gateway API CRD 설치와 Cilium Gateway Controller 활성화까지 완료된
상태입니다.

## 6. 현재 네트워크 아키텍처

현재 계획된 HTTP 트래픽 흐름은 다음과 같습니다.

``` text
Windows Host
  |
  | http://localhost:30080
  v
WSL2 + Docker Desktop
  |
  | kind Control Plane 포트 매핑: 30080
  v
Cilium Gateway / Envoy
  |
  v
Gateway API HTTPRoute
  |
  v
Kubernetes Service
  |
  v
Application Pod (예: Nginx)
```

현재는 GatewayClass까지 정상 생성된 상태입니다. Gateway, HTTPRoute,
Backend Service를 연결한 실제 HTTP 요청 테스트는 아직 완료되지
않았습니다.

## 7. 전체 실습 진행 상태

  단계   작업                         상태
  ------ ---------------------------- -----------
  1      kind 클러스터 구성           완료
  2      Cilium CNI 설치              완료
  3      Cilium Gateway API 활성화    완료
  4      GatewayClass 생성 확인       완료
  5      Gateway + HTTPRoute 테스트   진행 예정
  6      Hubble 네트워크 관측         진행 예정
  7      Namespace 10개 적용          진행 예정
  8      Helm 실습                    미진행
  9      Storage / PVC 검증           미진행
  10     PostgreSQL 배포              미진행

## 8. 다음 진행 순서

다음 단계는 실제 Gateway를 통한 HTTP 통신을 검증하는 것입니다.

1.  `gateway-test` Namespace에 Nginx Deployment와 Service 생성
2.  Cilium Gateway 생성
3.  HTTPRoute를 통해 Nginx Service 연결
4.  `curl http://localhost:30080/` 요청
5.  Gateway → HTTPRoute → Service → Pod 연결 확인
6.  Hubble을 이용해 실제 네트워크 흐름 확인
7.  Gateway 테스트 이후 프로젝트 Namespace 10개 적용

### Nginx 테스트 리소스 생성 명령

``` bash
kubectl create namespace gateway-test

kubectl create deployment nginx \
  --image=nginx:1.27 \
  --namespace=gateway-test

kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --namespace=gateway-test

kubectl get pods,svc -n gateway-test
```

Pod가 `Running` 상태이고 Service가 생성되면 Gateway와 HTTPRoute를
연결하는 다음 단계로 진행합니다.

------------------------------------------------------------------------

## 9. 현재까지의 핵심 성과

-   kind 기반 Kubernetes v1.34.0 클러스터(Control Plane 1개, Worker 2개)
    구성
-   기본 CNI 대신 Cilium 1.20.6 적용
-   Cilium eBPF 기반 kube-proxy replacement 설정 활성화
-   VXLAN 기반 클러스터 네트워킹 구성
-   Hubble 활성화
-   Gateway API v1.6.3 Standard CRD 설치
-   Cilium Gateway Controller 활성화
-   `GatewayClass/cilium`의 `ACCEPTED=True` 확인

현재 클러스터는 Cilium 기반 네트워킹과 Gateway API를 사용할 수 있는 기반
구성이 완료되었습니다. 다음 단계에서는 실제 HTTP 트래픽을 흘려보내
Gateway → HTTPRoute → Service → Pod의 연결을 검증합니다.
