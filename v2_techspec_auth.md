# 인증/인가 도메인 테크스펙

## SecurityFilterChain 목록

- ApiFilterChain
- RefreshFilterChain
- LoginFilterChain
- FallbackFilterChain

## 각 SecurityFilterChain별 상세

### ApiFilterChain

**의존성**

- `JwtDecoder`
- `AccessTokenFailAuthenticationEntryPoint`

**인증 로직**

- 유효한 Access Token이 확인되지 않을 시 401(invalid-token)
  - 프론트는 해당 오류 시 Access Token 발급 API로 리다이렉트

Spring OAuth2 Resource Server 확장이 제공하는 기본 설정을 최대한 이용하였으나, JwtDecoder는 기본 제공하지 않는 것으로 파악하여 JwtDecoder만 직접 구현함

<details>
<summary>Config</summary>

```
http
                .securityMatcher("/api/**")
                .csrf(AbstractHttpConfigurer::disable)
                .cors(AbstractHttpConfigurer::disable)
                .formLogin(AbstractHttpConfigurer::disable)
                .httpBasic(AbstractHttpConfigurer::disable)
                .oauth2Login(AbstractHttpConfigurer::disable)
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
                )
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers(
                                "/error",
                                "/api/v1/users/me/profile-image",
                                "/public"
                        ).permitAll()
                        .anyRequest().authenticated()
                )
                .oauth2ResourceServer(oauth2 -> oauth2
                        .jwt(jwt -> jwt
                                .decoder(jwtDecoder)
                        )
                        .authenticationEntryPoint(entryPoint)
                )
                .exceptionHandling(exception -> exception
                        .authenticationEntryPoint(entryPoint)
                )
                .build();
```
</details>

HttpSecurity

| 속성 | 설정값 |
| --- | --- |
| securityMatcher | "/api/**" |
| csrf | 비활성화 |
| cors | 비활성화 |
| formLogin | 비활성화 | 
| httpBasic | 비활성화 |
| oAuthLogin | 비활성화 |
| sessionManagement | Stateless |
| permitAll | "/error", "/api/v1/users/me/profile-image", "/public" |
| authenticated | 나머지 |
| exceptionHandling | `AccessTokenFailAuthenticationEntryPoint` |

oauth2ResourceServer

| 속성 | 설정값 |
| --- | --- |
| jwt.decoder | `jwtDecoder` |
| authenticationEntryPoint | `AccessTokenFailAuthenticationEntryPoint` |

### RefreshFilterChain

**의존성**

- `RefreshFilter`
- `RefreshAuthentication`
- `RefreshTokenManager`
- `RefreshAuthorizationProvider`
- `RefreshTokenFailAuthenticationEntryPoint`

**인증 로직**

- 유효한 Refresh Token이 없으면 401 (invalid_grant)

<details>
<summary>Config</summary>

```
var authManager = http.getSharedObject(AuthenticationManager.class);
        return http
                .securityMatchers(
                        matchers -> matchers
                                .requestMatchers(
                                        PathPatternRequestMatcher.pathPattern(HttpMethod.POST, "/api/v1/auth/user-session/refresh"),
                                        PathPatternRequestMatcher.pathPattern(HttpMethod.DELETE, "/api/v1/auth/user-session")
                                )
                )
                .csrf(AbstractHttpConfigurer::disable)
                .cors(AbstractHttpConfigurer::disable)
                .formLogin(AbstractHttpConfigurer::disable)
                .httpBasic(AbstractHttpConfigurer::disable)
                .oauth2Login(AbstractHttpConfigurer::disable)
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
                )
                .authorizeHttpRequests(auth -> auth
                        .anyRequest()
                        .authenticated()
                )
                .addFilterBefore(
                        new RefreshFilter(authManager), AuthorizationFilter.class
                )
                .exceptionHandling(exception -> exception
                        .authenticationEntryPoint(entryPoint)
                )
                .build();
```
</details>

HttpSecurity

| 속성 | 설정값 |
| --- | --- |
| securityMatcher | POST /api/v1/user/auth-session/refresh, DELETE /api/v1/user/auth-session |
| csrf | 비활성화 |
| cors | 비활성화 |
| formLogin | 비활성화 | 
| httpBasic | 비활성화 |
| oAuthLogin | 비활성화 |
| sessionManagement | Stateless |
| authenticated | 모든 요청 |
| exceptionHandling | `RefreshTokenFailAuthenticationEntryPoint` |

### LoginFilterChain

**의존성**

- `JwtDecoder`

**인증 로직**

- 유효한 Access Token이 확인되지 않을 시 oAuth2Login
  - 로그인 성공 시 OAuthAccount 테이블과 반환된 OIDC Id Token을 이용하여 로그인한 사용자가 서비스의 기존 회원인지 검증
    - 기존 회원에 해당하지 않을 시 해당 정보를 바탕으로 신규 회원 등록 및 로그인 절차 진행 

실제 로그인을 수행한다. (따라서 로그인 관련 DSL이 유일하게 활성화됨)

또한 OAuth 로그인 과정에서 발생하는 콜백이 불필요한 인증/인가 절차를 거치지 않도록 한다.

<details>
<summary>Config</summary>

```
http
                .securityMatchers(
                        matchers -> matchers.requestMatchers(
                                PathPatternRequestMatcher.pathPattern(HttpMethod.POST, "/api/v1/user/auth-session"),
                                PathPatternRequestMatcher.pathPattern(HttpMethod.GET, "/oauth2/**"),
                                PathPatternRequestMatcher.pathPattern(HttpMethod.GET, "/login/oauth2/code/**")
                        )
                )
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers(
                                PathPatternRequestMatcher.pathPattern(HttpMethod.POST, "/api/v1/user/auth-session"),
                                PathPatternRequestMatcher.pathPattern(HttpMethod.GET, "/oauth2/**"),
                                PathPatternRequestMatcher.pathPattern(HttpMethod.GET, "/login/oauth2/code/**")
                        ).permitAll()
                        .anyRequest().authenticated()
                )
                .sessionManagement(session ->
                        session.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED))
                .csrf(AbstractHttpConfigurer::disable)
                .cors(AbstractHttpConfigurer::disable)
                .formLogin(AbstractHttpConfigurer::disable)
                .httpBasic(AbstractHttpConfigurer::disable)
                .oauth2Login(auth -> auth
                        .successHandler(oidcLoginSuccessHandler)
                )
                .build();
```
</details>

HttpSecurity

| 속성 | 설정값 |
| --- | --- |
| securityMatcher | POST /api/v1/user/auth-session, GET /oauth2/**, GET /login/oauth2/code/** |
| csrf | 비활성화 |
| cors | 비활성화 |
| formLogin | 비활성화 | 
| httpBasic | 비활성화 |
| oAuthLogin | 활성화 |
| sessionManagement | If Required |
| permitAll | POST `/api/v1/user/auth-session`, GET `/oauth2/**`, GET `/login/oauth2/code/**` |

oauth2Login

| 속성 | 설정값 |
| --- | --- |
| successHandler | `OidcLoginSuccessHandler` |

### FallbackFilterChain

기본적으로 유효하지 않은 주소에 대한 요청을 차단하며, 모니터링용 API들은 서비스의 핵심 API는 아니지만 필요하므로 허용한다

<details>
<summary>Config</summary>

```
http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers(
                                EndpointRequest.to(HealthEndpoint.class)
                        ).permitAll()
                        .requestMatchers(
                                EndpointRequest.to(PrometheusScrapeEndpoint.class)
                        ).permitAll()
                        .requestMatchers("/public/**")
                        .permitAll()
                        .dispatcherTypeMatchers(DispatcherType.ERROR)
                        .permitAll()
                        .anyRequest()
                        .denyAll()
                )
                .build();
```
</details>

HttpSecurity

| 속성 | 설정값 |
| --- | --- |
| permitAll | 헬스 체크 엔드포인트, 프로메테우스 엔드포인트, "/public/**", ERROR Dispatcher |
