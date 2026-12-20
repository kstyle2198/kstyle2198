# Harbor 실습 정리

## 1. 실습 목표

kind Kubernetes 클러스터에 Harbor를 설치하고 Docker 및 Kubernetes에서
Private Registry 이미지 Push/Pull을 검증했다.

검증 이미지: `172.26.188.189:8080/data-platform/spark:3.5.7`

## 2. 실습 환경

  -----------------------------------------------------------------------
  항목                                구성
  ----------------------------------- -----------------------------------
  Kubernetes Context                  `kind-k-cluster`

  Kubernetes                          v1.34.0

  노드                                `k-cluster-control-plane`,
                                      `k-cluster-worker`,
                                      `k-cluster-worker2`

  Container Runtime                   containerd 2.1.3

  Harbor Namespace                    `platform-devops`

  Harbor Helm Chart                   1.20.0

  Harbor 버전                         2.16.0

  Harbor 주소                         `http://172.26.188.189:8080`

  Harbor 프로젝트                     `data-platform`

  테스트 Namespace                    `platform-processing`
  -----------------------------------------------------------------------

`172.26.188.189`는 당시 WSL IP다. WSL 재시작 후 IP가 변경될 수 있다.

## 3. Harbor 설치 및 접근

Helm 저장소:

``` bash
helm repo add harbor https://helm.goharbor.io
helm repo update
```

설치/업그레이드:

``` bash
helm upgrade --install harbor harbor/harbor \
  --version 1.20.0 \
  -n platform-devops \
  --create-namespace \
  -f k8s/harbor/values.yaml \
  -f k8s/harbor/values-secret.yaml \
  --wait --timeout 15m
```

주요 설정은 `k8s/harbor/values.yaml`에 관리했다. -
`expose.type: nodePort` - TLS 비활성화(실습용 HTTP) - HTTP NodePort
`30002` - HTTPS NodePort `30003` -
`externalURL: http://172.26.188.189:8080` - Registry PVC 10Gi,
JobService 1Gi, Database 1Gi, Redis 1Gi, Trivy 5Gi - Trivy 활성화

관리자 비밀번호는 별도 `k8s/harbor/values-secret.yaml`에 저장하고 Git에
포함하지 않는다. 파일 권한은 `600`으로 제한한다.

Windows 브라우저 및 Docker Desktop 경로에서 NodePort 접근이 안정적이지
않아 다음 port-forward 방식을 사용했다. 별도 터미널에서 실행하고
사용하는 동안 유지해야 한다.

``` bash
kubectl port-forward --address 0.0.0.0 \
  -n platform-devops svc/harbor 8080:80
```

브라우저: `http://localhost:8080`

Registry API 확인:

``` bash
curl -v http://172.26.188.189:8080/v2/
```

인증 전 `401 Unauthorized`는 Registry API에 도달했고 인증이 필요하다는
정상 응답이다.

Harbor UI에서 `data-platform` Private 프로젝트를 생성했다.

## 4. Docker Push/Pull

Docker Desktop의 Docker Engine 설정에 실습용 HTTP Registry를 등록하고
Docker Desktop을 재시작했다.

``` json
{
  "insecure-registries": [
    "172.18.0.4:30002",
    "172.26.188.189:8080"
  ]
}
```

로그인:

``` bash
docker login 172.26.188.189:8080 -u admin
```

이미지 Tag 및 Push:

``` bash
docker tag data-platform-spark:3.5.7 \
  172.26.188.189:8080/data-platform/spark:3.5.7

docker push 172.26.188.189:8080/data-platform/spark:3.5.7
```

Pull 및 이미지 ID 확인:

``` bash
docker pull 172.26.188.189:8080/data-platform/spark:3.5.7

docker image inspect data-platform-spark:3.5.7 --format '{{.Id}}'
docker image inspect 172.26.188.189:8080/data-platform/spark:3.5.7 --format '{{.Id}}'
```

두 이미지 ID는 동일했다:
`sha256:2a4e782427f5a81f075519cbe54f32f3a3e57df0249b2cf0371185c700550e52`

따라서 Docker Push/Pull 검증 성공.

## 5. Kubernetes containerd Registry 설정

Kubernetes 노드는 Docker Engine이 아닌 containerd를 사용한다. 따라서
Docker Desktop의 `insecure-registries` 설정과 별도로 각 노드의
containerd Registry 설정이 필요하다.

### 5.1 Worker 설정

노드: `k-cluster-worker`

`/etc/containerd/config.toml`에 추가한 설정:

``` toml
[plugins."io.containerd.grpc.v1.cri".registry]
  config_path = "/etc/containerd/certs.d"
```

containerd 2.x의 유효 설정은 `containerd config dump`에서 다음과 같이
확인했다.

``` toml
[plugins.'io.containerd.cri.v1.images'.registry]
  config_path = '/etc/containerd/certs.d'
```

Registry별 설정 파일:
`/etc/containerd/certs.d/172.26.188.189:8080/hosts.toml`

``` toml
server = "http://172.26.188.189:8080"

[host."http://172.26.188.189:8080"]
  capabilities = ["pull", "resolve"]
```

기존 설정 백업: `/etc/containerd/config.toml.bak.harbor`

containerd 재시작:

``` bash
kubectl debug node/k-cluster-worker -it \
  --image=busybox:1.36 \
  -- chroot /host systemctl restart containerd
```

확인:

``` bash
kubectl debug node/k-cluster-worker -it \
  --image=busybox:1.36 \
  -- chroot /host systemctl is-active containerd

kubectl get nodes
```

containerd는 `active`, Worker는 `Ready`였다.

### 5.2 Worker2 설정

노드: `k-cluster-worker2`

초기 상태: - Registry `config_path` 빈 값 - Harbor `hosts.toml` 없음 -
containerd `active`

Worker와 동일한 Registry `config_path` 및 `hosts.toml`을 적용했다. 기존
설정은 다음 파일로 백업했다. `/etc/containerd/config.toml.bak.harbor`

유효 설정을 `containerd config dump`로 확인한 뒤 containerd를
재시작했다.

``` bash
kubectl debug node/k-cluster-worker2 -it \
  --image=busybox:1.36 \
  -- chroot /host systemctl restart containerd

kubectl debug node/k-cluster-worker2 -it \
  --image=busybox:1.36 \
  -- chroot /host systemctl is-active containerd

kubectl get nodes
```

Worker2도 containerd `active`, Kubernetes Node `Ready`를 확인했다.

> `containerd config dump`에서 기존
> `tolerate_missing_hugepages_controller` 키 관련 경고가 출력되었지만,
> Registry 유효 설정은 정상적으로 반영되었다. 해당 기존 키는 변경하지
> 않았다.

## 6. Kubernetes 인증 Secret

Private 프로젝트에 접근할 수 있도록 `platform-processing` Namespace에
Secret을 생성했다. 비밀번호를 명령행이나 채팅에 직접 노출하지 않도록
숨김 입력을 사용했다.

``` bash
read -rsp "Harbor admin password: " HARBOR_PASSWORD
echo

kubectl create secret docker-registry harbor-pull-secret \
  --namespace platform-processing \
  --docker-server=172.26.188.189:8080 \
  --docker-username=admin \
  --docker-password="$HARBOR_PASSWORD" \
  --dry-run=client -o yaml | kubectl apply -f -

unset HARBOR_PASSWORD
```

결과: `secret/harbor-pull-secret created`

Secret은 Pod가 배치되는 Namespace에 존재해야 한다.

## 7. Kubernetes 이미지 Pull 테스트

두 테스트 모두 다음 이미지, Secret, 컨테이너 명령을 사용했다. - Image:
`172.26.188.189:8080/data-platform/spark:3.5.7` - Secret:
`harbor-pull-secret` - `imagePullPolicy: Always` - Command:
`/bin/sh -c "sleep 3600"`

### 7.1 Worker

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: harbor-pull-test
  namespace: platform-processing
spec:
  restartPolicy: Never
  nodeSelector:
    kubernetes.io/hostname: k-cluster-worker
  imagePullSecrets:
    - name: harbor-pull-secret
  containers:
    - name: pull-test
      image: 172.26.188.189:8080/data-platform/spark:3.5.7
      imagePullPolicy: Always
      command: ["/bin/sh", "-c", "sleep 3600"]
```

Worker 이벤트:

``` text
Successfully assigned platform-processing/harbor-pull-test to k-cluster-worker
Pulling image "172.26.188.189:8080/data-platform/spark:3.5.7"
Successfully pulled image "172.26.188.189:8080/data-platform/spark:3.5.7"
Created container: pull-test
Started container: pull-test
```

Worker에서 이미지 Pull 및 컨테이너 실행 성공.

### 7.2 Worker2

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: harbor-pull-test-worker2
  namespace: platform-processing
spec:
  restartPolicy: Never
  nodeSelector:
    kubernetes.io/hostname: k-cluster-worker2
  imagePullSecrets:
    - name: harbor-pull-secret
  containers:
    - name: pull-test
      image: 172.26.188.189:8080/data-platform/spark:3.5.7
      imagePullPolicy: Always
      command: ["/bin/sh", "-c", "sleep 3600"]
```

첫 시도에서는 다음 오류가 발생했다.

``` text
dial tcp 172.26.188.189:8080: connect: connection refused
```

원인은 Harbor port-forward 프로세스 종료였다. WSL에서도 같은 주소에
연결할 수 없었다.

port-forward 재실행:

``` bash
kubectl port-forward --address 0.0.0.0 \
  -n platform-devops svc/harbor 8080:80
```

WSL 및 Worker2에서 `/v2/` 요청이 `401 Unauthorized`를 반환하는 것을
확인했다. 이는 Registry API 연결이 정상이라는 의미다.

재시도 결과:

``` text
Successfully assigned platform-processing/harbor-pull-test-worker2 to k-cluster-worker2
Pulling image "172.26.188.189:8080/data-platform/spark:3.5.7"
Successfully pulled image "172.26.188.189:8080/data-platform/spark:3.5.7" in 33.663s
Image size: 913741736 bytes
Created container: pull-test
Started container: pull-test
```

Worker2에서도 이미지 Pull 및 컨테이너 실행 성공.

## 8. 최종 검증 결과

  검증 항목                  Worker   Worker2
  -------------------------- -------- ---------
  containerd Registry 설정   성공     성공
  `hosts.toml`               생성     생성
  containerd 재시작          완료     완료
  containerd 상태            active   active
  Kubernetes Node            Ready    Ready
  Harbor API 연결            성공     성공
  Private Registry 인증      성공     성공
  이미지 Pull                성공     성공
  컨테이너 실행              성공     성공

Docker Push/Pull도 성공했고, 원본 이미지와 Harbor에서 Pull한 이미지의
ID가 일치했다.

## 9. 운영 시 주의사항 및 후속 작업

### 9.1 port-forward 의존성

현재 Registry 주소는 WSL IP 및 port-forward에 의존한다.
`http://172.26.188.189:8080`

port-forward가 종료되거나 WSL IP가 바뀌면 Kubernetes 이미지 Pull이
실패할 수 있다. 실습 중에는 port-forward 터미널을 유지해야 한다.
장기적으로 안정적인 Registry 주소와 TLS 구성을 마련하는 것이 좋다.

### 9.2 Control Plane

Registry 설정 및 Pull 검증은 Worker와 Worker2에서만 완료했다. Control
Plane에는 아직 적용하지 않았다. 일반 워크로드를 Worker에 배치한다면
Control Plane은 우선 설정 대상에서 제외할 수 있다.

### 9.3 보안 개선

이번 실습은 HTTP Registry와 Harbor admin 계정을 사용했다. 운영
환경에서는 다음을 적용해야 한다. - HTTPS 및 신뢰할 수 있는 인증서 -
admin 대신 Pull 전용 계정 또는 Robot Account - 최소 권한 기반 프로젝트
접근 정책 - 비밀번호의 Git 및 셸 히스토리 노출 방지 - Kubernetes Secret
접근 통제 및 암호화

### 9.4 테스트 Pod 정리

Namespace 전체를 삭제하지 않고 테스트 Pod만 삭제한다.

``` bash
kubectl delete pod harbor-pull-test -n platform-processing
kubectl delete pod harbor-pull-test-worker2 -n platform-processing
```

`harbor-pull-secret`은 후속 Spark 배포에서 재사용할 수 있으므로
유지한다.

## 10. 다음 실습

Harbor Docker Push/Pull과 두 Kubernetes Worker 노드에서 Private Registry
이미지 Pull 검증을 완료했다.

다음 단계에서는 Harbor의 Spark 이미지를 사용해 `platform-processing`
Namespace에 Spark를 배포하고 Kafka 및 MinIO와 연동하는 데이터 처리
파이프라인을 구성할 수 있다.
