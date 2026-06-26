# 예약

날짜 중복 방지와 상태 전이가 핵심.

> 코드: `domain/reservation/*`

---

## 상태 머신

```
PENDING ──confirm(결제완료)──▶ CONFIRMED ──(체크아웃)──▶ COMPLETED
   │                                │
   ├── GUEST_CANCELED               ├── GUEST_CANCELED / HOST_CANCELED
   └── EXPIRED (결제 미완료 15분)
```

`ReservationState`: `PENDING · CONFIRMED · GUEST_CANCELED · HOST_CANCELED · COMPLETED · EXPIRED`

- **PENDING** — 예약 생성, 결제 대기. 이 시점에 날짜를 hold.
- **CONFIRMED** — 결제 완료([Payment](Payment) confirm)와 연동.
- **EXPIRED** — 결제 만료 스케줄러가 hold 해제하며 전이.
- **COMPLETED** — 체크아웃 이후. **리뷰 작성 자격**의 전제([Review](Review)).

## 날짜 중복 방지

`ReservationDate`로 예약 일자를 관리. 검색·예약 생성 시 겹치는 날짜가 있으면 `ALREADY_RESERVED`(409) 거부. 결제 흐름과 묶여, PENDING이 hold하고 만료 시 자동 해제([Payment](Payment) 스케줄러).

## 주요 값 객체
`ReservationDate`(체크인/아웃) · `GuestCounts`(성인/아동/유아) · `CancelReason`

## 조회
- 게스트 본인 예약 목록/상세 (숙소 이미지 포함)
- **지난 여행** 탭 — COMPLETED 예약 + 리뷰 작성 D-카운트다운

## 에러 코드 (RESERVATION_*)
`INVALID_RESERVATION_DATE` · `ALREADY_RESERVED` · `RESERVATION_NOT_FOUND` · `NOT_RESERVATION_OWNER` · `RESERVATION_NOT_CANCELABLE` · `NOT_PENDING_RESERVATION`
