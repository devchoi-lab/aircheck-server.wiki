# ADR: DataResult<T> 도입 후 롤백

## 상태
기각 (2026-11-04)

> **참고 (2026-11-11)**
> - 이 기록이 기각한 것은 응답 모델의 **속성을 `DataResult<T>`로 감싸는 구조**다. 포트·유스케이스 경계에서 `kotlin.Result`를 쓰는 것은 별개이고 현재 사용 중이다 (#124, #125).
> - 본문의 타입 이름은 당시 이름이다. 현재는 `CombinedWeatherResult` → `CombinedWeather`, `KmaWeatherResponse` → `KmaWeather`, `AirQualityResponse` → `AirQuality` (#126).

## 관련 링크
- 이슈: https://github.com/devchoi-lab/aircheck-server/issues/112
- PR: https://github.com/devchoi-lab/aircheck-server/pull/115

## 문제
`CombinedWeatherResult`에서 `kmaWeather`, `airQuality`가 실패하면 `null`로만 내려와서 실패 원인을 추적하기 어려웠다. `errors: List<DataError>`로 에러를 수집했지만, 데이터와 에러가 분리되어 느슨하게 연결되는 문제가 있었다.

## 시도한 방법
`DataResult<T>` sealed class를 만들어 `Success<T>(data)` / `Failure(error)`로 각 필드에 성공/실패 정보를 co-locate.

```kotlin
sealed class DataResult<out T> {
    data class Success<T>(val data: T) : DataResult<T>()
    data class Failure(val error: DataError) : DataResult<Nothing>()
}

data class CombinedWeatherResult(
    val kmaWeather: DataResult<KmaWeatherResponse>,
    val airQuality: DataResult<AirQualityResponse>
)
```

`KmaWeatherResponse`는 3개 독립 API의 조합이므로, 하나 실패해도 전체를 Failure로 만들면 안 됨. 이를 해결하기 위해 내부 필드도 `DataResult`로 감쌌고, 결과적으로 DataResult 중첩이 발생.

```
CombinedWeatherResult
  └─ kmaWeather: DataResult<KmaWeatherResponse>
       └─ shortForecast: DataResult<ShortForecast>
       └─ midLandForecast: DataResult<MidLandForecast>
       └─ midTaForecast: DataResult<MidTaForecast>
```

## 기각 이유

### 관심사 결합
adapter 내부의 실패 정보(`DataError`, `DataErrorCode`)를 domain까지 올리게 되면서 관심사가 섞였다. `:core:*-adapter` 모듈은 `util`과 pure java/kotlin인 `domain`만 의존해야 하는데, domain의 에러 타입이 adapter 구현에 침투했다.

### 문제 재정의
진짜 문제는 "에러 정보를 API 응답에 담는 것"이 아니라 "오류 로그를 열람하기 쉽게 하는 것"이었다. 이 목적은 adapter에서 `errorWithId`로 로그를 남기는 것만으로 이미 달성되고 있었다.

### 클라이언트 관점
`errorId`를 클라이언트까지 내려보내도 클라이언트가 할 수 있는 게 없다. 서버 로그 grep용이라면 서버에서 끝나는 일이다. 클라이언트 UI 분기는 데이터가 `null`인지 아닌지로 충분하다.

### 검토했지만 채택하지 않은 대안들
- **요청 UUID 파라미터 전달**: 비즈니스 로직과 무관한 복잡한 흐름이 생김
- **Spring MDC traceId**: adapter가 Spring 컨텍스트에 의존하게 됨 — adapter는 Spring이 아닐 수도 있어야 함

## 결론
adapter에서 실패 시 오류 로그만 잘 남기면 된다. 에러 정보를 domain까지 올릴 필요 없다. `nullable`로 충분하다.

요청 단위 로그 추적이 필요하면 Spring MDC를 도입하되, 이는 adapter가 아닌 app 계층(필터/인터셉터)에서 처리하는 별도 이슈로 분리한다.
