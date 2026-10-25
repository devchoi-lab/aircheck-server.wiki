# Spring Bean과 의존성 주입

## Bean이란

Spring이 직접 생성하고 관리하는 객체.

```kotlin
// Bean이 아닌 경우 — 개발자가 직접 생성
val service = WeatherService(weatherPort, airQualityPort)

// Bean인 경우 — Spring이 알아서 생성·주입
@Service
class WeatherService(
    private val weatherPort: WeatherPort,       // Spring이 알아서 주입
    private val airQualityPort: AirQualityPort  // Spring이 알아서 주입
)
```

## 컴포넌트 스캔

앱 시작 시 Spring이 지정된 패키지를 훑으면서 `@Component`, `@Service` 등이 붙은 클래스를 찾아내고, 인스턴스를 만들어 내부 컨테이너에 보관하는 과정.

이후 해당 타입이 필요한 곳에 자동으로 주입된다(의존성 주입, DI). Android의 Hilt와 같은 개념.

```kotlin
@RestController
class WeatherController(
    private val weatherService: WeatherService  // "WeatherService 타입 Bean 줘"
)
```

`WeatherController`도 Bean, `WeatherService`도 Bean이므로 Spring이 알아서 연결해준다.

## 어노테이션 종류

기술적으로 `@Service`, `@Repository`, `@Controller`는 모두 `@Component`의 별칭이다.
의미론적 구분을 위해 레이어별로 나뉘어 있을 뿐.

| 어노테이션 | 의도하는 레이어 | 추가 기능 |
|---|---|---|
| `@Component` | 범용 | 없음 |
| `@Service` | 비즈니스 로직 | 없음 |
| `@Repository` | 데이터 접근 | JPA 예외 → Spring 예외 변환 |
| `@Controller` | 웹 레이어 | 없음 |

`@Repository`만 예외적으로 추가 기능이 있고, `@Service`는 `@Component`의 별칭 수준이다.

## Scope (생명주기)

기본값은 **싱글톤**이다. Spring 컨테이너에 인스턴스를 하나만 만들어 어디서든 재사용한다.

```kotlin
@Service
class WeatherService(...)  // 앱 전체에 인스턴스 1개

@RestController
class WeatherController(
    private val weatherService: WeatherService  // 이 인스턴스
)

@RestController
class AdminController(
    private val weatherService: WeatherService  // 같은 인스턴스
)
```

Scope 명시적 변경도 가능하다.

```kotlin
@Service
@Scope("singleton")   // 기본값 — 앱 전체에 1개
class WeatherService(...)

@Service
@Scope("prototype")   // 주입할 때마다 새로 생성
class WeatherService(...)

@Service
@Scope("request")     // HTTP 요청마다 1개 (웹 환경)
class WeatherService(...)
```

실무에서 `prototype`, `request`를 쓰는 경우는 드물고, 대부분 기본값 싱글톤 그대로 쓴다.

## 싱글톤 Bean의 주의사항

싱글톤이므로 **상태를 필드에 저장하면 안 된다**. 모든 요청이 같은 인스턴스를 공유하므로 동시 요청 시 데이터가 섞인다.

```kotlin
@Service
class WeatherService(...) {
    var lastLat: Double = 0.0  // 위험 — A 요청이 쓰는 중에 B 요청이 덮어씀

    fun getWeather(lat: Double, lng: Double) {
        lastLat = lat
    }
}
```
