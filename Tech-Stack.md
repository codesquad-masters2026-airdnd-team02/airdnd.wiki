# 기술 스택과 선택 이유

## 백엔드

| 기술 | 버전 | 선택 이유 |
|---|---|---|
| Java | 21 | LTS, 최신 언어 기능 |
| Spring Boot | 3.5 | 표준 웹/보안/데이터 스택 |
| Spring Security | — | 폼 + OAuth2 + JWT 인증 ([Auth](Auth)) |
| JPA (Hibernate) | — | 도메인 중심 영속성 |
| QueryDSL | 5.1 | 타입 안전 동적 쿼리 (검색/집계) |
| MySQL | 8.0 | 관계형, 공간 인덱스 지원 |
| Flyway | — | 스키마 버전 관리 ([Database](Database)) |
| JTS + hibernate-spatial | — | 좌표 공간 타입 + 인덱스 ([성능](Search-Performance)) |
| springdoc-openapi | 2.8 | OpenAPI 스펙 자동 생성 ([Codegen](API-Codegen)) |
| jjwt | 0.12 | 자체 JWT 발급/검증 |
| p6spy | — | 로컬 슬로우 쿼리 로깅 |

## 프론트엔드

| 기술 | 선택 이유 |
|---|---|
| React 19 + TypeScript | SPA, 타입 안전 |
| Vite 5 | 빠른 번들 (Node 20 호환 위해 5 고정) |
| React Router 7 | 라우팅 |
| TanStack Query | 서버 상태 캐싱 (생성된 훅과 결합) |
| hey-api openapi-ts | 백엔드 스펙 → SDK 자동 생성 |
| Toss Payments SDK | 결제창 |
| framer-motion | 애니메이션 |

## 외부 연동
Toss Payments(결제/환불) · Kakao(지오코딩/역지오코딩) · Daum(우편번호) · Google(OAuth2)

## 인프라
Docker · GitHub Actions(CI + 이미지 퍼블리시) · AWS(VPC + EC2 + nginx) · k6(부하 테스트)

---

### 주목할 결정들
- **세션 대신 JWT 무상태** — 확장성·SPA ([Auth](Auth))
- **좌표를 신뢰의 원천으로** — 클라 입력 위변조 차단 ([Listing](Listing))
- **공간 인덱스를 옵티마이저가 타게 직접 렌더링** — 검색 ~201× ([성능](Search-Performance))
- **API 계약 단일화** — OpenAPI → 프론트 SDK 자동 생성 ([Codegen](API-Codegen))
