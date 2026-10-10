# Kafka → Spark → Iceberg → MinIO 핵심 연결 구조

## 1. 전체 구조

```text
Python Producer
    │ 이벤트(JSON) 발행
    ▼
Kafka (usage-events 토픽)
    │ 이벤트 스트림 제공
    ▼
Spark Structured Streaming
    │ JSON 파싱 및 데이터 가공
    ▼
Iceberg 테이블 (local.usage_db.usage_events)
    │ 데이터 파일·메타데이터 관리
    ▼
MinIO (s3a://warehouse/)
    ├── data/      : 실제 Parquet 데이터
    └── metadata/  : 테이블 메타데이터 및 스냅샷 정보
```

- **Kafka**: 이벤트를 전달하고 토픽에 보관합니다.
- **Spark**: Kafka 이벤트를 읽어 파싱·변환·집계합니다.
- **Iceberg**: 테이블 스키마, 스냅샷, 데이터 파일 참조를 관리합니다.
- **MinIO**: Parquet 파일과 Iceberg 메타데이터 파일을 저장합니다.

> 핵심: Kafka는 전달하고, Spark는 처리하고, Iceberg는 테이블을 관리하고, MinIO는 파일을 저장합니다.

## 2. 단계별 핵심 코드

예시 이벤트:

```json
{
  "event_id": "evt-001",
  "user_id": "user-01",
  "event_type": "login",
  "amount": 100
}
```

### 2.1 Python Producer → Kafka

```python
import json
from kafka import KafkaProducer

producer = KafkaProducer(
    bootstrap_servers="kafka:9092",
    value_serializer=lambda v: json.dumps(v).encode("utf-8"),
)

event = {
    "event_id": "evt-001",
    "user_id": "user-01",
    "event_type": "login",
    "amount": 100,
}

producer.send("usage-events", value=event).get()
producer.close()
```

핵심 코드:

```python
producer.send("usage-events", value=event)
```

- `usage-events`: Kafka 토픽 이름
- `value_serializer`: Python 딕셔너리를 JSON 바이트로 직렬화
- `kafka:9092`: Docker Compose 네트워크 내부에서 사용하는 Kafka 주소

### 2.2 Kafka → Spark

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, from_json
from pyspark.sql.types import (
    StructType, StructField, StringType, IntegerType
)

spark = SparkSession.builder.appName("UsageEventPipeline").getOrCreate()

schema = StructType([
    StructField("event_id", StringType()),
    StructField("user_id", StringType()),
    StructField("event_type", StringType()),
    StructField("amount", IntegerType()),
])

events = (
    spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", "kafka:9092")
    .option("subscribe", "usage-events")
    .option("startingOffsets", "earliest")
    .load()
)

parsed = (
    events
    .select(from_json(col("value").cast("string"), schema).alias("data"))
    .select("data.*")
    .filter(col("event_id").isNotNull())
)
```

핵심 코드:

```python
spark.readStream.format("kafka")
```

- Kafka Connector가 Kafka 메시지를 Spark로 전달합니다.
- Kafka의 `value`는 바이트이므로 문자열로 변환한 뒤 `from_json()`으로 컬럼을 추출합니다.
- Spark 실행 환경에는 Spark 버전과 호환되는 Kafka Connector가 필요합니다.

### 2.3 Spark → Iceberg

먼저 Spark 세션에 Iceberg 카탈로그를 설정합니다. 다음은 Hadoop 카탈로그 설정 예시입니다.

```python
spark = (
    SparkSession.builder
    .appName("UsageEventPipeline")
    .config(
        "spark.sql.extensions",
        "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions"
    )
    .config(
        "spark.sql.catalog.local",
        "org.apache.iceberg.spark.SparkCatalog"
    )
    .config("spark.sql.catalog.local.type", "hadoop")
    .config(
        "spark.sql.catalog.local.warehouse",
        "s3a://warehouse/"
    )
    .getOrCreate()
)
```

> 위 설정은 Iceberg 카탈로그의 예시입니다. MinIO 연결을 위해 S3A 엔드포인트·인증·경로 방식 설정과 필요한 JAR도 구성해야 합니다.

테이블 생성:

```sql
CREATE NAMESPACE IF NOT EXISTS local.usage_db;

CREATE TABLE IF NOT EXISTS local.usage_db.usage_events (
    event_id STRING,
    user_id STRING,
    event_type STRING,
    amount INT
)
USING iceberg;
```

데이터 기록 예시:

```python
batch_df.writeTo("local.usage_db.usage_events").append()
```

핵심 코드:

```python
writeTo("local.usage_db.usage_events").append()
```

Spark DataFrame을 Iceberg 테이블에 추가합니다. 실제 스트리밍에서는 `foreachBatch()` 안에서 마이크로배치 DataFrame을 기록할 수 있습니다.

```python
def write_to_iceberg(batch_df, batch_id):
    batch_df.writeTo("local.usage_db.usage_events").append()

query = (
    parsed.writeStream
    .foreachBatch(write_to_iceberg)
    .option(
        "checkpointLocation",
        "s3a://warehouse/checkpoints/usage-events"
    )
    .start()
)

query.awaitTermination()
```

운영 환경에서는 재시도 시 중복 기록이 생기지 않도록 이벤트 ID 또는 배치 ID를 이용한 멱등성 전략도 검토합니다. 체크포인트 경로는 데이터 테이블 경로와 구분해 관리하는 것이 좋습니다.

### 2.4 Iceberg → MinIO

Iceberg Warehouse를 MinIO 버킷에 연결하는 예시:

```python
.config(
    "spark.sql.catalog.local.warehouse",
    "s3a://warehouse/"
)
```

개념적인 저장 구조:

```text
MinIO
└── warehouse/
    └── usage_db/
        └── usage_events/
            ├── data/
            │   └── *.parquet
            └── metadata/
                ├── *.metadata.json
                ├── snap-*.avro
                ├── manifest-*.avro
                └── ...
```

| 파일 | 역할 |
|---|---|
| `*.parquet` | 실제 이벤트 데이터 |
| `*.metadata.json` | 테이블 스키마, 현재 스냅샷 등 테이블 관리 정보 |
| `snap-*.avro` | 스냅샷에서 참조하는 매니페스트 목록 |
| `manifest-*.avro` | 데이터 파일의 경로와 크기 등 파일 메타데이터 |

실제 파일명과 디렉터리 구성은 Iceberg 버전 및 쓰기 작업에 따라 달라질 수 있습니다.

**중요한 구분:** Spark는 MinIO에 직접 파일을 쓸 수도 있습니다. 하지만 Iceberg 테이블로 기록하면 Iceberg가 파일을 테이블의 일부로 추적하고 스냅샷을 관리합니다.

## 3. 단계별 연결 코드 요약

| 단계 | 핵심 코드 | 역할 |
|---|---|---|
| Producer → Kafka | `producer.send("usage-events", value=event)` | 이벤트 발행 |
| Kafka → Spark | `spark.readStream.format("kafka")` | 이벤트 스트림 읽기 |
| Spark → Iceberg | `batch_df.writeTo("local.usage_db.usage_events").append()` | 테이블에 데이터 추가 |
| Iceberg → MinIO | `s3a://warehouse/` | 데이터·메타데이터 파일 저장 위치 |

## 4. 실행 및 검증

### Kafka 토픽 확인

```bash
docker compose exec kafka \
  /opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server kafka:9092 \
  --list
```

`usage-events` 토픽이 있는지 확인합니다.

### Iceberg 테이블 확인

Spark SQL에서 실행합니다.

```sql
SHOW NAMESPACES IN local;
SHOW TABLES IN local.usage_db;

SELECT *
FROM local.usage_db.usage_events
LIMIT 10;
```

### MinIO 파일 확인

MinIO 콘솔에서 `warehouse` 버킷의 `usage_db/usage_events/` 경로를 확인합니다. 데이터 파일과 메타데이터 파일이 생성되었는지 살펴봅니다.

## 5. 기억할 핵심

- **Kafka**: 이벤트 전달 및 토픽 보관
- **Spark**: 데이터 읽기·파싱·변환
- **Iceberg**: 테이블 스키마·스냅샷·파일 참조 관리
- **MinIO**: 실제 파일 저장

전체 흐름은 **이벤트 발행 → 스트림 처리 → 테이블 기록 → 오브젝트 스토리지에 파일 저장**입니다.
