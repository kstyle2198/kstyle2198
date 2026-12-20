# OpenLDAP 배포 및 보안 설정 실습 결과

## 1. 실습 목표

kind Kubernetes 클러스터에 OpenLDAP을 배포하고 LDAP 디렉터리 구조,
TLS(StartTLS), 관리자 인증 및 조직 트리 조회를 검증했다.

## 2. 실습 환경

  항목                   값
  ---------------------- ----------------------------
  Kubernetes             kind, 클러스터 `k-cluster`
  Namespace              `platform-auth`
  Helm Release           `openldap`
  Chart                  `osixia/openldap` 0.4.1
  OpenLDAP 이미지/버전   `osixia/openldap:2.6.15`
  LDAP Base DN           `dc=hdaic,dc=com`
  Service                `openldap`
  LDAP 포트              389
  LDAPS 포트             636

## 3. LDAP 디렉터리 구조

``` text
dc=hdaic,dc=com
├── ou=people
├── ou=groups
└── ou=services
    └── cn=management
```

  ---------------------------------------------------------------------------------
  DN                                            역할
  --------------------------------------------- -----------------------------------
  `dc=hdaic,dc=com`                             LDAP Base DN

  `ou=people,dc=hdaic,dc=com`                   사용자 계정

  `ou=groups,dc=hdaic,dc=com`                   그룹 정보

  `ou=services,dc=hdaic,dc=com`                 서비스 계정

  `cn=management,ou=services,dc=hdaic,dc=com`   서비스 연동용 관리 계정
  ---------------------------------------------------------------------------------

관리자 계정은 구분해서 사용한다.

-   Data Root: `cn=admin,dc=hdaic,dc=com` --- LDAP 데이터베이스 관리자
-   Config Root: `cn=admin,cn=config` --- OpenLDAP 설정 데이터베이스
    관리자
-   Management: `cn=management,ou=services,dc=hdaic,dc=com` --- 서비스
    연동용 계정

서비스 연동에는 전체 LDAP 관리자 대신 권한을 제한한 management 계정을
사용하는 것을 권장한다.

## 4. TLS 인증서 구성

사용자 자체 CA로 서버 인증서를 발급했다. 작업 디렉터리는
`~/openldap-tls/`이며 주요 파일은 다음과 같다.

  파일        설명
  ----------- ----------------------
  `ca.crt`    CA 인증서
  `ca.key`    CA 개인 키
  `tls.crt`   OpenLDAP 서버 인증서
  `tls.key`   서버 개인 키
  `san.ext`   SAN 설정
  `tls.csr`   인증서 서명 요청

서버 인증서 SAN에는 Kubernetes Service 접속 이름을 포함했다.

``` text
DNS:openldap
DNS:openldap.platform-auth
DNS:openldap.platform-auth.svc
DNS:openldap.platform-auth.svc.cluster.local
```

인증서 검증:

``` bash
openssl verify -CAfile ca.crt tls.crt
```

결과:

``` text
tls.crt: OK
```

CA 개인 키는 Kubernetes TLS Secret에 넣지 않았다. `platform-auth`
Namespace에 다음 Secret을 생성했다.

``` bash
kubectl create secret generic openldap-tls \
  --namespace platform-auth \
  --from-file=tls.crt=tls.crt \
  --from-file=tls.key=tls.key \
  --from-file=ca.crt=ca.crt \
  --dry-run=client -o yaml | kubectl apply -f -
```

Secret 확인 결과:

``` text
openldap-tls   Opaque   3
```

Secret에는 `tls.crt`, `tls.key`, `ca.crt`가 포함된다.

## 5. Helm 설정 및 비밀번호 해시

설정 파일:

``` text
~/data-platform/infrastructure/openldap/values.yaml
```

주요 설정은 다음과 같다.

``` yaml
replicaCount: 1

image:
  repository: osixia/openldap
  tag: "2.6.15"

service:
  type: ClusterIP
  ldapPort: 389
  ldapsPort: 636

tlsSecret:
  existingSecret: openldap-tls

openldap:
  tlsReload:
    enabled: true
  bootstrap:
    organization: "Data Platform"
    suffix: "dc=hdaic,dc=com"
    tls:
      enabled: true
      required: true
    config:
      rootPasswordHashed: "{ARGON2}..."
    database:
      rootPasswordHashed: "{ARGON2}..."
      tree:
        enabled: true
        usersDnPrefix: "ou=people"
        groupsDnPrefix: "ou=groups"
        servicesDnPrefix: "ou=services"
      management:
        enabled: true
        dnPrefix: "cn=management"
        passwordHashed: "{ARGON2}..."
```

위 ARGON2 값은 실제 해시가 아닌 자리표시자다. 실제 값은 로컬 설정
파일에만 보관한다.

비밀번호 해시 생성에는 다음 명령을 사용했다.

``` bash
read -s -p "Password: " PW
echo
HASH=$(printf '%s' "$PW" | \
  docker run --rm -i osixia/openldap:2.6.15 \
  run -- openldap-ctl password hash --stdin)
unset PW
```

주의:

-   `password generate`는 평문 비밀번호를 생성한다.
-   `password hash`는 비밀번호 해시를 생성한다.
-   LDAP Bind에는 `{ARGON2}` 접두사가 붙은 해시가 아니라 원래 평문
    비밀번호를 입력한다.
-   비밀번호와 해시는 Git 및 채팅에 노출하지 않는다.

민감 설정 파일은 `.gitignore`에 추가했다.

``` gitignore
infrastructure/openldap/values.yaml
infrastructure/openldap/passwords.env
infrastructure/openldap/rendered.yaml
```

파일 권한도 `chmod 600`으로 제한했다.

## 6. OpenLDAP 배포 결과

Helm Release:

  항목          결과
  ------------- ------------------
  Release       `openldap`
  Namespace     `platform-auth`
  Chart         `openldap-0.4.1`
  App Version   `2.6.15`
  상태          `deployed`

Pod 상태:

``` text
openldap-0   2/2   Running
```

Service:

-   `openldap`: ClusterIP, TCP 389 및 636
-   `openldap-headless`: Headless Service, TCP 389 및 636

PVC:

  PVC                      용량 상태
  ---------------------- ------ -------
  `backups-openldap-0`      1Gi Bound
  `conf-openldap-0`         1Gi Bound
  `data-openldap-0`         2Gi Bound

PVC 확인 명령:

``` bash
kubectl get pvc -n platform-auth
```

LDAP 데이터가 저장되는 PVC를 임의로 삭제하지 않는다.

## 7. LDAP 기본 구조 확인

Naming Context 조회:

``` bash
kubectl exec -it -n platform-auth openldap-0 -c openldap -- \
  ldapsearch -Q -Y EXTERNAL -H ldapi:/// \
  -b "" -s base namingContexts
```

결과:

``` text
namingContexts: dc=hdaic,dc=com
result: 0 Success
```

Base DN 조회에서도 다음 항목을 확인했다.

``` text
dn: dc=hdaic,dc=com
objectClass: top
objectClass: dcObject
objectClass: organization
result: 0 Success
```

## 8. StartTLS 통신 검증

최종 검증 명령:

``` bash
kubectl exec -it -n platform-auth openldap-0 -c openldap -- \
  ldapsearch -x -ZZ \
  -o TLS_CACERT=/container/services/openldap/assets/certs/ca.crt \
  -o TLS_REQCERT=demand \
  -H ldap://openldap.platform-auth.svc.cluster.local:389 \
  -b "" -s base namingContexts
```

결과:

``` text
namingContexts: dc=hdaic,dc=com
result: 0 Success
```

검증된 내용:

-   Kubernetes Service DNS 이름으로 접속
-   LDAP 389 포트에서 StartTLS 협상
-   자체 CA 인증서 검증
-   서버 DNS 이름 검증
-   TLS 연결을 통한 LDAP 조회 성공

`-ZZ`는 StartTLS 협상을 반드시 성공시킨 후 LDAP 작업을 수행한다.
`TLS_REQCERT=demand`는 서버 인증서 검증을 요구한다.

초기 진단에서 `TLS_REQCERT=never`를 사용한 테스트도 있었으나, 인증서
검증을 생략하므로 운영 설정으로 사용하지 않는다. 최종 검증은 CA 파일과
`TLS_REQCERT=demand`를 지정해 성공했다.

## 9. Data Root 관리자 비밀번호 재설정

### 9.1 발생한 문제

Data Root 관리자 DN인 `cn=admin,dc=hdaic,dc=com`으로 Bind할 때
`Invalid credentials (49)` 오류가 발생했다. 기존 후보 평문 비밀번호와
로컬 ARGON2 해시도 일치하지 않았다.

### 9.2 Config Root 인증 및 설정 확인

Config Root DN인 `cn=admin,cn=config`으로 TLS 연결 및 인증에 성공했다.

``` bash
kubectl exec -it -n platform-auth openldap-0 -c openldap -- \
  ldapwhoami -x -ZZ \
  -o TLS_CACERT=/container/services/openldap/assets/certs/ca.crt \
  -o TLS_REQCERT=demand \
  -H ldap://openldap.platform-auth.svc.cluster.local:389 \
  -D "cn=admin,cn=config" -W
```

결과:

``` text
dn:cn=admin,cn=config
```

Config Root 계정으로 Data DB 설정을 조회했다.

``` bash
kubectl exec -it -n platform-auth openldap-0 -c openldap -- \
  ldapsearch -x -ZZ \
  -o TLS_CACERT=/container/services/openldap/assets/certs/ca.crt \
  -o TLS_REQCERT=demand \
  -H ldap://openldap.platform-auth.svc.cluster.local:389 \
  -D "cn=admin,cn=config" -W \
  -b "olcDatabase={1}mdb,cn=config" -s base \
  dn olcSuffix olcRootDN
```

결과:

``` text
dn: olcDatabase={1}mdb,cn=config
olcSuffix: dc=hdaic,dc=com
olcRootDN: cn=admin,dc=hdaic,dc=com
result: 0 Success
```

### 9.3 비밀번호 변경

새 Data Root 평문 비밀번호를 로컬에서 입력하고 ARGON2 해시를 생성했다.
해시를 LDIF 파일에 기록해 Config Root 계정으로 적용했다.

LDIF 구조:

``` ldif
dn: olcDatabase={1}mdb,cn=config
changetype: modify
replace: olcRootPW
olcRootPW: {ARGON2}...
```

실제 해시는 민감정보이므로 문서에 포함하지 않는다.

적용 명령:

``` bash
kubectl exec -it -n platform-auth openldap-0 -c openldap -- \
  ldapmodify -x -ZZ \
  -o TLS_CACERT=/container/services/openldap/assets/certs/ca.crt \
  -o TLS_REQCERT=demand \
  -H ldap://openldap.platform-auth.svc.cluster.local:389 \
  -D "cn=admin,cn=config" -W \
  -f /tmp/data-root-reset.ldif
```

적용 결과:

``` text
modifying entry "olcDatabase={1}mdb,cn=config"
```

이는 Data DB의 관리자 비밀번호 설정 변경이며 LDAP 사용자 데이터나 PVC를
삭제하는 작업은 아니다.

## 10. 최종 관리자 인증 및 트리 조회

### 10.1 Data Root Bind

``` bash
kubectl exec -it -n platform-auth openldap-0 -c openldap -- \
  ldapwhoami -x -ZZ \
  -o TLS_CACERT=/container/services/openldap/assets/certs/ca.crt \
  -o TLS_REQCERT=demand \
  -H ldap://openldap.platform-auth.svc.cluster.local:389 \
  -D "cn=admin,dc=hdaic,dc=com" -W
```

실제 결과:

``` text
dn:cn=admin,dc=hdaic,dc=com
```

새 Data Root 비밀번호로 인증에 성공했다.

### 10.2 조직 트리 조회

``` bash
kubectl exec -it -n platform-auth openldap-0 -c openldap -- \
  ldapsearch -x -ZZ \
  -o TLS_CACERT=/container/services/openldap/assets/certs/ca.crt \
  -o TLS_REQCERT=demand \
  -H ldap://openldap.platform-auth.svc.cluster.local:389 \
  -D "cn=admin,dc=hdaic,dc=com" -W \
  -b "dc=hdaic,dc=com" \
  "(objectClass=organizationalUnit)" dn
```

실제 결과:

``` text
dn: ou=people,dc=hdaic,dc=com

dn: ou=groups,dc=hdaic,dc=com

dn: ou=services,dc=hdaic,dc=com

result: 0 Success
numEntries: 3
```

3개 OU가 모두 정상 조회되었다.

## 11. 최종 검증 결과

  검증 항목             결과
  --------------------- ---------------
  Helm OpenLDAP 배포    성공
  OpenLDAP Pod          `2/2 Running`
  Service 생성          성공
  PVC                   모두 Bound
  LDAP Naming Context   성공
  Base DN 조회          성공
  StartTLS 연결         성공
  CA 인증서 검증        성공
  DNS 이름 검증         성공
  Config Root Bind      성공
  Data Root Bind        성공
  `ou=people` 조회      성공
  `ou=groups` 조회      성공
  `ou=services` 조회    성공

**결론:** Kubernetes 내부 OpenLDAP 배포를 완료했고, StartTLS 인증서
검증을 포함한 LDAP 통신, 관리자 인증, LDAP 기본 디렉터리 트리 조회까지
확인했다.

## 12. 마무리 및 운영 주의사항

### 12.1 로컬 해시 설정 동기화

Data Root 비밀번호를 재설정했으므로 로컬 설정 파일도 현재 상태와
일치시킨다.

-   `passwords.env`의 `DATA_ROOT_HASH`
-   `values.yaml`의 `openldap.bootstrap.database.rootPasswordHashed`

두 값에 새 Data Root 비밀번호의 ARGON2 해시를 반영한다. 해시는 Git에
커밋하지 않는다.

실행 중인 LDAP의 `olcRootPW` 변경과 Helm values 변경은 별개다. Helm
values를 수정한다고 실행 중인 LDAP 비밀번호가 자동으로 변경되는 것은
아니다.

### 12.2 임시 LDIF 정리

더 이상 필요하지 않다면 Pod의 임시 파일을 삭제한다.

``` bash
kubectl exec -n platform-auth openldap-0 -c openldap -- \
  rm -f /tmp/data-root-reset.ldif
```

로컬 `data-root-reset.ldif`도 보관할 필요가 없다면 정리한다.

### 12.3 데이터 보호

-   `platform-auth` Namespace 전체를 삭제하지 않는다.
-   OpenLDAP 데이터 PVC를 임의로 삭제하지 않는다.
-   StorageClass `standard`의 ReclaimPolicy는 `Delete`이므로 PVC 삭제 시
    데이터가 함께 삭제될 수 있다.
-   Bootstrap 설정은 초기화된 빈 데이터 디렉터리에서 사용된다. 기존
    데이터가 있는 상태에서 Helm values만 변경해도 기존 LDAP 데이터나
    비밀번호가 자동으로 재초기화되지는 않는다.
-   CA 개인 키와 비밀번호 평문을 Git이나 채팅에 올리지 않는다.

## 13. 다음 실습: Keycloak LDAP Federation

후속 작업은 Keycloak과 OpenLDAP LDAP Federation 연동이다.

1.  Keycloak을 `platform-auth` Namespace에 배포
2.  기존 PostgreSQL의 `keycloak` DB와 `keycloak_user` 계정 연결
3.  Keycloak LDAP User Federation 설정
4.  LDAP Connection URL 및 StartTLS 설정
5.  Bind DN을 서비스용 management 계정으로 설정
6.  사용자 및 그룹 조회/동기화 검증
7.  LDAP 사용자로 Keycloak 로그인 검증

Keycloak 연동에는 `cn=admin,dc=hdaic,dc=com` 대신 권한을 제한한
`cn=management,ou=services,dc=hdaic,dc=com` 계정을 사용한다. 연동 전에
management 계정의 조회 및 필요한 쓰기 권한을 별도로 검증한다.
