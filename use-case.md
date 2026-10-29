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
