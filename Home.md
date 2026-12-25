Welcome to the aircheck-server wiki!

## 작업 규칙

- [브랜치 관리 규칙](브랜치-관리-규칙)
- [이슈 작성 지침](이슈-작성-지침)
- [문서화 원칙](문서화-원칙)
- [테스트 전략](testing-principles)

## 설계

- [비즈니스 로직 판단 기준](business-logic)
- [UseCase 패턴](use-case)
- [예외 처리와 HTTP 응답](exception-handling)
- [HTTP Client](http-client)

## 결정 기록 (ADR)

- [DataResult<T> 도입 후 롤백](adr-dataresult-rollback)
- [체감온도는 서버가 기상청 산출식으로 계산한다](adr-feels-like-temperature)
- [KMA 값은 가공하지 않고 그대로 내린다](adr-kma-values-as-is)

## 개발·운영

- [로컬 개발환경](로컬-개발환경)
- [Docker](docker)
- [HTTPS (nginx, Let's Encrypt)](https-nginx-letsencrypt)
- [수동 배포 (systemd, 기록용)](manual-deploy-systemd)

## 외부 API 자료

- [기상청 단기예보 코드값](kma-forecast-code-values)
- [기상청 격자 좌표 변환](kma-grid-coordinate)
