# Python 자료형의 JSON 변환과 normalize() 함수의 역할

## 1. 개요

Python에서 사용하는 Dictionary, List 등의 자료형을 JSON으로 변환하는 이유는 서로 다른 프로그램이나 시스템 간에 데이터를 원활하게 주고받기 위해서이다. JSON(JavaScript Object Notation)은 Python뿐 아니라 JavaScript, Java 등 다양한 프로그래밍 언어에서 지원하는 공통 데이터 형식이다.

## 2. Python 자료형을 JSON으로 변환하는 이유

Python 객체는 프로그램 내부에서 데이터를 처리하는 데 편리하지만, 다른 시스템과 데이터를 교환할 때는 공통으로 이해할 수 있는 형식이 필요하다.

주요 활용 사례는 다음과 같다.

- **API 통신:** FastAPI 백엔드와 Next.js 프런트엔드 간 데이터 전달
- **이벤트 전달:** Kafka Producer와 Consumer 간 메시지 교환
- **데이터 저장 및 교환:** JSON 파일 저장 및 서로 다른 시스템 간 데이터 공유

예를 들어 Python Dictionary는 `json.dumps()`를 통해 JSON 문자열로 변환할 수 있으며, 수신 측에서는 `json.loads()`를 사용해 다시 Python 자료형으로 복원할 수 있다.

## 3. normalize() 함수의 사용 이유

`json.dumps()`는 모든 Python 객체를 JSON으로 변환할 수 없다. 특히 `datetime`, `Decimal`, Spark의 `Row` 객체 등은 직접 직렬화할 수 없어 오류가 발생할 수 있다.

`normalize()` 함수는 이러한 객체를 JSON으로 표현할 수 있는 자료형으로 미리 변환한다.

| 입력 자료형 | 변환 결과 |
|---|---|
| `datetime`, `date` | 문자열 |
| `Decimal` | `float` |
| Spark `Row` | Dictionary |
| Dictionary 내부 값 | 재귀적으로 변환 |
| List, Tuple | List |
| `NaN`, `Infinity` | `None` |

또한 Dictionary나 List 안에 여러 자료형이 중첩되어 있어도 재귀적으로 처리하므로 데이터 전체를 일관된 형태로 변환할 수 있다.

단, `Decimal`을 `float`으로 변환하면 정밀도가 손실될 수 있으므로 정밀 수치가 중요한 경우 별도의 변환 정책이 필요하다.

## 4. 처리 과정

일반적인 JSON 데이터 변환 과정은 다음과 같다.

1. **데이터 생성:** Python 또는 Spark에서 데이터 조회
2. **자료형 정규화:** `normalize()`로 JSON 호환 자료형 변환
3. **직렬화:** `json.dumps()`로 JSON 문자열 생성
4. **전송:** Kafka 메시지 또는 API 응답으로 전달
5. **역직렬화:** 수신 측에서 `json.loads()`로 Python 자료형 복원

## 5. 결론

Python 자료형의 JSON 변환은 서로 다른 시스템 간 데이터 교환을 위한 과정이다. `normalize()` 함수는 JSON에서 직접 지원하지 않는 Python 객체를 사전에 변환하여 직렬화 오류를 줄이고, 중첩된 데이터까지 일관된 형식으로 처리하도록 돕는다.

따라서 **`normalize()`는 데이터의 JSON 변환을 준비하는 함수이고, `json.dumps()`는 실제 JSON 문자열을 생성하는 함수**라는 점이 핵심이다.

## 샘플 코드
```python
import math
from datetime import date, datetime
from decimal import Decimal


def normalize(value):
    """
    다양한 Python 객체를 JSON 직렬화가 가능한 자료형으로 변환한다.

    주요 처리:
    1. Spark Row 객체를 Dictionary로 변환
    2. 날짜 및 시간 객체를 문자열로 변환
    3. Decimal을 float으로 변환
    4. Dictionary 내부의 값을 재귀적으로 변환
    5. List와 Tuple 내부의 값을 재귀적으로 변환
    6. JSON 기본 자료형 및 특수한 실수 값을 처리
    7. 그 외 객체는 문자열로 변환
    """

    # --------------------------------------------------
    # 1단계: Spark Row와 같이 asDict() 메서드가 있는 객체 처리
    # --------------------------------------------------
    # Spark DataFrame의 Row 객체는 일반적인 Dictionary가 아니므로
    # asDict(recursive=True)를 사용하여 Dictionary로 변환한다.
    # recursive=True는 내부에 중첩된 Row 객체도 함께 변환한다.
    # 변환된 Dictionary는 normalize()를 다시 호출하여 추가 처리한다.
    if hasattr(value, "asDict"):
        return normalize(value.asDict(recursive=True))

    # --------------------------------------------------
    # 2단계: 날짜 및 시간 객체 처리
    # --------------------------------------------------
    # date와 datetime 객체는 JSON에서 직접 지원하지 않는다.
    # isoformat()을 사용하여 ISO 8601 형식의 문자열로 변환한다.
    # 예: date(2026, 10, 10) -> "2026-10-10"
    # 예: datetime(2026, 10, 10, 12, 30)
    #     -> "2026-10-10T12:30:00"
    if isinstance(value, (datetime, date)):
        return value.isoformat()

    # --------------------------------------------------
    # 3단계: Decimal 객체 처리
    # --------------------------------------------------
    # Decimal은 금융 데이터나 정밀한 수치 계산에 사용될 수 있다.
    # JSON 기본 자료형으로 직접 직렬화하기 어려우므로 float으로 변환한다.
    # 주의: float 변환 시 소수점 정밀도가 손실될 수 있다.
    if isinstance(value, Decimal):
        return float(value)

    # --------------------------------------------------
    # 4단계: Dictionary 처리
    # --------------------------------------------------
    # Dictionary의 모든 키와 값을 순회한다.
    # 키는 JSON 객체에서 사용할 수 있도록 문자열로 변환하고,
    # 값은 normalize()를 다시 호출하여 내부 객체까지 재귀적으로 처리한다.
    # 예: {1: Decimal("10.5")} -> {"1": 10.5}
    if isinstance(value, dict):
        return {str(k): normalize(v) for k, v in value.items()}

    # --------------------------------------------------
    # 5단계: List와 Tuple 처리
    # --------------------------------------------------
    # 컬렉션 내부의 각 요소에 normalize()를 적용한다.
    # JSON 배열은 List 형태이므로 Tuple도 List로 변환한다.
    # 내부에 Dictionary, 날짜, Decimal 등이 있어도 재귀적으로 처리한다.
    if isinstance(value, (list, tuple)):
        return [normalize(v) for v in value]

    # --------------------------------------------------
    # 6단계: JSON 기본 자료형 및 특수한 실수 처리
    # --------------------------------------------------
    # None, 문자열, 정수, 실수, 불리언은 JSON에서 지원하는 기본 자료형이다.
    # 단, float의 NaN과 양·음의 무한대는 표준 JSON에서 허용되지 않으므로
    # math.isfinite()로 검사하여 None으로 변환한다.
    # Python의 None은 JSON으로 직렬화될 때 null이 된다.
    # 예: float("nan") -> None -> JSON null
    if value is None or isinstance(value, (str, int, float, bool)):
        if isinstance(value, float) and not math.isfinite(value):
            return None
        return value

    # --------------------------------------------------
    # 7단계: 그 외 처리할 수 없는 객체
    # --------------------------------------------------
    # 위의 조건에 해당하지 않는 객체는 문자열로 변환한다.
    # JSON 직렬화 오류를 줄이는 데 도움이 되지만,
    # 원래 객체의 자료형이나 구조는 유지되지 않는다.
    return str(value)
```
