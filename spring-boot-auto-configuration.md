# Spring Boot 자동 설정 (Auto-configuration)

"내가 호출하지 않았는데 알아서 동작한다"의 정체. JSON 변환, 로그 연결, `@JsonComponent` 등록이 모두 이것이다.

## 클래스패스

JVM이 클래스를 찾으러 다니는 위치 목록. 실행 중 코드가 어떤 클래스를 필요로 하면 이 목록에서 찾고, 없으면 `ClassNotFoundException`이 난다.

클래스패스에 들어가는 것:
- 우리가 만든 코드(컴파일 결과)
- 의존성 라이브러리의 jar (`build.gradle.kts`의 `implementation(...)`)
- 리소스 파일 (`application.yml`, `logback-spring.xml`)

그래서 **의존성을 추가한다 = 클래스패스에 뭔가 올린다**.

```bash
# app 모듈의 클래스패스에 들어오는 라이브러리 목록
./gradlew :app:dependencies
```

## 동작 방식

핵심은 "클래스패스에 뭐가 있나 보고, 조건이 맞으면 설정을 켠다"이다.

1. `@SpringBootApplication` 안에 `@EnableAutoConfiguration`이 들어 있다. 이것이 스위치다.
2. 스프링 부트 라이브러리에 "자동 설정 후보 클래스" 목록이 들어 있고, 시작할 때 읽는다.
3. 각 후보에는 켜지는 조건이 붙어 있다.

```text
JSON 설정 후보 (개념 설명용 의사 코드):
  - 클래스패스에 Jackson이 있으면            (@ConditionalOnClass)
  - 사용자가 ObjectMapper를 직접 안 만들었으면 (@ConditionalOnMissingBean)
  → ObjectMapper를 만들어 등록
```

4. 대부분 "사용자가 직접 만들었으면 부트는 만들지 않는다" 조건이 있다. 기본값은 부트가 주고, 바꾸려면 직접 정의하거나 `application.yml`에 적는다.

## 이 프로젝트에서 보이는 예

| 현상 | 이유 |
|---|---|
| 컨트롤러 반환 객체가 JSON이 됨 | Jackson이 클래스패스에 있어 `ObjectMapper`가 자동 등록됨 |
| `@JsonComponent` 직렬화기가 어디서도 호출되지 않는데 동작함 | 컴포넌트 스캔이 찾아서 `ObjectMapper`에 등록 ([json-serialization](json-serialization), `JsonSerializers.kt`) |
| 로그가 `logback-spring.xml`대로 기록됨 | Logback이 클래스패스에 있어 로깅 시스템으로 선택됨 ([logging](logging)) |

## 눈으로 확인하는 법

앱을 `--debug`로 실행하면 어떤 자동 설정이 켜졌고(Positive matches), 어떤 것이 조건이 안 맞아 꺼졌는지(Negative matches) 로그에 나온다. 마법이 아니라 조건 검사라는 것이 보인다.

> 이 문서의 `--debug` 출력과 `dependencies` 결과는 직접 실행해서 확인한 내용이 아니다. 다음에 실행해 보며 보완한다.
