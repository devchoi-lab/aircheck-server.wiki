# Swagger / OpenAPI

## 스키마(Schema)란?

데이터의 구조를 정의한 명세다. "이 객체는 어떤 필드를 가지고, 각 필드의 타입은 무엇이고, 어떤 값이 예시인가"를 기술한 것. 실제 데이터가 아니라 **데이터의 설명서**다.

## `@Schema` 어노테이션

`io.swagger.v3.oas.annotations.media.Schema`

Swagger(OpenAPI)가 API 문서를 자동 생성할 때 사용하는 어노테이션. 클래스나 필드에 붙이면 Swagger UI에서 설명과 예시값이 표시된다.

```kotlin
@Schema(description = "미세먼지(PM10) 밀도 (μg/m³)", example = "45")
val pm10: Int?
```

`@Schema`가 없어도 동작은 하지만, API 문서로서의 가치가 떨어진다.

## enum에 `@Schema`를 붙이면?

enum 클래스와 각 값에 `@Schema`를 붙일 수 있다.

```kotlin
@Schema(description = "측정기기 상태 플래그")
enum class MeasurementFlag(val apiValue: String) {
    @Schema(description = "정상")
    NORMAL(""),
    @Schema(description = "점검및교정")
    INSPECTION_AND_CALIBRATION("점검및교정"),
    // ...
}
```

단, **각 enum 값의 description은 Swagger UI에 표시되지 않는다**. OpenAPI 3.0 스펙 자체가 enum 값별 설명을 지원하지 않기 때문이다.

실제로 Swagger UI에서 보이는 것:

- 필드 타입: `string`
- 필드 설명: `@Schema(description = ...)` 내용
- 가능한 값 목록: `[ NORMAL, INSPECTION_AND_CALIBRATION, EQUIPMENT_CHECK, DATA_ABNORMAL, COMMUNICATION_FAILURE ]`

enum이 별도 Schemas 항목으로 분리되지 않고 필드 안에 inline으로 표시되는 것은 springdoc이 enum을 단순 string 집합으로 처리하기 때문이다.

## 이 프로젝트에서의 사용

| 위치 | 용도 |
|------|------|
| `AirQualityResponse` 필드 | 각 필드의 설명과 예시값 |
| `MeasurementFlag` enum | 타입 설명 및 값 목록 표시 |
