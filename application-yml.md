# application.yml

Spring Boot 애플리케이션의 설정 파일. 두 가지 역할을 한다.

1. **Spring Boot 기능 설정** — 프레임워크가 읽어서 동작 방식을 결정 (DB 연결, 캐시, 로깅 등)
2. **커스텀 값 정의** — 개발자가 직접 정의한 값. 코드에서 `@Value`로 주입받아 사용

---

## 환경변수 참조

```yaml
datasource:
  url: jdbc:mariadb://${DB_HOST:localhost}:${DB_PORT:3306}/${DB_NAME:aircheck}
  username: ${DB_USER}
  password: ${DB_PASSWORD}
```

`${변수명:기본값}` 형식으로 환경변수를 참조한다.

- `${DB_HOST:localhost}` — `DB_HOST` 환경변수가 있으면 그 값, 없으면 `localhost`
- `${DB_USER}` — 기본값 없음. 환경변수 미설정 시 오류 발생

로컬 개발 시 `local.properties`에 정의해두면 `bootRun` 시 자동으로 환경변수로 주입된다 (`app/build.gradle.kts` 참고).

---

## 주요 설정 항목

### server

```yaml
server:
  port: 8080
```

애플리케이션이 사용할 HTTP 포트.

---

### spring.datasource

```yaml
spring:
  datasource:
    url: jdbc:mariadb://${DB_HOST:localhost}:${DB_PORT:3306}/${DB_NAME:aircheck}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
    driver-class-name: org.mariadb.jdbc.Driver
```

DB 연결 정보. Spring Boot가 이 값으로 커넥션 풀을 초기화한다.

---

### spring.jpa

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.MariaDBDialect
```

| 항목 | 설명 |
|---|---|
| `ddl-auto: update` | 앱 시작 시 `@Entity` 클래스와 DB 스키마를 비교해서 차이가 있으면 자동으로 ALTER. 운영에서는 `validate` 또는 `none`을 쓴다. |
| `show-sql: false` | 실행되는 SQL을 콘솔에 출력할지 여부 |
| `format_sql: true` | SQL 출력 시 줄바꿈 포함 (가독성) |
| `dialect` | Hibernate가 어떤 DB 문법으로 SQL을 생성할지 지정 |

---

### spring.cache

```yaml
spring:
  cache:
    type: caffeine
    caffeine:
      spec: maximumSize=1000,expireAfterWrite=10m
```

Spring의 `@Cacheable` 어노테이션과 연동되는 캐시 설정.

- `type: caffeine` — Caffeine 캐시 라이브러리 사용
- `maximumSize=1000` — 최대 1000개 항목 보관
- `expireAfterWrite=10m` — 마지막 쓰기 후 10분 경과 시 만료

---

### 커스텀 설정값

```yaml
weather:
  provider: ${WEATHER_PROVIDER:kma}

airkorea:
  api-key: ${AIRKOREA_API_KEY:your-api-key-here}
  base-url: https://apis.data.go.kr/B552584/ArpltnInforInqireSvc
```

Spring Boot가 직접 사용하는 값이 아니라, 개발자가 정의한 값이다. 코드에서 두 가지 방법으로 읽는다.

**`@Value`로 직접 주입:**
```kotlin
@Value("\${airkorea.api-key}")
private lateinit var apiKey: String
```

**`@ConfigurationProperties`로 클래스에 바인딩:**
```kotlin
@ConfigurationProperties(prefix = "airkorea")
data class AirkoreaProperties(
    val apiKey: String,
    val baseUrl: String
)
```

---

### management (Actuator)

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,caches
  endpoint:
    health:
      show-details: always
```

Spring Boot Actuator — 애플리케이션 상태를 HTTP로 노출하는 기능.

- `/actuator/health` — 서버 상태 확인 (로드밸런서 헬스체크 등에 사용)
- `/actuator/caches` — 현재 캐시 상태 확인
- `show-details: always` — 헬스체크 응답에 DB 연결 상태 등 세부 정보 포함

`include`에 명시한 엔드포인트만 외부에 노출된다.

---

### logging

```yaml
logging:
  config: classpath:logback-spring.xml
  level:
    com.seriouschoi.aircheck: DEBUG
    org.hibernate.SQL: DEBUG
```

- `config` — 로그 설정 파일 위치 명시 (`logback-spring.xml`)
- `level` — 패키지별 로그 레벨 설정. `DEBUG`로 설정하면 해당 패키지의 DEBUG 로그까지 출력

---

### springdoc

```yaml
springdoc:
  api-docs:
    path: /api-docs
  swagger-ui:
    path: /swagger-ui.html
    operations-sorter: method
    tags-sorter: alpha
```

Swagger UI 설정.

- `api-docs.path` — OpenAPI JSON 스펙 경로
- `operations-sorter: method` — API 목록을 HTTP 메서드(GET/POST 등) 기준으로 정렬
- `tags-sorter: alpha` — 태그를 알파벳 순으로 정렬
