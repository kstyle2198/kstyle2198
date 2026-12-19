# Cilium & Hubble 실습 중간 정리

- 실습 기준일: 2026-12-19
- 환경: Windows + WSL2 Ubuntu + Docker Desktop + kind
- Kubernetes: v1.34.0
- Cilium: 1.20.6
- Gateway API Standard CRD: v1.6.3
- Hubble CLI: v1.20.5

## 1. 실습 목표와 전체 통신 흐름

kind 기반 Kubernetes 클러스터에 Cilium을 CNI로 설치하고, Gateway API로 외부 HTTP 요청을 Nginx Pod에 전달한 다음 Hubble로 실제 네트워크 Flow를 관찰했다.

```text
WSL2 localhost:30080
        |
        v
kind Control Plane 포트 매핑
        |
        v
Cilium Gateway / Envoy
        |
        v
Gateway API HTTPRoute
        |
        v
Nginx Service
        |
        v
Nginx Pod (gateway-test)
        |
        v
HTTP 200 OK
```

## 2. 실습 환경

| 항목 | 설정 |
|---|---|
| Kubernetes 배포 도구 | kind |
| Cluster 이름 | `k-cluster` |
| Kubernetes 버전 | v1.34.0 |
| 노드 구성 | Control Plane 1개 + Worker 2개 |
| CNI | Cilium 1.20.6 |
| 네트워크 모드 | VXLAN Overlay |
| 테스트 Namespace | `gateway-test` |
| 테스트 애플리케이션 | Nginx 1.27 |

kind 설정의 주요 부분:

```yaml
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

- Control Plane IP: `172.18.0.2`
- Worker IP: `172.18.0.4`
- Worker2 IP: `172.18.0.3`
- 호스트의 30080 포트를 Control Plane 컨테이너의 30080 포트에 매핑했다.
- `disableDefaultCNI: true`로 kind 기본 CNI를 끄고 Cilium을 직접 설치했다.

## 3. Cilium 설치 및 확인

### Cilium의 역할

Cilium은 Kubernetes Pod 네트워크를 제공하는 CNI 구현체다. Linux 커널의 eBPF를 활용해 네트워크 패킷 처리, 서비스 로드밸런싱, 네트워크 정책 및 관측 기능을 제공한다.

### 설치 명령

```bash
helm repo add cilium https://helm.cilium.io/
helm repo update

helm install cilium cilium/cilium \
  --version 1.20.6 \
  --namespace kube-system \
  --set kubeProxyReplacement=true \
  --wait \
  --timeout 10m
```

확인 명령:

```bash
cilium status --verbose
kubectl get pods -n kube-system
kubectl get ds -n kube-system
```

확인된 상태:

- Cilium DaemonSet: 3/3 Ready
- Cilium Envoy DaemonSet: 3/3 Ready
- Cilium Operator: 2/2 Ready
- CoreDNS: 2/2 Running
- Cilium health: 정상
- `KubeProxyReplacement`: True
- Routing: VXLAN
- IPAM IPv4 범위: `10.0.2.0/24`

참고:
- `KubeProxyReplacement=True`는 Cilium이 kube-proxy 기능을 대체하도록 설정되었다는 의미다.
- 당시 kube-proxy DaemonSet은 클러스터에 남아 있었다. 설정이 True라고 해서 kube-proxy가 자동 삭제된 것은 아니다.
- Cilium 상태에서 커널이 지원하지 않는 optional socket 기능 관련 경고가 관찰되었으나, 핵심 네트워크와 Gateway 테스트는 정상 동작했다.

## 4. Gateway API 구성 및 검증

### Gateway API CRD

Gateway API Standard CRD v1.6.3을 설치했다. GatewayClass, Gateway, HTTPRoute 등의 리소스를 확인했다. `GatewayClass`가 Cluster-scoped인 것은 정상이다.

### Cilium Gateway API 활성화

```bash
helm upgrade cilium cilium/cilium \
  --version 1.20.6 \
  --namespace kube-system \
  --reuse-values \
  --set gatewayAPI.enabled=true \
  --set gatewayAPI.hostNetwork.enabled=true
```

- `--reuse-values`: 기존 Cilium 설정 유지
- `gatewayAPI.enabled=true`: Cilium Gateway API 기능 활성화
- `gatewayAPI.hostNetwork.enabled=true`: kind 실습 환경에서 HostNetwork 방식으로 Gateway 트래픽 수신

Cilium GatewayClass 확인 결과:

```text
NAME     CONTROLLER                     ACCEPTED
cilium   io.cilium/gateway-controller   True
```

### 테스트 Namespace와 Nginx 생성

```bash
kubectl create namespace gateway-test

kubectl create deployment nginx \
  --image=nginx:1.27 \
  --namespace=gateway-test

kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --namespace=gateway-test
```

### Gateway 리소스 예시

`gateway.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: cilium-gateway
  namespace: gateway-test
spec:
  gatewayClassName: cilium
  listeners:
    - name: http
      protocol: HTTP
      port: 30080
      allowedRoutes:
        namespaces:
          from: Same
```

`httproute.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx-route
  namespace: gateway-test
spec:
  parentRefs:
    - name: cilium-gateway
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: nginx
          port: 80
```

적용:

```bash
kubectl apply -f infrastructure/gateway/gateway.yaml
kubectl apply -f infrastructure/gateway/httproute.yaml
```

### HTTP 통신 검증

```bash
curl -i http://localhost:30080/
```

실제 응답에서 다음을 확인했다.

```text
HTTP/1.1 200 OK
server: envoy
content-type: text/html
...
<title>Welcome to nginx!</title>
```

의미:
- HTTP 200: 요청이 정상 처리되었다.
- `server: envoy`: Envoy가 응답 경로에 관여했다.
- Nginx Welcome 페이지: Backend Nginx가 요청을 처리했다.

따라서 localhost에서 Gateway를 거쳐 Nginx Pod까지 연결되는 경로가 검증되었다.

## 5. Hubble 구성

### Hubble의 역할

Hubble은 Cilium의 네트워크 관측(Observability) 구성요소다. 네트워크 Flow와 관련 이벤트를 조회할 수 있다.

| 구성요소 | 역할 |
|---|---|
| Cilium | 네트워크 연결, 패킷 처리, 정책 적용 |
| Hubble Agent | 각 노드에서 네트워크 Flow 관측 |
| Hubble Relay | 여러 노드의 Flow를 통합 조회하도록 중계 |
| Hubble CLI | 터미널에서 상태 및 Flow 조회 |
| Hubble UI | 브라우저에서 Service Map과 Flow 시각화 |

### Relay 활성화

처음에는 `hubble-peer` Service만 확인되었다. `hubble-peer`는 Agent 간 통신에 사용되는 Service이며 Relay와는 별개다.

Relay 활성화:

```bash
helm upgrade cilium cilium/cilium \
  --version 1.20.6 \
  --namespace kube-system \
  --reuse-values \
  --set hubble.relay.enabled=true
```

확인:

```bash
kubectl get pods,svc -n kube-system | grep hubble
kubectl get deployment hubble-relay -n kube-system
kubectl get endpoints hubble-relay -n kube-system
```

확인된 결과:

```text
deployment/hubble-relay   READY 1/1
service/hubble-relay      ClusterIP ... 80/TCP
```

Relay Endpoint:

```text
10.0.2.78:4245
```

Service의 80번 포트가 Relay Pod의 4245번 포트로 연결되는 구조다.

### Hubble CLI

WSL Ubuntu에 Hubble CLI를 설치했고 다음 버전을 확인했다.

```text
hubble v1.20.5@HEAD-556242b compiled with go1.27.4 on linux/amd64
```

Relay Port Forward:

```bash
cilium hubble port-forward
```

별도 터미널에서 상태 확인:

```bash
hubble status
```

주의:
- `hubble status -P`의 `-P`는 CLI가 Port Forward를 자동 수행하도록 하는 옵션이다.
- 이미 `cilium hubble port-forward`를 실행 중이면 로컬 4245 포트가 점유되어 `-P` 실행 시 포트 충돌이 발생할 수 있다.
- 이미 별도 Port Forward를 실행했다면 `hubble status`처럼 `-P` 없이 조회한다.

## 6. Hubble Flow 관측 결과

Namespace Flow 조회:

```bash
hubble observe --namespace gateway-test
```

실제 관측한 로그 예시:

```text
10.0.0.3:41169 (ingress) -> gateway-test/nginx-85f7d4dd78-2pb2s:80
(ID:14024) to-endpoint FORWARDED (TCP Flags: ACK)
```

각 항목의 의미:

| 항목 | 의미 |
|---|---|
| `10.0.0.3:41169` | 관측된 출발지 IP와 TCP 포트 |
| `ingress` | 관측 지점으로 들어오는 방향 |
| `gateway-test/nginx-...` | 목적지 Namespace와 Pod |
| `:80` | 목적지 TCP 포트 |
| `ID:14024` | Cilium Endpoint ID |
| `to-endpoint` | 목적지 Endpoint 방향 전달 |
| `FORWARDED` | 패킷이 전달됨 |
| `TCP Flags: ACK` | TCP ACK 플래그가 설정된 패킷 |

중요한 해석:
- `FORWARDED`는 Cilium이 패킷을 전달했다는 의미다.
- `ACK`는 TCP 헤더의 제어 플래그다.
- ACK만으로 애플리케이션 데이터가 포함되었는지는 판단할 수 없다.
- `ingress`는 관측 지점 기준의 방향이며, 반드시 최초 사용자 클라이언트 기준 방향과 같지는 않다.

### HTTP 요청과 응답 관측

실제 Flow에서 다음 이벤트를 확인했다.

```text
http-request FORWARDED
(HTTP/1.1 GET http://localhost:30080/)

http-response FORWARDED
(HTTP/1.1 200 3ms (GET http://localhost:30080/))
```

이를 통해:
1. HTTP GET 요청이 관측되었다.
2. 요청이 Nginx Pod 방향으로 전달되었다.
3. HTTP 200 응답이 관측되었다.
4. 해당 Flow에서 기록된 HTTP 처리 시간은 3ms였다.

이는 앞서 `curl`로 확인한 HTTP 200 결과와 일치한다.

## 7. 유용한 Hubble CLI 명령

```bash
# Hubble 상태 확인
hubble status

# Port Forward를 자동 수행하며 상태 확인
hubble status -P

# 특정 Namespace Flow 조회
hubble observe --namespace gateway-test

# HTTP Flow 필터링
hubble observe --namespace gateway-test --protocol http

# 최근 Flow 10개
hubble observe --namespace gateway-test --last 10

# 설치된 CLI의 상세 옵션 확인
hubble observe --help
```

## 8. Hubble UI (GUI)

Hubble은 CLI 외에 웹 기반 UI를 제공한다.

주요 기능:
- Service Map: 서비스와 Pod 간 통신 관계 시각화
- Flow 목록: 네트워크 이벤트 조회
- Flow 상세: 출발지, 목적지, 프로토콜, Verdict 등 확인
- Namespace 등 조건에 따른 통신 관측

UI 활성화 명령:

```bash
helm upgrade cilium cilium/cilium \
  --version 1.20.6 \
  --namespace kube-system \
  --reuse-values \
  --set hubble.ui.enabled=true
```

UI가 설치된 경우 접속 방법:

```bash
cilium hubble ui
```

또는:

```bash
kubectl port-forward -n kube-system \
  svc/hubble-ui 12000:80
```

브라우저 주소:

```text
http://localhost:12000
```

**주의: 현재까지의 대화에서는 UI 활성화 명령 실행 및 `hubble-ui` Pod/Service 생성 결과가 확인되지 않았다. 따라서 Hubble UI 설치와 브라우저 접속은 아직 미검증 상태다.**

설치 여부 확인:

```bash
kubectl get pods,svc -n kube-system | grep hubble
```

`hubble-ui` Pod와 Service가 보여야 한다.

## 9. 실습 완료 현황

| 항목 | 상태 | 확인 내용 |
|---|---|---|
| kind 3노드 클러스터 | 완료 | Control Plane 1 + Worker 2 |
| Cilium 설치 | 완료 | DaemonSet 및 Operator 정상 |
| Cilium 네트워크 | 완료 | Health 정상, VXLAN |
| Gateway API CRD | 완료 | Standard CRD v1.6.3 |
| Cilium GatewayClass | 완료 | `ACCEPTED=True` |
| Gateway / HTTPRoute | 완료 | 리소스 생성 및 연결 |
| Nginx Backend | 완료 | Deployment 및 Service |
| 외부 HTTP 접속 | 완료 | `localhost:30080`에서 HTTP 200 |
| Hubble Agent | 완료 | Flow 관측 성공 |
| Hubble Relay | 완료 | Deployment 1/1, Endpoint 확인 |
| Hubble CLI | 완료 | v1.20.5 |
| Hubble Flow 조회 | 완료 | TCP 및 HTTP 요청/응답 확인 |
| Hubble UI | 미확인 | UI 활성화 및 접속 검증 필요 |

## 10. 다음 실습 권장 순서

### 10.1 Hubble UI 검증
1. `hubble.ui.enabled=true` 설정 적용
2. `hubble-ui` Pod 및 Service 확인
3. `http://localhost:12000` 접속
4. `gateway-test` Namespace Service Map 확인
5. `curl` 요청을 반복 발생시켜 Flow 목록 확인
6. HTTP 요청/응답 상세 정보 확인

### 10.2 Cilium Network Policy 실습
1. Nginx에 접근할 테스트 Pod 생성
2. Network Policy 적용 전 통신 확인
3. 특정 Pod 또는 Namespace만 허용하는 정책 적용
4. 허용된 요청과 차단된 요청 실행
5. Hubble에서 `FORWARDED`와 `DROPPED` 이벤트 비교

### 10.3 Kubernetes Foundation 후속 작업
- Namespace 10개 구성 적용
- Helm 기본 사용법 및 배포 관리
- StorageClass 및 PVC 검증
- PostgreSQL 배포

## 11. 핵심 개념 요약

| 기술 | 핵심 역할 |
|---|---|
| CNI | Kubernetes Pod 네트워크 연결을 담당하는 인터페이스 |
| Cilium | eBPF 기반 Kubernetes 네트워크 및 보안 구현체 |
| eBPF | 커널에서 프로그램을 실행해 네트워크 처리 및 관측을 수행하는 기술 |
| VXLAN | 노드 간 Pod 네트워크를 Overlay 방식으로 연결하는 기술 |
| Gateway API | Kubernetes에서 외부 트래픽 진입 및 라우팅을 선언적으로 구성하는 API |
| Envoy | Gateway 데이터 경로에서 HTTP 트래픽을 처리하는 프록시 |
| Hubble Agent | 노드별 네트워크 Flow 관측 |
| Hubble Relay | 여러 노드의 Flow를 통합 조회하도록 중계 |
| Hubble CLI | 명령행 기반 네트워크 관측 |
| Hubble UI | 웹 기반 Service Map 및 Flow 시각화 |

---

## 중간 결론

kind 3노드 Kubernetes 환경에 Cilium을 설치하고 Gateway API를 통해 Nginx까지 HTTP 요청을 전달하는 데 성공했다. Hubble Relay와 CLI를 구성한 뒤 TCP 및 HTTP Flow를 실제로 관측했다. Hubble UI와 Cilium Network Policy 실습은 다음 단계에서 검증할 항목이다.
