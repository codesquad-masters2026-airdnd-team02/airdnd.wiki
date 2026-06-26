# 위시리스트

찜 목록과 항목 관리.

> 코드: `domain/wishlist/*`, `domain/wishlistItem/*`

---

## 구조
- **Wishlist** — 회원의 찜 컬렉션
- **WishlistItem** — 담긴 숙소

## 규칙
- 중복 담기 방지 — `WISHLIST_ITEM_ALREADY_EXISTS`(409)
- 없는 항목 제거 시 — `WISHLIST_ITEM_NOT_FOUND`(404)

## 조회 최적화
위시리스트 조회 쿼리 개선 작업 진행(커밋 `위시리스트 조회 쿼리 개선 #63`).

> 개선 상세(원인·해결·효과) — _작성 예정_
