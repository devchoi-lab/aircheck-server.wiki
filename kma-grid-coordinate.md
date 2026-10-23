# 기상청 격자 좌표 변환 (위경도 ↔ 격자)

## 개요

기상청 단기예보 API (getUltraSrtNcst, getVilageFcst 등)는 위경도 대신 **격자 좌표(nx, ny)** 를 파라미터로 받는다.
위경도를 격자 좌표로 변환하려면 기상청이 제공하는 **Lambert Conformal Conic Projection** 공식을 사용해야 한다.

관련 코드: `core/kma-adapter/.../KmaGridConverter.kt`
공식 출처: 기상청 단기예보 조회서비스 오픈API 활용가이드 (별첨 C 소스코드)

---

## Lambert Conformal Conic Projection

람베르트 정각 원추도법. 구면(지구)을 평면(격자)으로 변환하는 투영법.
기상청은 한반도를 5km 간격의 149×253 격자로 나누어 사용한다.

### 기상청 고정 파라미터

| 파라미터 | 값 | 설명 |
|---------|-----|------|
| RE | 6371.00877 km | 지구 반경 |
| GRID | 5.0 km | 격자 간격 |
| SLAT1 | 30.0° | 표준 위도 1 |
| SLAT2 | 60.0° | 표준 위도 2 |
| OLON | 126.0° | 기준점 경도 |
| OLAT | 38.0° | 기준점 위도 |
| XO | 210 / 5 = 42 | 기준점 X 격자 좌표 |
| YO | 675 / 5 = 135 | 기준점 Y 격자 좌표 |

### 변환 수식 (위경도 → 격자)

```
re   = RE / GRID
sn   = ln(cos(SLAT1) / cos(SLAT2)) / ln(tan(π/4 + SLAT2/2) / tan(π/4 + SLAT1/2))
sf   = tan(π/4 + SLAT1/2)^sn * cos(SLAT1) / sn
ro   = re * sf / tan(π/4 + OLAT/2)^sn

ra   = re * sf / tan(π/4 + lat/2)^sn
theta = (lng - OLON) * sn     (±π 범위 조정)

nx = ra * sin(theta) + XO  (반올림)
ny = ro - ra * cos(theta) + YO  (반올림)
```

---

## 코드 구현 vs 문서 C 코드 차이

문서의 C 코드와 `KmaGridConverter.kt`의 XO/YO 값이 1씩 다르게 보인다.

| | XO | YO |
|--|----|----|
| 문서 C 코드 | 42.0 | 135.0 |
| KmaGridConverter | 43.0 | 136.0 |

이는 반올림 방식 차이일 뿐, 수학적으로 동치다.

- C 코드: `x = (int)(ra*sin(θ) + 42.0 + 1.5)` → `+ 43.5`
- Kotlin: `(ra*sin(θ) + 43.0 + 0.5).toInt()` → `+ 43.5`

C의 `xo=42` + 반올림 `+1.5` 에서 `+1`을 XO에 흡수시켜 `xo=43`, `+0.5`만 남긴 것.

---

## 격자 좌표 예시

| 지역 | 위도 | 경도 | nx | ny |
|------|------|------|----|----|
| 서울 | 37.57 | 126.98 | 60 | 127 |
| 부산 | 35.18 | 129.08 | 98 | 76 |
| 제주 | 33.49 | 126.53 | 52 | 38 |

---

## 호출 흐름

```
getWeather(lat, lng)
  └─ KmaGridConverter.toGrid(lat, lng)  // 위경도 → Grid(nx, ny)
  └─ kmaApi.getUltraSrtNcst(nx=..., ny=..., ...)
```

역변환(`toLatLng`)도 구현되어 있으나 현재 미사용.
