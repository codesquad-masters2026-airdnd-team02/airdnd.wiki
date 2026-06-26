# Airdnd

Airbnb 클론 — 숙소 등록·검색·예약·결제까지 이어지는 풀스택 사이드 프로젝트. 본 위키는 **백엔드 설계와 문제 해결 과정**에 초점을 둔다.

> 팀: CodeSquad Team02 · 모노레포(`apps/backend`, `apps/frontend`)

---

## 한눈에 보기

| 구분 | 내용 |
|---|---|
| 백엔드 | Java 21 · Spring Boot 3.5 · Spring Security · JPA + QueryDSL |
| 데이터 | MySQL 8 · Flyway 마이그레이션 · 지오공간 인덱스(JTS / hibernate-spatial) |
| 인증 | 자체 폼 로그인 + Google OAuth2 → **JWT(쿠키, STATELESS)** |
| 결제 | Toss Payments (prepare → confirm → refund) + 만료 스케줄러 |
| 외부 연동 | Daum 우편번호 · Kakao 지오코딩/역지오코딩 · Google OAuth · Toss |
| API | springdoc OpenAPI → 프론트 SDK **자동 생성**(hey-api) |
| 운영 | Docker · GitHub Actions · AWS — _상세 작성 예정([Infra](Infra))_ |

---

## 읽을 거리 (추천 순서)

1. **[아키텍처](Architecture)** — 전체 구성과 데이터 흐름
2. **[⭐ 숙소 검색 성능 개선](Search-Performance)** — 풀스캔 → 지오공간 인덱스, k6로 정량 검증한 **중앙값 ~201× 개선**. 이 프로젝트의 하이라이트.
3. **[인증/인가](Auth)** — 세션 → JWT 무상태 전환, 폼+소셜 이중 경로
4. **[숙소·주소·좌표](Listing)** — 3개 외부 API의 신뢰 경계 설계
5. **[결제·환불](Payment)** — 외부 PG 연동의 멱등성·동시성·상태머신

---

## 도메인 한 줄 요약

- **member / auth** — 회원, 폼·소셜 로그인, JWT 발급
- **listing** — 숙소 등록(이미지·주소·좌표), 지도 기반 검색
- **reservation** — 날짜 중복 방지, 상태머신, 만료 처리
- **payment** — Toss 결제/환불, 결제 만료 스케줄러
- **review** — 완료 예약 한정 리뷰, 평점 집계 요약
- **wishlist** — 찜 목록 / 항목 관리
