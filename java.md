#52 번 이슈에서 파생.


* jdk 개발 킷.
* jre 실행 환경.
* jvm 가상 머신.

# jre
컴파일된 자바 프로그램을 실제로 돌리는데 필요한 모든 것.

# jdk
jre + 개발도구
java -> .class로 컴파일해주는 javac, 디버거, jar 패키징 도구 등이 포함됨.

즉 java를 빌드하려면 jdk가 필요하고, 빌드된걸 실행만 하려면 jre가 필요.

> 즉 멀티스테이지 빌드에서 빌드 스테이지에선 jdk가 있어야 하지만,
> 런타임스테이지는 jre만 있으면 됨.

# 시간 타입 (java.time)

## 핵심 개념

- `LocalDateTime` — 시간대 정보가 없는 순수 날짜+시각 값. "2026-11-03 15:00" 같은 시계에서 보는 숫자 덩어리. "어디 기준?"을 모름.
- `ZonedDateTime` — 시간대가 붙은 시각. "서울 기준 2026-11-03 15:00 (KST)"
- `Instant` — UTC 기준 절대 시각. 전 세계 공통.

`Local`이라는 이름 때문에 "내 서버의 로컬 시간대가 적용된 것"으로 오해하기 쉽지만, 실제로는 시간대 정보가 아예 없는 값이다.

## 변환 흐름

```kotlin
// KMA API가 KST 기준 시각 문자열을 줄 때
val kstDateTime: LocalDateTime = LocalDateTime.parse(
    "${fcstDate}${fcstTime}", DateTimeFormatter.ofPattern("yyyyMMddHHmm")
)
// 1. parse → 시간대 없는 숫자 덩어리 (2026-11-03 15:00)
// 2. atZone(KST_ZONE) → "이건 KST 기준이야" 선언 (2026-11-03T15:00+09:00)
// 3. toInstant() → UTC 절대 시각으로 변환 (2026-11-03T06:00:00Z)
val instant: Instant = kstDateTime.atZone(KST_ZONE).toInstant()
```

`atZone(UTC)`로 잘못 붙이면 KST 시각을 UTC로 오해해서 9시간 빠른 Instant가 생긴다.