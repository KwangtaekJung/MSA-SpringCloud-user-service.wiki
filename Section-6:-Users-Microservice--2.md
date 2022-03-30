# Section 6: Users Microservice  2
- Users Microservice - Login
- JWT (Json Web Token)
- API Gateway service - AuthorizationHeaderFilter

## Users Microservice - Login
- /login API는 Spring Security에서 제공한다. 직접 만들지 않고도 테스트 가능함.
- 로그인 처리 절차
  - AuthenticationFilter::attemptAuthentication()
  - UsernamePasswordAuthenticationToken
  - UserDetailService::loaduserByusername() -> UserRepository::findByEmail()
  - AuthenticationFilter::successfulAuthentication()
    - 인증 성공 시 사용자에게 Token 발행
      - Jwts.builder()
      - response.addHeader("token", jwt)