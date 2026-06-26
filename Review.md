# 리뷰

작성 자격 검증 + 평점 집계가 핵심.

> 코드: `domain/review/*` (`Review`, `ListingReviewSummary`)

---

## 작성 자격 (3중 검증)

리뷰는 아무나 못 쓴다.

1. **예약 본인** — `REVIEW_NOT_RESERVATION_OWNER`(403)
2. **완료된 예약만** — COMPLETED 상태여야 함, `REVIEW_RESERVATION_NOT_COMPLETED`(409)
3. **중복 금지** — 예약당 1개, `DUPLICATE_REVIEW`(409)

별점은 1~5 범위 검증(`INVALID_REVIEW_RATING`).

## 평점 집계 — ListingReviewSummary

리뷰 작성마다 숙소 전체 리뷰를 다시 `AVG`하면 비싸다. 숙소별 **요약 엔티티**(`ListingReviewSummary`)에 평균 평점·리뷰 수를 들고 있어, 숙소 목록/카드 조회 시 집계 없이 바로 표시한다([Listing](Listing) 검색 응답에 포함).

## UX 연계
지난 여행 탭에서 완료 예약에 **리뷰 작성 D-카운트다운** 노출 → 작성 유도.
