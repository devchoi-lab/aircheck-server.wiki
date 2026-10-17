# JSON 직렬화 — Jackson vs kotlinx.serialization

## 직렬화란?

- **직렬화(Serialization)**: 객체 → JSON 문자열
- **역직렬화(Deserialization)**: JSON 문자열 → 객체

## 두 라이브러리 비교

| | Jackson | kotlinx.serialization |
|---|---|---|
| 제작 | FasterXML | JetBrains (Kotlin 공식) |
| Spring Boot 기본 포함 | ✅ | ❌ (별도 의존성) |
| Spring과 자동 통합 | ✅ | 컨버터 등록 필요 |
| Kotlin 문법과 친화성 | 보통 | 높음 |
| 멀티플랫폼 (Android 등) | ❌ | ✅ |
| 모르는 필드 무시 | `@JsonIgnoreProperties(ignoreUnknown = true)` | `ignoreUnknownKeys = true` |

## 어노테이션 비교

```kotlin
// kotlinx.serialization
@Serializable
data class AirKoreaResponse(val response: AirKoreaBody? = null)

// Jackson
@JsonIgnoreProperties(ignoreUnknown = true)
data class AirKoreaResponse(val response: AirKoreaBody? = null)
```

기본적인 사용은 비슷하다. Jackson은 모르는 필드가 있으면 기본적으로 에러를 내기 때문에 `@JsonIgnoreProperties(ignoreUnknown = true)`를 붙여야 한다.

## Spring Boot에서 Jackson이 자동으로 하는 일

`spring-boot-starter-web`에 Jackson이 포함되어 있어서 별도 설정 없이 동작한다.

```kotlin
// @RestController 응답 → Jackson이 자동으로 JSON 변환
@GetMapping("/weather")
fun getWeather(): WeatherResponse  // WeatherResponse 객체를 JSON으로 변환해서 내려줌

// @RequestBody → Jackson이 자동으로 객체로 변환
@PostMapping("/weather")
fun postWeather(@RequestBody request: WeatherRequest)
```

## 이 프로젝트에서의 혼용

현재 두 가지를 목적에 따라 혼용하고 있다.

| 용도 | 라이브러리 | 이유 |
|------|-----------|------|
| 컨트롤러 응답 (외부에 JSON 내려줌) | Jackson | Spring과 자동 통합 |
| 외부 API 응답 파싱 (에어코리아, 기상청) | kotlinx.serialization | 수동으로 `json.decodeFromString<T>()` 호출 |

## @HttpExchange에서 typed return을 쓰려면

현재 `AirKoreaApi`는 `String`을 반환하고, 어댑터에서 직접 파싱한다.

```kotlin
// 현재 방식
fun getMeasurementData(...): String  // String 반환 후 수동 파싱
```

typed return (`AirKoreaResponse`)을 쓰려면 `RestClient`에 kotlinx.serialization 메시지 컨버터를 등록해야 한다.

```kotlin
// Config에서 컨버터 등록
val restClient = RestClient.builder()
    .baseUrl(baseUrl)
    .messageConverters { it.add(0, KotlinSerializationJsonHttpMessageConverter()) }
    .build()

// 그러면 인터페이스에서 바로 typed return 가능
fun getMeasurementData(...): AirKoreaResponse
```

현재는 변경 범위 대비 이득이 크지 않아 String 방식을 유지하고 있다.
