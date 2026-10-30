# UseCase 패턴

## 헥사고날에서의 UseCase vs 안드로이드에서의 UseCase

| | 헥사고날 (전통적) | 안드로이드 |
|---|---|---|
| 형태 | 인터페이스 (인바운드 포트) | 구체 클래스 |
| 구현체 | Service | UseCase 자체 |
| 함수 수 | 여러 개 가능 | 보통 하나 (execute) |

## 문제: UseCase 인터페이스 + Service 구현 구조

```
GetWeatherUseCase (interface)
    └── WeatherService (구현체)
            ├── getWeather()
            ├── getAirQuality()
            └── getCombined()
```

새 기능을 추가할 때마다 `WeatherService`에 의존이 누적됨.
`WeatherService`만 보면 어떤 기능이 어떤 의존을 쓰는지 파악하기 어려움.

### 실제 사례

100번 이슈에서 `BjdPort`(법정동 조회)를 UseCase에 추가하려 했을 때,
지금 구조로는 `WeatherService`에 `BjdPort`를 주입해야 함.
서비스가 날씨 조회 + 대기질 조회 + 법정동 조회까지 떠안게 되는 구조.

## 해결: 구체 클래스 UseCase

```
GetCombinedWeatherUseCase (구체 클래스)
    ├── execute(lat, lng)
    └── 생성자: BjdPort, KmaWeatherPort, AirQualityPort
```

- 이 UseCase에 필요한 의존이 클래스 하나에 명시됨
- 기능 변경 시 영향 범위가 이 클래스로 한정됨
- Spring 없는 순수 Kotlin 클래스 → 단위 테스트 용이

## Controller → UseCase 의존 방식

Controller가 UseCase 구체 클래스를 직접 주입받아도 무방.
UseCase는 교체될 가능성이 없으므로 인터페이스는 불필요한 ceremony.

## 판단 기준

새 기능을 추가할 때 기존 클래스를 건드려야 한다면 구조를 재검토할 신호.

## UseCase 빈 등록 방식 — 도메인 모듈의 Spring 의존 문제

UseCase를 `core:domain`에 두면 Spring 빈 등록 방법이 문제가 됨.

| 안 | 방법 | 문제 |
|----|------|------|
| A | `@Configuration` + `@Bean` 수동 등록 | UseCase 추가마다 수동 등록 번거로움 |
| B | `core:domain`에 `@Component` + `spring-context` 추가 | Spring 버전 변경 시 도메인 모듈도 영향받음 |
| C | `jakarta.inject` 표준 어노테이션 사용 | — |

### 채택: C안 (`jakarta.inject`)

`jakarta.inject-api`는 Java 표준(JSR-330)으로 Spring 비의존.
Spring Boot가 JSR-330을 지원하므로 `@Named` + `@Inject constructor`만으로 자동 빈 등록 가능.

```kotlin
@Named  // @Component 역할 (jakarta.inject 표준)
class GetAirQualityUseCase @Inject constructor(  // @Autowired 역할
    private val airQualityPort: AirQualityPort
) {
    fun execute(lat: Double, lng: Double): AirQualityResponse? =
        airQualityPort.getAirQuality(lat, lng)
}
```

- `core:domain`에 Spring 의존 없음 → Spring 버전 변경에 무관
- UseCase 추가 시 별도 설정 불필요
- Hilt의 `@Inject` + `@HiltViewModel`과 동일한 철학
