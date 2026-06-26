# 결제 · 환불 (Toss Payments)

외부 PG(Toss) 연동의 핵심 난제 — **금액 위변조, 중복 결제, 동시성, 미완료 결제 정리** — 를 다룬다.

> 코드: `domain/payment/PaymentService`, `PaymentExpirationScheduler`, `global/config/RestClientConfig` · `TossProperties`

---

## 결제 흐름 (prepare → confirm)

```
1. prepare  POST /api/payments/prepare
   - 예약을 비관적 락으로 잠그고 PENDING 검증
   - orderId(UUID) 발급, Payment(READY) 저장
   - 프론트에 결제창 파라미터 반환

2. (프론트) Toss 결제창 → paymentKey 수령

3. confirm  POST /api/payments/confirm
   - 서버가 저장해 둔 금액과 요청 금액 일치 검증
   - Toss /confirm 호출 (Idempotency-Key 첨부)
   - 성공 시 Payment.complete + Reservation.confirm
```

## 설계 포인트

### 1. 금액은 서버가 신뢰의 원천
클라가 보낸 금액을 믿지 않는다. prepare 때 **예약 총액으로 Payment를 만들고**, confirm 때 요청 금액이 그 값과 같은지 검증(`NOT_EQUAL_INFO_PAYMENT`). 금액 조작 결제 차단.

```java
if(!payment.isEqualAmount(request.amount())){
    throw new BusinessException(ErrorCode.NOT_EQUAL_INFO_PAYMENT);
}
```

### 2. 멱등성 — Toss Idempotency-Key
confirm/cancel 호출에 `Idempotency-Key`를 붙여 **네트워크 재시도로 인한 이중 승인/환불**을 막는다.

```java
.header("Idempotency-Key", "confirm-" + payment.getOrderId())
```

### 3. 동시성 — 비관적 락
prepare에서 예약을 `findForUpdate`(SELECT … FOR UPDATE)로 잠가, 같은 예약에 대한 **동시 결제 시도**를 직렬화. 이미 Payment가 있으면 새로 만들지 않고 기존 것을 반환(중복 생성 방지).

### 4. 미완료 결제 자동 정리 — 스케줄러
사용자가 결제창에서 이탈하면 READY 상태가 영원히 남고 **예약 날짜(hold)가 묶인다**. 1분 주기 스케줄러가 15분 초과 READY 결제를 쓸어담아 취소 + 예약 hold 해제.

```java
@Scheduled(fixedDelay = 60_000)
public void sweepExpiredPayments() {
    LocalDateTime threshold = LocalDateTime.now().minusMinutes(15);
    // READY & createdAt < threshold → cancel + releaseHold
}
```

> `expire()`는 다시 한 번 `isReady()`를 확인 → 스케줄러와 정상 confirm이 경합해도 안전(이미 완료면 no-op).

## 상태 머신

```
Payment:   READY ──confirm──▶ DONE ──refund──▶ REFUNDED
             │
             └──(15분 만료 / 실패)──▶ CANCELED / FAILED
```

`PaymentStatus`: `READY · DONE · CANCELED · FAILED · REFUNDED`

## 환불
완료(DONE) 결제만 환불 가능. Toss `/cancel` 호출 + 금액 검증(`NOT_EQUAL_REFUND_AMOUNT_PAYMENT`), 중복 환불 차단(`ALREADY_REFUNDED_PAYMENT`). 환불 성공 시 예약도 취소 상태로 전이.

## 에러 코드 (PAYMENT_*)
`ALREADY_IN_PROGRESS` · `NOT_READY` · `NOT_EQUAL_INFO` · `CONFIRM_FAILED(502)` · `ALREADY_DONE` · `REFUND_FAILED(502)` · `ALREADY_REFUNDED` 등 11종으로 PG 연동의 각 실패 경로를 명시적으로 구분 → 프론트가 분기 처리 가능.
