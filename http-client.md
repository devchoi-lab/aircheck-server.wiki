# HTTP Client

## 이 프로젝트에서의 변천사

| 모듈 | 1단계 | 2단계 | 3단계 |
|------|-------|-------|-------|
| `airkorea-adapter` | `OkHttpClient` | `RestClient` | `@HttpExchange` 인터페이스 |
| `kma-adapter` | `RestTemplate` | `RestClient` | `@HttpExchange` 인터페이스 |

## RestClient란?

Spring 6.1 (Spring Boot 3.2+)에서 새로 추가된 동기식 HTTP 클라이언트.
`RestTemplate`의 후속으로 나왔으며, 더 직관적인 빌더 패턴을 제공한다.

## 왜 바꿨나?

기존 코드는 URL 파라미터를 문자열로 직접 조합했다.

```kotlin
// 기존 방식 (OkHttpClient + 문자열 조합)
val url = "https://apis.data.go.kr/B552584/ArpltnInforInqireSvc/getMsrstnAcctoRltmMesureDnsty" +
        "?stationName=${URLEncoder.encode(stationName, "UTF-8")}" +
        "&dataTerm=DAILY&pageNo=1&numOfRows=1&returnType=json" +
        "&serviceKey=${URLEncoder.encode(apiKey, "UTF-8")}"
```

문제점:
- URL이 하드코딩되어 변경 시 코드 수정 필요
- `URLEncoder.encode()`를 수동으로 호출해야 함
- 파라미터가 많아질수록 가독성이 나빠짐

## RestClient 사용 방식

```kotlin
// base URL은 application.yml에서 주입
private val restClient = RestClient.builder()
    .baseUrl(baseUrl)
    .defaultHeader("User-Agent", "AirCheckServer/1.0")
    .build()

// 호출 시 URI 빌더로 파라미터 구성
val response = restClient.get()
    .uri { builder ->
        builder.path("/getMsrstnAcctoRltmMesureDnsty")
            .queryParam("stationName", stationName)
            .queryParam("dataTerm", "DAILY")
            .queryParam("pageNo", 1)
            .queryParam("numOfRows", 1)
            .queryParam("returnType", "json")
            .queryParam("serviceKey", apiKey)
            .build()
    }
    .retrieve()
    .body(String::class.java)
```

장점:
- URL 인코딩 자동 처리
- base URL은 `application.yml`로 분리되어 코드 변경 없이 수정 가능
- 파라미터가 명시적으로 분리되어 가독성 향상

## @HttpExchange 인터페이스 패턴

Spring 6.0 (Spring Boot 3.0+)에서 추가된 기능. Retrofit처럼 인터페이스에 어노테이션만 붙이면 HTTP 클라이언트 구현체를 자동으로 만들어준다.

### 인터페이스 정의

```kotlin
interface AirKoreaApi {

    @GetExchange("/getMsrstnAcctoRltmMesureDnsty")
    fun getMeasurementData(
        @RequestParam("stationName") stationName: String,
        @RequestParam("serviceKey") serviceKey: String,
        @RequestParam("dataTerm") dataTerm: String,
        @RequestParam("pageNo") pageNo: Int,
        @RequestParam("numOfRows") numOfRows: Int,
        @RequestParam("returnType") returnType: String,
        @RequestParam("ver") ver: String
    ): String
}
```

### 빈 등록 (Config)

```kotlin
@Bean
fun airKoreaApi(): AirKoreaApi {
    val restClient = RestClient.builder()
        .baseUrl(baseUrl)
        .build()
    return HttpServiceProxyFactory
        .builderFor(RestClientAdapter.create(restClient))
        .build()
        .createClient(AirKoreaApi::class.java)
}
```

### 호출 (Adapter)

```kotlin
// RestClient 직접 사용 방식 (이전)
val response = restClient.get()
    .uri { b -> b.path("/getMsrstnAcctoRltmMesureDnsty")
        .queryParam("stationName", stationName)
        ...
        .build() }
    .retrieve()
    .body(String::class.java)

// @HttpExchange 방식 (현재)
val response = airKoreaApi.getMeasurementData(
    stationName = stationName,
    serviceKey = apiKey,
    ...
)
```

### 장점

- HTTP 호출 방법(경로, 파라미터 구성)이 어댑터 코드에서 분리됨
- 컴파일 타임에 파라미터 누락 감지 가능
- 테스트 시 `mockk<AirKoreaApi>()`로 외부 API 의존성을 쉽게 끊을 수 있음

### 프로젝트 내 인터페이스 목록

| 인터페이스 | 파일 | 대상 API |
|-----------|------|---------|
| `AirKoreaApi` | `AirKoreaApi.kt` | 에어코리아 실시간 측정 |
| `StationApi` | `AirKoreaApi.kt` | 에어코리아 측정소 목록 |
| `KmaApi` | `KmaApi.kt` | 기상청 초단기실황, 단기예보 |
| `KmaMidApi` | `KmaApi.kt` | 기상청 중기육상예보, 중기기온 |

---

## application.yml에서 URL 관리

```yaml
airkorea:
  api-key: ${AIRKOREA_API_KEY:}
  base-url: https://apis.data.go.kr/B552584/ArpltnInforInqireSvc
  station-url: https://apis.data.go.kr/B552584/MsrstnInfoInqireSvc

kma:
  api:
    key: ${AIRKOREA_API_KEY:}
    base-url: http://apis.data.go.kr/1360000/VilageFcstInfoService_2.0
    mid-url: http://apis.data.go.kr/1360000/MidFcstInfoService
```

## bootRun vs main 직접 실행

`local.properties` 환경변수 로딩은 `bootRun` Gradle 태스크에만 설정되어 있다.
IntelliJ에서 main 클래스를 직접 실행하면 환경변수가 주입되지 않아 DB 접속 실패가 발생한다.

반드시 `./gradlew :app:bootRun` 또는 IntelliJ Gradle 패널의 `bootRun` 태스크로 실행할 것.
