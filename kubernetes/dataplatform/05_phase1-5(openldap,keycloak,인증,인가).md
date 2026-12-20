# OpenLDAP · Keycloak 연동 및 FastAPI 인증/인가 실습 기록

## 1. 실습 목표와 전체 흐름

이번 실습에서는 Kubernetes의 OpenLDAP과 Keycloak을 연동하고, LDAP
사용자·그룹을 Keycloak으로 동기화한 뒤 FastAPI에서 Keycloak Access
Token(JWT)을 검증하고 API별 역할 기반 접근 제어(RBAC)를 수행했다.

``` text
사용자 → Keycloak 로그인 ↔ OpenLDAP
                    ↓
               Access Token
                    ↓
             FastAPI JWT 검증
                    ↓
          사용자/Client Role 추출
                    ↓
             API별 RBAC 검사
```

## 2. 실습 환경

  항목                    구성
  ----------------------- ----------------------------------------
  개발 환경               Windows + WSL2 Ubuntu + Docker Desktop
  Kubernetes              kind `k-cluster`, v1.34.0
  Namespace               `platform-auth`
  OpenLDAP Helm Release   `openldap`
  OpenLDAP Chart/App      `osixia/openldap` 0.4.1 / 2.6.15
  Keycloak                `quay.io/keycloak/keycloak:26.7.4`
  PostgreSQL              17.12
  FastAPI                 WSL 로컬 개발 환경
  JWT 라이브러리          PyJWT 2.15.1

### LDAP 식별 정보

  항목               값
  ------------------ ---------------------------------------------
  Base DN            `dc=hdaic,dc=com`
  사용자 OU          `ou=people,dc=hdaic,dc=com`
  그룹 OU            `ou=groups,dc=hdaic,dc=com`
  서비스 OU          `ou=services,dc=hdaic,dc=com`
  Keycloak Bind DN   `cn=management,ou=services,dc=hdaic,dc=com`
  LDAP 관리자 DN     `cn=admin,dc=hdaic,dc=com`

비밀번호, Secret 및 Access Token 원문은 이 문서에 포함하지 않는다.

## 3. OpenLDAP 설치 및 구성

OpenLDAP을 `platform-auth` Namespace에 Helm Release `openldap`으로
배포했다.

-   LDAP Base DN: `dc=hdaic,dc=com`
-   사용자/그룹/서비스 OU 구성
-   TLS 인증서 Secret: `openldap-tls`
-   Keycloak 신뢰용 CA ConfigMap: `openldap-ca`
-   LDAP 서비스 포트: 389, 636
-   PVC: 설정 1Gi, 데이터 2Gi, 백업 1Gi

Pod `openldap-0`은 2/2 Running을 확인했고, 관련 PVC는 모두 Bound 상태를
확인했다.

### LDAP 사용자

  속성        값
  ----------- ---------------------------------------
  DN          `uid=yoona,ou=people,dc=hdaic,dc=com`
  uid         `yoona`
  cn          `Yoona Kim`
  sn          `Kim`
  givenName   `Yoona`
  mail        `yoona@example.com`

### LDAP 서비스 계정 및 검증

Keycloak Bind 계정은 다음과 같다.

``` text
cn=management,ou=services,dc=hdaic,dc=com
```

Management 계정으로 StartTLS 연결 및 사용자/그룹 검색을 확인했다. 해당
계정의 LDAP ACL은 제한되어 있으므로 쓰기 권한이 있다고 가정하지 않는다.

`yoona` 사용자의 LDAP 비밀번호를 설정한 후 `ldapwhoami` 인증 성공을
확인했고, Management 계정으로 해당 사용자를 검색했다.

## 4. Keycloak 배포 및 LDAP User Federation

Keycloak 구성:

-   Namespace: `platform-auth`
-   이미지: `quay.io/keycloak/keycloak:26.7.4`
-   Realm: `hdaic`
-   Service: `keycloak:8080`
-   실행 모드: `start-dev`
-   PostgreSQL DB: `keycloak`
-   DB 계정: `keycloak_user`

OpenLDAP CA 인증서를 ConfigMap `openldap-ca`로 마운트했다.

``` text
/opt/keycloak/conf/truststores/openldap-ca.crt
```

`KC_TRUSTSTORE_PATHS` 환경 변수를 설정했다. Keycloak 관리자 콘솔은 다음
명령으로 로컬에 연결했다.

``` bash
kubectl port-forward -n platform-auth svc/keycloak 8080:8080
```

브라우저 주소: `http://localhost:8080`

### LDAP User Federation 설정

Keycloak Realm `hdaic`에서 LDAP Provider를 생성했다.

  -------------------------------------------------------------------------------------------
  설정                                값
  ----------------------------------- -------------------------------------------------------
  Vendor                              Other

  Connection URL                      `ldap://openldap.platform-auth.svc.cluster.local:389`

  StartTLS                            ON

  Connection Pooling                  OFF

  Truststore SPI                      Always

  Bind DN                             `cn=management,ou=services,dc=hdaic,dc=com`

  Edit Mode                           READ_ONLY

  Users DN                            `ou=people,dc=hdaic,dc=com`

  Username LDAP Attribute             `uid`

  RDN LDAP Attribute                  `uid`

  UUID LDAP Attribute                 `entryUUID`

  User Object Classes                 `inetOrgPerson, organizationalPerson`

  Search Scope                        Subtree

  Import Users                        ON

  Sync Registrations                  OFF
  -------------------------------------------------------------------------------------------

StartTLS와 Connection Pooling을 동시에 활성화할 수 없어 Connection
Pooling은 OFF로 설정했다.

### 사용자 동기화 및 로그인

1.  User Federation에서 `Synchronize all users` 실행
2.  Keycloak Users 화면에서 `yoona` 확인
3.  `yoona` 계정으로 Keycloak Account Console 로그인
4.  LDAP 비밀번호를 이용한 로그인 성공 확인

## 5. LDAP Group 및 Keycloak Group Mapper

LDAP 그룹 DN:

``` text
cn=data-platform-users,ou=groups,dc=hdaic,dc=com
```

그룹 속성:

``` text
objectClass: groupOfNames
cn: data-platform-users
member: uid=yoona,ou=people,dc=hdaic,dc=com
```

Management 계정으로 그룹 검색을 수행해 성공 및 엔트리 1개를 확인했다.

### Keycloak Group Mapper

  설정                             값
  -------------------------------- -----------------------------------
  LDAP Groups DN                   `ou=groups,dc=hdaic,dc=com`
  Group Name LDAP Attribute        `cn`
  Group Object Classes             `groupOfNames`
  Membership LDAP Attribute        `member`
  Membership Attribute Type        DN
  Membership User LDAP Attribute   `uid`
  Mode                             READ_ONLY
  User Groups Retrieve Strategy    `LOAD_GROUPS_BY_MEMBER_ATTRIBUTE`

`Sync LDAP Groups to Keycloak` 실행 후 Keycloak Groups에
`data-platform-users`가 표시되고 Members에 `yoona`가 포함된 것을
확인했다.

## 6. Keycloak Client 및 Client Role

### API Client

Client ID: `data-platform-api`

  설정                    값
  ----------------------- ----------------
  Protocol                OpenID Connect
  Client Authentication   OFF
  Authorization           OFF
  Standard Flow           OFF
  Direct Access Grants    OFF

Client Roles: - `admin` - `operator` - `viewer`

### 역할 매핑

  대상                          역할
  ----------------------------- ------------
  Group `data-platform-users`   `viewer`
  User `yoona`                  `operator`

따라서 `yoona`는 `viewer`, `operator` 역할을 보유하며 `admin`은 부여받지
않았다.

### 테스트용 OIDC Client

Client ID: `data-platform-test`

  설정                    값
  ----------------------- ---------------------------
  Client Authentication   OFF
  Standard Flow           ON
  Direct Access Grants    OFF
  Implicit Flow           OFF
  PKCE                    S256
  Valid Redirect URIs     `http://localhost:8081/*`
  Web Origins             `http://localhost:8081`

`data-platform-test`는 로그인 테스트용 Client이고, `data-platform-api`는
API Audience 및 Client Role의 기준이 되는 Client다.

## 7. OIDC 및 JWT 발급 검증

### OIDC Discovery

``` bash
curl -s http://localhost:8080/realms/hdaic/.well-known/openid-configuration
```

응답에서 다음 값을 확인했다.

``` json
{
  "issuer": "http://localhost:8080/realms/hdaic",
  "authorization_endpoint": "http://localhost:8080/realms/hdaic/protocol/openid-connect/auth",
  "token_endpoint": "http://localhost:8080/realms/hdaic/protocol/openid-connect/token"
}
```

### PKCE 로그인 스크립트

파일: `infrastructure/keycloak/test_oidc.py`

Python 표준 라이브러리로 다음 절차를 구현했다.

1.  PKCE Code Verifier 및 SHA-256 Code Challenge 생성
2.  State 생성
3.  Keycloak Authorization Endpoint로 브라우저 로그인 요청
4.  로컬 Callback 서버에서 Authorization Code 수신
5.  Code Verifier와 Authorization Code를 Token Endpoint에 전달
6.  Access Token 수신 및 JWT Payload 로컬 디코딩

이 스크립트의 Payload 디코딩은 내용 확인용이며 서명 검증을 수행하지
않는다. 실제 서명 검증은 FastAPI에서 수행한다.

### 확인된 JWT Claim

  Claim                                       값
  ------------------------------------------- --------------------------------------
  `iss`                                       `http://localhost:8080/realms/hdaic`
  `aud`                                       `data-platform-api`, `account`
  `azp`                                       `data-platform-test`
  `preferred_username`                        `yoona`
  `resource_access.data-platform-api.roles`   `viewer`, `operator`

`azp`는 토큰을 요청한 Client를 나타내고, `aud`는 토큰의 대상 서비스를
나타낸다.

JWKS Endpoint:

``` text
http://localhost:8080/realms/hdaic/protocol/openid-connect/certs
```

JWKS 조회로 공개키가 제공되는 것을 확인했다.

### Access Token 파일 저장

테스트 스크립트를 수정해 Access Token을 다음 파일에 저장했다.

``` text
api/.access_token
```

파일 권한 확인 결과:

``` text
-rw------- ... api/.access_token
```

권한은 `600`이다. `.gitignore`에 다음 항목을 추가해야 한다.

``` gitignore
api/.access_token
api/.venv/
__pycache__/
*.pyc
```

토큰은 민감한 인증 자격 증명이므로 Git에 커밋하거나 외부에 노출하지
않는다.

## 8. FastAPI 구현

### 프로젝트 구조

``` text
data-platform/
├── infrastructure/
│   └── keycloak/
│       └── test_oidc.py
└── api/
    ├── .env
    ├── .access_token
    ├── requirements.txt
    └── app/
        ├── __init__.py
        ├── main.py
        ├── core/
        │   ├── __init__.py
        │   └── security.py
        ├── dependencies/
        │   ├── __init__.py
        │   └── auth.py
        └── routers/
            ├── __init__.py
            └── data.py
```

### 환경 변수: `api/.env`

``` dotenv
KEYCLOAK_ISSUER=http://localhost:8080/realms/hdaic
KEYCLOAK_JWKS_URL=http://localhost:8080/realms/hdaic/protocol/openid-connect/certs
KEYCLOAK_API_AUDIENCE=data-platform-api
```

이 설정은 WSL에서 FastAPI를 직접 실행하고 Keycloak을 localhost:8080으로
포트 포워딩하는 개발 환경 기준이다.

### JWT 검증: `api/app/core/security.py`

``` python
import os
import jwt
from jwt import PyJWKClient
from dotenv import load_dotenv

load_dotenv()

KEYCLOAK_ISSUER = os.getenv("KEYCLOAK_ISSUER")
KEYCLOAK_JWKS_URL = os.getenv("KEYCLOAK_JWKS_URL")
KEYCLOAK_API_AUDIENCE = os.getenv("KEYCLOAK_API_AUDIENCE")

if not all([KEYCLOAK_ISSUER, KEYCLOAK_JWKS_URL, KEYCLOAK_API_AUDIENCE]):
    raise RuntimeError("Keycloak environment variables are missing")

jwks_client = PyJWKClient(
    KEYCLOAK_JWKS_URL,
    cache_jwk_set=True,
    lifespan=300,
)

def verify_access_token(token: str) -> dict:
    try:
        signing_key = jwks_client.get_signing_key_from_jwt(token)
        payload = jwt.decode(
            token,
            signing_key.key,
            algorithms=["RS256"],
            issuer=KEYCLOAK_ISSUER,
            audience=KEYCLOAK_API_AUDIENCE,
            options={"require": ["exp", "iat", "sub", "iss"]},
        )
        return payload
    except jwt.PyJWTError as exc:
        raise ValueError("Invalid access token") from exc
    except Exception as exc:
        raise ValueError("Unable to retrieve Keycloak signing key") from exc
```

검증 항목: - JWKS 공개키 기반 서명 검증 - 허용 알고리즘 `RS256` - Issuer
검증 - Audience 검증 - `exp`, `iat`, `sub`, `iss` 필수 Claim 확인

### 인증 및 인가 Dependency: `api/app/dependencies/auth.py`

``` python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

from app.core.security import verify_access_token

bearer_scheme = HTTPBearer(auto_error=False)

def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(bearer_scheme),
):
    if credentials is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Bearer token is required",
            headers={"WWW-Authenticate": "Bearer"},
        )

    if credentials.scheme.lower() != "bearer":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication scheme",
            headers={"WWW-Authenticate": "Bearer"},
        )

    try:
        payload = verify_access_token(credentials.credentials)
    except ValueError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired access token",
            headers={"WWW-Authenticate": "Bearer"},
        )

    client_roles = (
        payload.get("resource_access", {})
        .get("data-platform-api", {})
        .get("roles", [])
    )

    return {
        "user_id": payload.get("sub"),
        "username": payload.get("preferred_username"),
        "email": payload.get("email"),
        "roles": client_roles,
        "claims": payload,
    }

def require_roles(*required_roles: str):
    def role_checker(
        current_user: dict = Depends(get_current_user),
    ):
        user_roles = set(current_user.get("roles", []))
        if not user_roles.intersection(required_roles):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail={
                    "message": "Insufficient permissions",
                    "required_roles": list(required_roles),
                    "user_roles": list(user_roles),
                },
            )
        return current_user
    return role_checker
```

현재 `require_roles("viewer", "admin")`처럼 여러 역할을 전달하면 그중
하나 이상을 보유할 때 허용하는 OR 방식이다. AND 정책이 필요하면 별도
구현이 필요하다.

### API Router: `api/app/routers/data.py`

``` python
from fastapi import APIRouter, Depends
from app.dependencies.auth import get_current_user, require_roles

router = APIRouter(prefix="/api", tags=["Data Platform API"])

@router.get("/data")
def get_data(user: dict = Depends(require_roles("viewer"))):
    return {
        "message": "Data access allowed",
        "user": user["username"],
        "roles": user["roles"],
    }

@router.post("/pipeline/run")
def run_pipeline(user: dict = Depends(require_roles("operator"))):
    return {
        "message": "Pipeline execution allowed",
        "user": user["username"],
        "roles": user["roles"],
        "status": "started",
    }

@router.delete("/users/{user_id}")
def delete_user(user_id: str, user: dict = Depends(require_roles("admin"))):
    return {
        "message": "User deletion allowed",
        "target_user": user_id,
        "requested_by": user["username"],
    }

@router.get("/me")
def get_me(user: dict = Depends(get_current_user)):
    return {
        "user_id": user["user_id"],
        "username": user["username"],
        "email": user["email"],
        "roles": user["roles"],
    }
```

### 진입점: `api/app/main.py`

``` python
from fastapi import FastAPI
from app.routers.data import router as data_router

app = FastAPI(
    title="Data Platform API",
    description="Keycloak JWT Authentication and RBAC Demo",
    version="1.0.0",
)

app.include_router(data_router)

@app.get("/health")
def health_check():
    return {
        "status": "healthy",
        "service": "data-platform-api",
    }
```

## 9. 서버 실행 및 API 검증

Keycloak 포트 포워딩:

``` bash
kubectl port-forward -n platform-auth svc/keycloak 8080:8080
```

FastAPI 실행:

``` bash
cd ~/data-platform/api
source .venv/bin/activate
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Swagger UI: `http://localhost:8000/docs`

### 실제 테스트 결과

  테스트           요청                        실제 결과
  ---------------- --------------------------- ------------------
  Health Check     `GET /health`               200 OK
  사용자 조회      `GET /api/me` + 유효 토큰   200 OK
  viewer API       `GET /api/data`             200 OK
  operator API     `POST /api/pipeline/run`    200 OK
  admin API        `DELETE /api/users/123`     403 Forbidden
  토큰 없는 요청   `GET /api/me`               401 Unauthorized

`GET /api/me`의 실제 응답:

``` json
{
  "user_id": "86bca158-7800-4eb0-9c1c-d8cadcc2c803",
  "username": "yoona",
  "email": "yoona@example.com",
  "roles": ["viewer", "operator"]
}
```

역할별 API 테스트의 실제 결과: - viewer 역할 API: 200 - operator 역할
API: 200 - admin 역할 API: 403

admin API 응답:

``` json
{
  "detail": {
    "message": "Insufficient permissions",
    "required_roles": ["admin"],
    "user_roles": ["viewer", "operator"]
  }
}
```

토큰 없는 요청의 실제 결과: - HTTP 401 Unauthorized -
`WWW-Authenticate: Bearer` - 응답:
`{"detail":"Bearer token is required"}`

## 10. 인증(Authentication)과 인가(Authorization)

### 인증(Authentication)

사용자가 누구인지 확인하는 과정이다.

1.  사용자가 Keycloak 로그인 화면에서 인증한다.
2.  Keycloak은 LDAP 사용자 저장소를 통해 사용자를 확인한다.
3.  Keycloak이 Access Token(JWT)을 발급한다.
4.  FastAPI가 JWKS 공개키로 JWT 서명을 검증한다.
5.  Issuer, Audience, 만료 시간 등 Claim을 확인한다.

### 인가(Authorization)

인증된 사용자가 특정 API를 실행할 권한이 있는지 확인하는 과정이다.

1.  FastAPI가 JWT의 `resource_access.data-platform-api.roles`에서 Client
    Role을 추출한다.
2.  Endpoint에 선언된 `require_roles()`가 요구 역할을 확인한다.
3.  필요한 역할이 있으면 요청을 허용한다.
4.  인증은 성공했지만 역할이 없으면 403을 반환한다.

  HTTP 코드   의미           실습 사례
  ----------- -------------- -----------------------------------
  200         OK             인증 및 인가 성공
  401         Unauthorized   토큰 누락 또는 유효하지 않은 토큰
  403         Forbidden      인증 성공, 권한 부족

## 11. 운영 환경 적용 전 주의사항

### 11.1 Kubernetes 내부 통신과 Issuer

현재 `.env`의 Issuer와 JWKS 주소는 `localhost:8080`이다. 이는 WSL에서
FastAPI를 직접 실행하고 Keycloak을 포트 포워딩한 개발 환경에 한정된다.

FastAPI를 Kubernetes Pod 안에서 실행하면 `localhost`는 Keycloak이 아니라
FastAPI Pod 자신을 가리킨다. 따라서 Keycloak Service DNS를 통한 JWKS
접근 경로를 구성해야 한다.

단, JWT의 `iss`는 토큰 발급 시 기록된 Issuer와 일치해야 한다. FastAPI의
Issuer 환경 변수만 내부 Service 주소로 바꾸면 기존 토큰의 Issuer 검증이
실패할 수 있다. Keycloak의 외부/내부 hostname, backchannel 설정, 토큰
Issuer 및 JWKS 접근 주소를 함께 설계해야 한다.

### 11.2 오류 처리 개선

현재 구현은 JWT 오류와 JWKS 조회 관련 일반 예외를 `ValueError`로
변환한다. 운영 환경에서는 다음을 구분하는 것이 바람직하다.

-   잘못된 서명, 만료, Issuer/Audience 불일치: 401
-   Keycloak/JWKS 네트워크 장애: 서비스 가용성 오류(예: 503)
-   인증된 사용자의 권한 부족: 403

### 11.3 보안 및 운영 보완

-   HTTPS 적용
-   Access Token을 로그에 기록하지 않도록 처리
-   `.env`, `.access_token`, Secret을 Git에서 제외
-   Kubernetes Secret 또는 적절한 Secret 관리 시스템 사용
-   CORS 허용 Origin 최소화
-   API 감사 로그 구성
-   JWT 알고리즘 및 필수 Claim 검증 정책 명시
-   JWKS 캐시 및 Key Rotation 동작 검증
-   운영 환경에 적합한 Keycloak 설정 적용 (`start-dev` 제거)
-   LDAP 계정 권한 최소화
-   실제 데이터 변경 API에 트랜잭션 및 감사 로직 적용

## 12. 완료 범위 및 다음 확장 과제

### 완료

-   OpenLDAP 설치 및 LDAP 사용자/그룹 구성
-   Keycloak 설치 및 PostgreSQL 연동
-   LDAP User Federation 및 사용자 동기화
-   LDAP 그룹 및 Group Mapper 동기화
-   Keycloak Client 및 Client Role 구성
-   PKCE 기반 OIDC 로그인 및 JWT 발급
-   FastAPI JWT 서명/Claim 검증
-   사용자 인증 Dependency
-   API별 RBAC 적용
-   200 / 401 / 403 응답 검증

### 다음 확장 과제

1.  Keycloak Issuer 및 내부/외부 네트워크 주소 설계
2.  FastAPI 컨테이너 이미지 생성 및 Kubernetes 배포
3.  Kubernetes Secret을 통한 설정/자격 증명 주입
4.  여러 역할 AND/OR 정책 및 그룹 기반 권한 모델 확장
5.  Refresh Token, 로그아웃 및 세션 정책 검토
6.  API 감사 로그 및 보안 이벤트 모니터링
7.  운영 환경용 Keycloak 설정 및 TLS 구성

## 부록. 주요 주소

  -----------------------------------------------------------------------------------------------------------
  목적                                주소
  ----------------------------------- -----------------------------------------------------------------------
  Keycloak Admin Console              `http://localhost:8080`

  OIDC Discovery                      `http://localhost:8080/realms/hdaic/.well-known/openid-configuration`

  JWKS                                `http://localhost:8080/realms/hdaic/protocol/openid-connect/certs`

  FastAPI Health                      `http://localhost:8000/health`

  FastAPI Swagger UI                  `http://localhost:8000/docs`

  사용자 조회                         `http://localhost:8000/api/me`

  Data API                            `http://localhost:8000/api/data`
  -----------------------------------------------------------------------------------------------------------

문서에는 이번 실습에서 확인한 설정과 실제 테스트 결과를 기록했다.
비밀번호, Secret 값 및 Access Token 원문은 포함하지 않았다.
