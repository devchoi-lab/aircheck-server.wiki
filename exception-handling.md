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

`GlobalExceptionHandler`가 예외를 같은 모양의 `ErrorResponse`로 바꾼다.

```json
{ "status": 404, "error": "Not Found", "message": "요청한 데이터를 찾을 수 없습니다.", "path": "/weather/air" }
```

| 예외 | 응답 | 로그 |
|---|---|---|
| `MissingServletRequestParameterException`, `MethodArgumentTypeMismatchException` | 400 | warn |
| `ResponseStatusException` | 해당 상태 코드 | warn |
| `DataNotFoundException` (하위: `LocationNotFoundException`, `AirQualityNotFoundException`) | 404 | warn (예외 타입 + 메시지) |
| 그 외 `Exception` | 500, "서버 오류가 발생했습니다." | error + 스택 |

- 예외 메시지(`e.message`)에는 좌표 같은 내부 정보가 있을 수 있어서 **로그에만** 남기고 응답에는 고정 문구를 쓴다.
- Spring Boot 기본 오류 응답(`/error`)도 `application.yml`에서 `server.error.include-message: never`, `include-stacktrace: never`로 막아 두었다. 핸들러가 처리하는 예외는 이 설정과 무관하다.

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
