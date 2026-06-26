# ⭐ 숙소 검색 성능 개선 (~201×)

지도 기반 숙소 검색(bbox 범위 쿼리)의 풀스캔 문제를 **지오공간 인덱스**로 풀고, k6 부하 테스트로 효과를 **정량 검증**했다.

> 브랜치 `refactor/64-listing-search` · 측정일 2026-06-25 · 원자료: `loadtest/listing-search/RESULTS.md`

---

## 1. 문제 — 모든 bbox가 27~28초

초기 측정에서 중앙값이 이상했다. **결과가 0건인 빈 바다든, 전국이든 똑같이 ~28초.**

> 쿼리 비용이 결과 크기·검색 영역과 **무관** → 전 테이블 스캔의 직접 증거. 공간 인덱스가 안 먹고 있었다.

## 2. 원인 — QueryDSL이 인덱스를 죽이고 있었다

bbox 포함 판정에 `MBRContains`를 썼는데, QueryDSL에서 boolean 결과를 만들려고

```java
numberTemplate(MBRContains(...)).eq(1)   // ❌
```

처럼 `... = 1`로 감쌌다. 이러면 옵티마이저가 함수 결과를 비교식으로 보고 **공간 인덱스를 못 탄다** → 풀스캔.

## 3. 해결

| 변경 | 핵심 |
|---|---|
| **공간 함수를 boolean으로 등록** | `MBRContains`를 bare predicate로 렌더링(`SpatialFunctionContributor` + `META-INF/services` SPI 등록). `= 1` 래핑 제거 → 옵티마이저가 SPATIAL 인덱스 사용 |
| **전체 count → 근사 카운트(cap)** | 넓은 bbox의 `COUNT(*)`는 O(n). id를 **1001개까지만** 세고, 프론트는 `1001`이면 `1,000+`, 이하는 실개수 표시 |
| **슬로우 쿼리 로깅** | p6spy로 임계 초과 쿼리만 WARN. `@Profile("local")` 한정, 운영은 프록시 비활성(`decorator.datasource.enabled=false`)으로 무부하 |

근사 카운트 구현 (`ListingQueryRepositoryImpl`):

```java
private static final int COUNT_CAP = 1001;

private long countUpTo(ListingSearchCondition condition) {
    return queryFactory
        .select(listing.id)
        .from(listing)
        .where(filters(condition))
        .limit(COUNT_CAP)        // 1001개 넘으면 더 안 셈
        .fetch()
        .size();
}
```

## 4. 측정 설계 (공정성에 신경 씀)

- k6, bbox 케이스 6개(전국 worst ~ 빈 바다). **단일 쿼리 반복 금지** → 캐시 효과 아닌 **인덱스 효과** 측정
- `shared-iterations` + 전역 반복 인덱스로 **결정적 순회** → before/after 동일 시퀀스
- 지연 비교는 **같은 동시성(VUS=3)**으로 통일 (다른 VUS 비교는 큐잉 영향으로 불공정)

> 부하 테스트 데이터는 대량 시드로 채웠다. (시드 구성 — _작성 예정_)

## 5. 결과 (before vs after, 둘 다 VUS=3)

| 지표 | before | after | 개선 |
|---|---|---|---|
| 중앙값(med) | 27.94s | **139ms** | **~201×** |
| p95 | 47.31s | 1.34s | ~35× |
| max | **6m 00s** | 2.09s | — |
| 처리량 | 0.082 req/s | 9.6 req/s | **~117×** |
| 실패율 | 0% | 0% | — |

케이스별 중앙값:

| 케이스 | before | after | 개선 |
|---|---|---|---|
| sparse_sea (빈 영역) | 28.77s | 15.6ms | ~1,847× |
| nationwide (전국) | 28.04s | 70.9ms | ~396× |
| seoul | 27.85s | 78.6ms | ~354× |
| jeju | 27.79s | 156ms | ~178× |
| gangnam | 27.13s | 189ms | ~144× |
| busan | 27.76s | 1,290ms | ~21× |

**해석** — before는 전 케이스 동일 ~28s = 풀스캔 확정. after는 비용이 매칭 수에 비례(빈 영역 16ms ~ busan 1.3s) = 인덱스 작동. 꼬리도 max 6분 → 2.1s로 묶임.

## 6. 트러블슈팅 (회고 포인트)

부하 테스트 자체가 더 어려웠다.

1. **Cloudflare가 k6를 공격으로 차단** — 엣지에서 502/레이트리밋. 엣지를 측정하게 됨 + ToS 회색지대 → **origin 직타**로 우회.
2. **origin 도달 경로** — 8080(Spring)은 SG 차단, 443(nginx)만 열림. k6 `hosts` 매핑 + `insecureSkipTLSVerify`로 CF 우회, SNI/Host는 도메인 유지. `curl --resolve`로 `Server: nginx`·cf-ray 없음 검증.
3. **k6 메트릭명 버그** — `dur_sparse-sea`의 하이픈 불가(영숫자/언더스코어만) → sanitize.
4. **결과 파일 덮어쓰기 사고** — VUS=30 런이 같은 파일명으로 before.json을 덮어 메트릭 0. 터미널 출력 `.txt` 백업으로 복구. **교훈: 결과 파일명에 VUS 박기.**

## 7. 남은 과제

- **busan 핫스팟** — after에서 busan만 1.3s(더 큰 nationwide 71ms보다 느림). 인덱스 탔는데 이상 → `EXPLAIN ANALYZE` + 케이스별 `totalElements` 확인 필요.
- 측정이 라이브 edge 박스(도커 MySQL) 대상이라 RDS staged 구조 검증은 별도.
