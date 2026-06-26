# OpenAPI → 프론트 SDK 자동화

백엔드가 **API 계약의 단일 출처**. 프론트는 손으로 타입을 안 쓴다.

> 코드: `apps/backend` springdoc · `apps/frontend/openapi-ts.config.ts`

---

## 파이프라인

```
Spring (springdoc-openapi)
   → /v3/api-docs (OpenAPI 3 스펙)
   → openapi.json (커밋)
   → hey-api openapi-ts (npm run generate:api)
   → src/shared/api/generated/  (타입 + SDK + react-query 훅)
```

## 이유

- **타입 드리프트 제거** — 백엔드 DTO가 바뀌면 스펙이 바뀌고, 재생성하면 프론트 타입이 컴파일 단계에서 깨진다 → 런타임 전에 발견.
- **수기 클라이언트 코드 0** — fetch 래퍼·요청 타입·응답 타입·react-query 훅까지 생성.
- **계약 우선** — `operationId` 기반으로 함수명이 안정적.

## 생성 설정 요지

```ts
// openapi-ts.config.ts
input: process.env.OPENAPI_URL ?? "./openapi.json",   // 기본은 커밋된 스펙
output: { path: "src/shared/api/generated" },
plugins: [
  { name: "@hey-api/client-fetch", runtimeConfigPath: "../hey-api" },
  { name: "@hey-api/sdk", operationId: true },
  "@tanstack/react-query",
],
```

- 기본 입력은 **커밋된 `openapi.json`** → CI/CD에서 백엔드를 띄울 필요 없음.
- 라이브 스펙으로 갱신: `OPENAPI_URL=http://localhost:8080/v3/api-docs npm run generate:api`
- `generated/`는 빌드 산출물 → gitignore, format/lint 제외로 빌드 안정성↑.
