# Dockerfile로 이해하는 JAR 핵심 개념

## 1. JAR란?

**JAR(Java ARchive)는 Java 프로그램의 클래스와 리소스를 묶은 라이브러리 파일**입니다.

Spark는 JVM 위에서 실행되므로, Kafka·Iceberg·MinIO 같은 외부 시스템과 연동하려면 해당 기능을 제공하는 JAR가 필요할 수 있습니다.

## 2. Dockerfile에서 JAR를 설치하는 이유

```dockerfile
FROM apache/spark:3.5.7

RUN curl -fL \
    https://repo1.maven.org/maven2/.../library.jar \
    -o /opt/spark/jars/library.jar
```

이 작업은 다음 순서로 진행됩니다.

1. Spark 3.5.7 기본 이미지를 가져옵니다.
2. Maven 저장소에서 필요한 JAR를 다운로드합니다.
3. Spark가 라이브러리를 읽을 수 있는 `/opt/spark/jars/`에 저장합니다.
4. 컨테이너 실행 시 Spark가 해당 클래스를 로드해 기능을 사용합니다.

Docker 이미지 빌드 시 JAR를 포함하므로, 해당 이미지로 컨테이너를 다시 만들어도 라이브러리가 유지됩니다.

## 3. 주요 JAR와 역할

| JAR | 역할 | 연결 |
|---|---|---|
| `spark-sql-kafka-0-10_2.12` | Spark의 Kafka 데이터 소스 제공 | Kafka ↔ Spark |
| `spark-token-provider-kafka-0-10_2.12` | Kafka 인증 토큰 관련 기능 지원 | Kafka ↔ Spark |
| `kafka-clients` | Kafka 브로커와 통신 | Kafka ↔ Spark |
| `iceberg-spark-runtime-3.5_2.12` | Spark와 Iceberg 테이블 연동 | Spark ↔ Iceberg |
| `hadoop-aws` | Hadoop S3A 파일 시스템 제공 | Spark ↔ MinIO |
| `aws-java-sdk-bundle` | S3 API 접근 기능 지원 | Spark ↔ MinIO |
| `commons-pool2` | 객체 풀 기능 제공. 일부 의존성에서 사용 | 지원 라이브러리 |

### Kafka 연결

```python
spark.readStream.format("kafka")
```

Spark Kafka Connector가 Kafka 토픽을 읽고 쓰는 기능을 제공합니다. `kafka-clients`는 실제 Kafka 브로커 통신을 담당합니다.

### Iceberg 연결

```python
batch_df.writeTo(
    "local.usage_db.usage_events"
).append()
```

Iceberg Runtime은 Spark가 Iceberg 테이블을 인식하고 데이터를 읽고 쓰도록 지원합니다. 실제 파일 저장은 MinIO 같은 스토리지가 담당합니다.

### MinIO 연결

```text
s3a://warehouse/
```

`hadoop-aws`와 호환되는 AWS SDK가 S3A를 통한 MinIO 접근을 지원합니다. 이 경로는 MinIO의 `warehouse` 버킷을 가리키는 예시입니다.

엔드포인트, 인증 정보, path-style access 등의 설정도 별도로 필요합니다.

## 4. 버전 호환성

현재 Dockerfile의 주요 버전은 다음과 같습니다.

| 설정 | 의미 |
|---|---|
| Spark `3.5.7` | Spark 실행 엔진 버전 |
| Scala `2.12` | 관련 JAR의 Scala 바이너리 버전 |
| Iceberg `1.11.0` | Iceberg 버전 |
| Hadoop AWS `3.3.4` | S3A 라이브러리 버전 |
| AWS SDK `1.12.262` | S3 접근 의존성 버전 |
| Kafka Connector `3.5.7` | Spark 3.5.7 계열용 Connector |
| Kafka Client `3.4.1` | Kafka 클라이언트 라이브러리 버전 |

JAR는 파일이 존재하는 것만으로 충분하지 않습니다. Spark·Scala·Hadoop 및 관련 라이브러리 버전이 서로 호환되어야 합니다.

## 5. JAR와 Python 패키지의 차이

Dockerfile의 다음 코드는 Python 패키지를 설치합니다.

```dockerfile
COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt
```

| 구분 | 설치 방식 | 예시 |
|---|---|---|
| Java 라이브러리 | JAR 다운로드 | Iceberg Runtime, Kafka Connector |
| Python 라이브러리 | `pip install` | `kafka-python`, `minio` |

예를 들어 Python Producer는 `kafka-python`을 사용할 수 있지만, Spark에서 `format("kafka")`를 사용하려면 Spark용 Kafka Connector JAR가 필요합니다.

## 6. 핵심 요약

- **JAR**: Spark JVM에 기능을 추가하는 Java 라이브러리
- **Kafka Connector**: Spark와 Kafka 연결
- **Iceberg Runtime**: Spark와 Iceberg 테이블 연결
- **Hadoop AWS + AWS SDK**: Spark와 MinIO 연결
- **Dockerfile**: 필요한 JAR를 이미지에 포함해 일관된 실행 환경 구성
- **버전 관리**: 라이브러리 간 호환성을 확인하고 중복·충돌을 방지

즉, 이 Dockerfile은 **Spark가 Kafka에서 이벤트를 읽고, Iceberg 테이블을 관리하며, MinIO에 데이터를 저장할 수 있도록 실행 환경을 구성**합니다.
