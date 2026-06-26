# 인증 / 인가

세션 방식에서 **JWT 무상태(STATELESS)**로 전환. 자체 폼 로그인과 Google 소셜 로그인 **두 경로**가 같은 JWT 발급으로 수렴한다.

> 코드: `global/config/SecurityConfig`, `global/auth/jwt/*`, `domain/auth/*`

---

## 왜 JWT 무상태인가

- 서버 세션 저장소 없음 → **수평 확장**에 유리
- SPA + 모바일 친화 (서버 리다이렉트 대신 401 반환)
- 트레이드오프: 토큰 무효화가 까다로움 → 액세스 토큰 수명 짧게, 쿠키 기반으로 관리

## 토큰 전달 — HttpOnly 쿠키

토큰을 응답 바디/로컬스토리지가 아니라 **쿠키**로 내린다.

- `HttpOnly` → JS 접근 불가, **XSS로 토큰 탈취 차단**
- `SameSite=Lax` → CSRF 위험 완화 (그래서 CSRF 토큰 미사용)
- 매 요청 `JwtAuthenticationFilter`가 쿠키의 액세스 토큰으로 `SecurityContext` 복원

## 인증 두 경로

```
A. 자체 로그인
   POST /api/auth/login
     → AuthenticationManager (UserDetailsService + BCrypt 검증)
     → JwtProvider 토큰 발급 → 쿠키 Set-Cookie

B. 소셜 로그인 (Google OAuth2)
   /oauth2/authorization/google
     → CustomOAuth2UserService (회원 매핑/가입)
     → OAuth2SuccessHandler 에서 동일하게 JWT 발급 → 쿠키
```

두 경로 모두 **결과물은 같은 JWT** → 이후 인가 로직은 로그인 방식을 몰라도 된다.

## 인가 정책 (요지)

```java
.requestMatchers("/api/auth/**", "/oauth2/**",
                 "/v3/api-docs/**", "/swagger-ui/**").permitAll()
// 비회원도 숙소 조회는 가능 — 단 GET으로만 스코프
.requestMatchers(HttpMethod.GET, "/api/listings/**").permitAll()
.anyRequest().authenticated()
```

> ⚠️ **함정 메모**: `/api/listings/**`를 GET으로 스코프하지 않으면 `POST /api/listings/{id}/reservations`(예약 생성)까지 열린다. HTTP 메서드 한정이 핵심.

## 인증 주체 주입

컨트롤러에서 `@CurrentMember` 커스텀 어노테이션 + `LoginArgumentResolver`로 현재 회원을 깔끔히 받는다. `SecurityContext`를 직접 뒤지는 보일러플레이트 제거.

```java
@PostMapping("/api/wishlists")
public ApiResponse<...> create(@CurrentMember CurrentMemberInfo member, ...) { ... }
```

## 보안 결정 정리

| 항목 | 선택 | 이유 |
|---|---|---|
| 세션 | STATELESS | 확장성·SPA |
| 토큰 저장 | HttpOnly 쿠키 | XSS 토큰 탈취 방지 |
| CSRF | 토큰 미사용 + SameSite=Lax | 무상태 쿠키의 CSRF 완화 |
| 비밀번호 | BCrypt | 단방향 해시 |
| 미인증 응답 | 401 (리다이렉트 X) | SPA 친화 |
| 공개 엔드포인트 | GET 한정 화이트리스트 | 쓰기 작업 노출 차단 |
