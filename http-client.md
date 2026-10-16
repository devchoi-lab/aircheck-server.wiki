# HTTP Client

## 이 프로젝트에서의 변천사

| 모듈 | 이전 | 이후 |
|------|------|------|
| `airkorea-adapter` | `OkHttpClient` (직접 의존성 추가) | `RestClient` |
| `kma-adapter` | `RestTemplate` (Spring 제공) | `RestClient` |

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
