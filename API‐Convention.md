# API 규약 · 에러 처리

모든 응답을 단일 포맷으로 감싸고, 도메인 에러를 코드화했다.

> 코드: `global/response/*`, `global/exception/*`

---

## 통일 응답 포맷 — ApiResponse<T>

```java
{
  "success": true,
  "code": "SUCCESS",
  "data": { ... },
  "message": null,
  "errors": null
}
```

- `@JsonInclude(NON_NULL)` → null 필드는 응답에서 생략
- 성공: `ApiResponse.success(data)` / 실패: `ApiResponse.error(errorCode)`
- 페이지네이션: `PageResponse`(오프셋), `CursorPageResponse`(커서) 두 형태 제공

## 에러 코드 카탈로그 — ErrorCode

`(HttpStatus, 코드, 메시지)` enum으로 도메인별 실패를 명시.

```java
ALREADY_RESERVED(HttpStatus.CONFLICT, "RESERVATION_002", "선택하신 날짜는 이미 예약되었습니다."),
INVALID_LOCATION(HttpStatus.BAD_REQUEST, "LISTING_004", "서비스 지역(대한민국) 외의 좌표입니다."),
CONFIRM_FAILED_PAYMENT(HttpStatus.BAD_GATEWAY, "PAYMENT_005", "결제 도중 문제가 생겼습니다."),
```

도메인 접두사(`MEMBER_` `LISTING_` `RESERVATION_` `PAYMENT_` `REVIEW_` `WISHLIST_`)로 그룹화. 프론트는 `code`로 분기, `message`로 사용자에게 표시.

> **설계 의도**: HTTP 상태(409 등)만으로는 "왜 충돌인지" 구분이 안 된다. 안정적인 코드 문자열을 따로 둬 프론트가 케이스별 UX를 분기할 수 있게 했다. 특히 결제는 11종으로 세분화([Payment](Payment)).

## 전역 예외 처리 — GlobalExceptionHandler

- `BusinessException`(ErrorCode 보유) → 해당 status + ApiResponse.error
- `@Valid` 검증 실패 → `INVALID_INPUT_VALUE` + 필드별 `errors`(field/value/reason)
- 미처리 예외 → `INTERNAL_SERVER_ERROR`(500)

```java
"errors": [
  { "field": "latitude", "value": "200", "reason": "위도는 -90~90 이어야 합니다." }
]
```
