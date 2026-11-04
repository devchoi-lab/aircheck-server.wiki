# JPA · Hibernate · MyBatis

## 개요

Java/Kotlin에서 DB를 다루는 세 가지 접근법.

| | JPA | Hibernate | MyBatis |
|---|---|---|---|
| 역할 | 표준 스펙 | JPA 구현체 | SQL 매퍼 |
| SQL | 자동 생성 | 자동 생성 | 직접 작성 |
| 중심 | 객체 | 객체 | SQL |

---

## 직접 SQL vs ORM

JPA/Hibernate 없이 DB를 직접 다루면 이렇게 된다.

```kotlin
// 1. 쿼리 작성
val rs = conn.executeQuery(
    "SELECT * FROM api_call_log WHERE api_type = ?", apiType
)

// 2. 결과를 객체로 직접 변환
val entity = ApiCallLogEntity(
    id = rs.getLong("id"),
    apiType = rs.getString("api_type"),
    success = rs.getBoolean("success"),
    calledAt = rs.getTimestamp("called_at").toLocalDateTime()
)
```

반복적이고 오류가 나기 쉽다. 이 변환 작업을 대신 해주는 게 ORM(Object-Relational Mapping).

---

## JPA

**Java Persistence API** — 객체를 DB 테이블에 매핑하는 Java 표준 스펙.

- `@Entity` 붙은 클래스 → DB 테이블
- 클래스 인스턴스 → 행(row)
- 필드 → 컬럼

```kotlin
@Entity
@Table(name = "api_call_log")
class ApiCallLogEntity(
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long? = null,

    @Column(nullable = false, length = 50)
    val apiType: String,

    @Column(nullable = false)
    val success: Boolean
)
```

JPA 자체는 인터페이스(스펙)만 정의한다. 실제로 동작하려면 구현체가 필요하다.

---

## Hibernate

JPA 스펙의 구현체. Spring Boot를 쓰면 기본으로 포함된다.

하는 일:
- `@Entity` 클래스를 보고 SQL(`INSERT`, `SELECT`, `UPDATE`, `DELETE`) 자동 생성
- 객체 상태 변경 감지(dirty checking) → 트랜잭션 종료 시 자동 `UPDATE`
- 1차 캐시 — 같은 트랜잭션 내 같은 ID 조회 시 DB 재조회 안 함
- 연관관계(`@OneToMany` 등) 처리

> JPA 스펙이 나오기 전에 Hibernate가 먼저 등장했고, 그게 표준이 되어 JPA 스펙으로 정리됐다.

---

## Spring Data JPA

Hibernate 위에 올라탄 편의 레이어.

`JpaRepository`를 상속하면:
- `save()`, `findById()`, `findAll()` 등 기본 CRUD 자동 제공
- 메서드 이름으로 쿼리 자동 생성

```kotlin
interface ApiCallLogRepository : JpaRepository<ApiCallLogEntity, Long> {
    // 메서드 이름 → WHERE api_type = ? AND called_at BETWEEN ? AND ?
    fun findByApiTypeAndCalledAtBetween(
        apiType: String,
        start: LocalDateTime,
        end: LocalDateTime
    ): List<ApiCallLogEntity>
}
```

구현체 코드 없이 인터페이스만 선언해도 동작한다. Spring이 애플리케이션 시작 시 `SimpleJpaRepository` 기반 프록시 구현체를 런타임에 생성해서 빈으로 등록한다.

---

## MyBatis

SQL을 직접 작성하되, 결과를 객체로 자동 매핑해주는 라이브러리.

JPA처럼 SQL을 숨기지 않는다. 개발자가 SQL을 직접 쓰고, 번거로운 `ResultSet → 객체 변환` 작업만 대신 해준다.

```xml
<!-- SQL을 XML에 직접 작성 -->
<select id="findByApiType" resultType="ApiCallLog">
    SELECT * FROM api_call_log
    WHERE api_type = #{apiType}
    ORDER BY called_at DESC
</select>
```

```kotlin
// 호출 — 결과는 ApiCallLog 객체로 자동 변환
mapper.findByApiType("KMA")
```

---

## JPA vs MyBatis 선택 기준

| 상황 | 선택 |
|---|---|
| 단순 CRUD 위주 | JPA |
| 복잡한 통계/집계 쿼리 | MyBatis |
| DBA가 SQL 직접 관리 | MyBatis |
| DB 종류를 바꿀 가능성 있음 | JPA |
| 한국 금융·공공 프로젝트 | 대부분 MyBatis |

JPA의 단점:
- 복잡한 쿼리는 오히려 더 어려움
- N+1 문제 등 의도치 않은 쿼리 발생 가능
- 학습 비용이 높음
