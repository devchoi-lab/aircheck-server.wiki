#88 번 PR 리뷰에서 파생.

# KDoc

코틀린의 문서화 주석 형식. 자바의 Javadoc에 해당.

`/** ... */`로 감싸는 블록 주석. 일반 주석(`//`)과 차이:

* IDE(IntelliJ, Android Studio)에서 마우스 올리면 퀵 문서(tooltip)로 바로 보임
* `@param`, `@return`, `@see` 같은 태그로 구조화된 정보 작성 가능
* 마크다운 문법 지원 (코드블록, 표, 링크 등)
* **Dokka**로 모아서 HTML 문서 자동 생성 가능 (Javadoc 생성기 역할)

> `AirKoreaItemDto`의 각 필드 주석, `KstTimeUtils.kt`의 함수 설명, `KmaApi.kt`의 카테고리 표 — 전부 KDoc 문법으로 작성됨. Dokka로 돌리면 그대로 API 문서 사이트가 될 수 있음.
