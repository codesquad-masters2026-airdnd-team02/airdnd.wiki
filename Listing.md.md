# 숙소 · 주소 · 좌표

숙소 등록의 핵심은 **주소/좌표 데이터의 신뢰 경계** 설계다. 3개의 외부 API를 쓰되, 서버는 **좌표만 신뢰**한다.

> 코드: `domain/listing/*`, `global/geocoding/KakaoGeocodingService`, `global/region/RegionCodeService`

---

## 외부 API 3개와 역할 분담

| 단계 | API | 위치 | 키 |
|---|---|---|---|
| ① 주소 검색 | Daum 우편번호 | 프론트 | 불필요 |
| ② 주소 → 좌표 (지도 마커용) | Kakao 지오코딩 | 프론트 | JS 키 |
| ③ 좌표 → 지역코드 (**신뢰**) | Kakao 역지오코딩 `coord2regioncode` | **백엔드** | REST 키 |

## 신뢰 경계 — "좌표가 source of truth"

프론트는 사람이 읽을 값(주소 문자열)과 좌표만 넘긴다. **지역코드(sido/sigungu)는 안 보낸다.**

```json
{
  "roadAddress": "서울특별시 강남구 테헤란로 152",
  "detailAddress": "5층 501호",
  "postalCode": "06236",
  "latitude": 37.5012,
  "longitude": 127.0396
}
```

백엔드는:

1. **스키마 검증** — 위도 −90~90, 경도 −180~180, 우편번호 5자리 등. 실패 시 400.
2. **서비스 영역 검증** — 좌표가 한국 밖이면 거부(`INVALID_LOCATION`).
3. **좌표 → 지역코드 도출** — 검증된 좌표로 Kakao 역지오코딩 호출 → `sidoCode`, `sigunguCode` **서버가 생성**. 클라가 보낸 지역값은 신뢰하지 않음 → 쓰레기/위변조 입력 원천 차단.
4. **저장** — 표시용 문자열은 그대로, 좌표는 검증된 값, 지역코드는 도출값(필터 인덱스).

```java
var region = kakaoGeocodingService.reverse(lat, lng);
address.setSidoCode(region.sidoCode());      // '11'
address.setSigunguCode(region.sigunguCode()); // '11680'
```

> **왜?** 클라가 보낸 지역코드를 믿으면, 강남 좌표에 "제주" 코드를 박는 식의 불일치 데이터가 들어온다. 좌표 하나만 신뢰하면 표시·필터·검색이 전부 일관된다.

## 지오공간 저장 (JTS / hibernate-spatial)

좌표는 단순 컬럼이 아니라 **공간 타입(SRID 4326)**으로 저장해 공간 인덱스를 건다(`V20260619141500__listing_lat_lng_srid_4326.sql`). 이게 [지도 검색 성능](Search-Performance)의 토대.

```gradle
implementation 'org.locationtech.jts:jts-core:1.20.0'
implementation 'org.hibernate.orm:hibernate-spatial'
```

## 검색 (QueryDSL)

`ListingQueryRepositoryImpl`에서 동적 필터 조합:

- **지도 범위(bbox)** — 공간 인덱스 기반 `MBRContains` ([성능 문서](Search-Performance) 참고)
- **지역** — sido/sigungu 코드
- **날짜** — 예약(`ReservationDate`)과 겹치지 않는 숙소만
- **인원 / 가격대** — capacity, pricePerNight

조회 응답에 평균 평점·리뷰 수를 함께 내려 카드에 표시한다([Review](Review) 집계 활용).

## 주요 엔티티
`Listing`(name, capacity, pricePerNight, roomType, state) · `Address`(roadAddress, detailAddress, postalCode, latLng, sido/sigunguCode) · `ListingImage` · `Amenity`
