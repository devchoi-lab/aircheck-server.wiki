# 로깅 — SLF4J와 Logback

## SLF4J와 Logback은 다른 것

**SLF4J** = Simple Logging Facade for Java. 로그를 남기는 **규칙(인터페이스)만** 정해 둔 것이다. 직접 글자를 쓰지 않는다.
**Logback** = 그 규칙을 **실제로 구현**한 것. 콘솔에 찍고 파일에 쓴다.

콘센트(SLF4J)에는 꽂기만 하고, 어느 전기 회사(Logback)인지는 코드가 신경 쓰지 않는다. 구현체를 바꿔도 코드는 그대로다.

```kotlin
// 이 호출 모양이 SLF4J 규칙. 실제 기록은 Logback이 한다
private val log = KotlinLogging.logger {}
log.warn { "정의되지 않은 PTY 코드: 9" }
```

`KotlinLogging`(kotlin-logging)은 SLF4J 로거를 코틀린에서 편하게 쓰게 감싼 도구다.

## 연결은 의존성 주입이 아니다

로거는 스프링이 주입하는 것이 아니다. 시작할 때 SLF4J가 클래스패스에서 구현체를 찾아 붙인다. 스프링 부트는 Logback을 기본으로 넣어 두고 설정을 읽어 준다([spring-boot-auto-configuration](spring-boot-auto-configuration)).

그래서 스프링 빈이 아닌 어댑터 코드에서도 `KotlinLogging.logger {}`를 그냥 쓸 수 있고, 어댑터가 스프링에 의존하지 않아도 된다.

## 이 프로젝트의 설정

- 연결: `app/src/main/resources/application.yml`의 `logging.config: classpath:logback-spring.xml`
- 설정 파일: `app/src/main/resources/logback-spring.xml`

| 개념 | 설정에서 하는 일 |
|---|---|
| appender | 어디에 쓰나 — `CONSOLE`, `FILE`류(`logs/app.log`), `ERROR_FILE`류(`logs/error.log`, ERROR만) |
| 보관 규칙 | 날짜별 파일, 보관 기간·용량 상한 |
| root / logger | 어떤 레벨부터 쓰나 — 기본 INFO, `com.seriouschoi.aircheck`은 로컬 DEBUG·운영 INFO |

| 프로필 | 일반 로그 | 에러 로그 |
|---|---|---|
| local, default | 3일, 최대 100MB | 3일, 최대 50MB |
| prod, staging | 30일, 최대 500MB | 90일, 최대 100MB |

예: `WARN` 로그는 INFO 이상이라 콘솔과 `app.log`에 남고, `error.log`에는 들어가지 않는다(ERROR만 받음).

## 의존성

모듈마다 다르다. `kma-adapter`는 `kotlin-logging`, 나머지는 `slf4j-api`를 직접 쓴다. 어느 쪽이든 같은 Logback으로 모인다.
