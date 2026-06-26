# 아키텍처

## 시스템 구성

```
   ┌─────────────┐   REST(JSON)    ┌───────────────────────────┐
   │ React (SPA) │ ──────────────▶ │   Spring Boot (Java 21)    │
   │  TS + Vite  │ ◀────────────── │   Security · JPA · QueryDSL │
   └─────────────┘  JWT(쿠키)       └───┬───────────┬─────────┬──┘
                                        │           │         │
                                ┌───────▼──┐  ┌──────▼────┐  ┌─▼───────────────┐
                                │ MySQL 8  │  │  외부 PG   │  │ 외부 지도/인증 API │
                                │ +공간인덱스│  │  (Toss)    │  │ Kakao·Daum·Google │
                                └──────────┘  └───────────┘  └─────────────────┘
```

프론트(React)와 백엔드(Spring)는 완전히 분리. 통신은 REST(JSON), 인증은 **HttpOnly 쿠키에 담긴 JWT**로 무상태 처리한다.

> 배포 토폴로지(리버스 프록시·네트워크 등)는 [CI/CD · 인프라](Infra) 참고 — _작성 예정_.

## 백엔드 패키지 구조

도메인형 패키징. 도메인 간 결합을 낮추고 공통 관심사는 `global`로 분리했다.

```
codesquad.airdnd
├── domain
│   ├── member / auth      # 회원, 폼·소셜 로그인
│   ├── listing            # 숙소 등록·검색 (entity / repository / dto)
│   ├── reservation        # 예약 상태머신
│   ├── payment            # Toss 결제·환불·만료 스케줄러
│   ├── review             # 리뷰 + 평점 집계
│   └── wishlist           # 찜
└── global
    ├── auth (jwt, security)  # JWT 발급/검증, UserDetails
    ├── config               # Security, QueryDSL, RestClient, Spatial …
    ├── geocoding / region   # Kakao 좌표↔지역코드
    ├── response             # ApiResponse, Page/Cursor 응답 공통 포맷
    └── exception            # ErrorCode, 전역 핸들러
```

## 레이어

전형적 Controller → Service → Repository 3계층. 조회 복잡 쿼리는 QueryDSL 커스텀 리포지토리(`*QueryRepositoryImpl`)로 분리해 타입 안전성과 동적 조건을 챙겼다.

- **Controller** — 입력 검증(`@Valid`), 인증 주체 주입(`@CurrentMember` 커스텀 ArgumentResolver), `ApiResponse`로 포장
- **Service** — 트랜잭션 경계, 도메인 규칙, 외부 API 호출 조율
- **Repository** — JPA(기본 CRUD) + QueryDSL(검색/집계)

## 핵심 설계 결정 (요약)

| 결정 | 이유 | 상세 |
|---|---|---|
| 세션 → JWT 무상태 | 수평 확장·SPA 친화 | [Auth](Auth) |
| 좌표를 신뢰의 원천으로 | 클라 입력(지역코드) 위변조 차단 | [Listing](Listing) |
| 공간 인덱스 직접 렌더링 | 옵티마이저가 인덱스 타게 | [Search-Performance](Search-Performance) |
| OpenAPI → 프론트 SDK 생성 | 계약 단일화, 타입 드리프트 제거 | [API-Codegen](API-Codegen) |
| Flyway 버전 마이그레이션 | 스키마 변경 추적·재현 | [Database](Database) |
