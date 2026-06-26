# DB 스키마 · 마이그레이션

MySQL 8 + **Flyway** 버전 마이그레이션. 스키마 변경을 코드로 추적·재현한다.

> 위치: `apps/backend/src/main/resources/db/migration`

---

## 왜 Flyway

- 스키마 변경이 **버전 파일**로 남아 이력 추적·코드리뷰 가능
- 로컬·CI·운영 어디서나 **동일 스키마 재현** (CI는 H2 인메모리 테스트, 로컬/운영은 MySQL)
- `ddl-auto` 자동 생성에 의존하지 않음 → 운영 스키마 통제

## 마이그레이션 이력

| 버전 | 내용 |
|---|---|
| `V1__init_schema` | 초기 스키마 (member, listing 등) |
| `V2__restructure_wishlist` | 위시리스트 구조 개편 |
| `V3__address_schema` | 주소/좌표 스키마 ([Listing](Listing)) |
| `V4__add_column_wishlist_item` | 위시리스트 항목 컬럼 추가 |
| `…__create_reservation_table` | 예약 테이블 |
| `…__update_column_wishlist` | 위시리스트 컬럼 보정 |
| `…__create_payment_table` | 결제 테이블 ([Payment](Payment)) |
| `…__remove_is_cover` | 커버 이미지 플래그 제거 |
| `…__add_column_payment` | 결제 컬럼 추가 |
| `…__listing_lat_lng_srid_4326` | **좌표를 공간 타입(SRID 4326)으로** → 공간 인덱스 ([성능](Search-Performance)) |
| `…__review_score` | 리뷰 평점 집계 컬럼 ([Review](Review)) |

> 초기는 `V1~V4` 정수 버전, 이후 충돌 방지를 위해 **타임스탬프 버전**(`V20260619141500`)으로 전환.
