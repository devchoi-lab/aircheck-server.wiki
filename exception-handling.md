# 예외 처리와 HTTP 응답

컨트롤러는 성공이면 값을 돌려주고, 실패하면 던진다. 응답 모양과 상태 코드는 `GlobalExceptionHandler` 한 곳에서 정한다.

```
요청 → [@RestController] → 던짐 → [@RestControllerAdvice] → HTTP 응답
```

## 응답은 어떻게 만들어지나

- 응답 객체는 Spring이 JSON으로 변환한다 (`HttpMessageConverter`, 이 프로젝트는 Jackson).
- `ResponseEntity`는 상태 코드와 헤더를 직접 정해야 할 때 쓰는 포장이다.
  - `ResponseEntity.ok(body)`: body를 200으로 내린다.
  - `ResponseEntity.status(...).body(...)`: 그 외 상태 코드.
- `@RestController` 메서드는 `ResponseEntity` 없이 객체만 반환해도 된다. 그러면 200 + JSON이다.

## @RestController와 @RestControllerAdvice

- `@RestController`: 요청별 **정상 응답**을 만든다.
- `@RestControllerAdvice`: 모든 컨트롤러의 **예외 → 응답**을 한곳에서 만든다.
  - 컨트롤러 한 개를 돕는 것이 아니라 컨트롤러 전반에 공통으로 적용되는 처리다.
  - `@ControllerAdvice` + `@ResponseBody`라서, 반환 객체가 JSON 본문이 되는 점은 `@RestController`와 같다.
- 컨트롤러가 던진 예외에는 **가장 구체적인 타입**의 `@ExceptionHandler`가 선택된다.

## 이 프로젝트의 구조

`GlobalExceptionHandler`가 `ResponseEntityExceptionHandler`를 상속하고, 응답은 RFC 9457 형식인
`ProblemDetail`로 내린다 (#219).

```json
{ "type": "about:blank", "title": "Not Found", "status": 404,
  "detail": "요청한 데이터를 찾을 수 없습니다.", "instance": "/api/v1/weather/air" }
```

| 예외 | 응답 | 로그 |
|---|---|---|
| 스프링 MVC 예외 (파라미터 누락·타입 불일치 400, 없는 경로 404, 틀린 메서드 405 등) | 부모 클래스가 정한 상태 코드와 문구 | 4xx warn, 5xx error |
| `ResponseStatusException` | 해당 상태 코드, `detail` 없음 | warn |
| `InvalidRequestException` (하위: `InvalidSearchQueryException`) | 400, "요청 값이 올바르지 않습니다." | warn (예외 타입 + 메시지) |
| `DataNotFoundException` (하위: `LocationNotFoundException`, `AirQualityNotFoundException`) | 404, "요청한 데이터를 찾을 수 없습니다." | warn (예외 타입 + 메시지) |
| 그 외 `Exception` | 500, "서버 오류가 발생했습니다." | error + 스택 |

- 스프링 MVC 예외를 직접 하나씩 받지 않는 이유: `Exception` 핸들러가 먼저 잡아 404·405가 500으로 나가는 일이 생겼다. 부모 클래스가 스프링 예외를 한꺼번에 맞는 코드로 처리한다.
- 예외 메시지(`e.message`)에는 좌표 같은 내부 정보가 있을 수 있어서 **로그에만** 남기고 응답에는 고정 문구를 쓴다. `ResponseStatusException`의 `reason`도 우리가 쓴 문구라 응답에서 뺀다.
- 필터에서 막힌 요청(App Check 등)은 컨트롤러에 오지 않아 이 핸들러를 거치지 않고 Spring Boot 기본 오류 응답(`/error`)으로 나간다. `application.yml`의 `server.error.include-message: never`, `include-stacktrace: never`로 메시지는 막아 두었다.

## 도메인의 실패는 Result, 웹 경계에서 예외로

- 포트와 유스케이스는 실패를 `Result`로 돌려준다. 도메인이 프레임워크의 예외 처리 방식을 몰라도 되게 하기 위해서다.
- 컨트롤러(인바운드 어댑터)가 `getOrThrow()`로 `Result`를 Spring이 아는 형태인 예외로 되돌린다.
- `getOrThrow()`는 `Result`에 담긴 예외를 **그대로** 던진다. `DataNotFoundException`이면 404로, 그 외(예: 외부 API 실패)는 폴백 핸들러에서 500이 된다.

```kotlin
// WeatherController
ResponseEntity.ok(getAirQualityUseCase.execute(lat, lng).getOrThrow())
```

## DataNotFoundException

"요청한 데이터를 찾지 못함"을 나타내는 상위 예외다. 서버 오류가 아니라 정상적으로 처리한 결과라서 404로 응답한다.

- 도메인은 HTTP를 모르므로 상태 코드는 핸들러(app 계층)에서만 정한다.
- 이 타입을 상속하면 별도의 핸들러 없이 404가 된다. 상속하기 전에 404가 맞는지 확인한다.
- `500`이 아닌 이유: 5xx는 "서버가 잘못됐다"는 뜻이라 클라이언트가 재시도하거나 장애로 표시하고, 에러율 지표와 알림도 오염된다.

## 미정

- 외부 API 실패의 상태 코드: 지금은 500. 502/503으로 하려면 유스케이스가 어댑터 실패를 전용 예외로 감싸야 한다.

관련: [adr-dataresult-rollback.md](adr-dataresult-rollback.md), [testing-principles.md](testing-principles.md)
