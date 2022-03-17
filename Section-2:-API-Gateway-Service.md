# Section 2: API Gateway Service
[API Gateway Service 개요](#API-Gateway-Service-개요)  
[Netflix Ribbon과 Zuul](#Netflix-Zuul-구현)  
[Spring Cloud Gateway - 기본](#Spring-Cloud-Gateway---기본)  
[Spring Cloud Gateway - Filter](#Spring-Cloud-Gateway---Filter)  
[Spring Cloud Gateway - Eureka 연동](#Spring-Cloud-Gateway---Eureka-연동)  
[Spring Cloud Gateway - Load Balancer](#Spring-Cloud-Gateway---Load-Balancer)  

## API Gateway Service 개요
- 인증 및 권한 부여
- 서비스 검색 통합
- 응답 캐싱
- 정책, 회로 차단기 및 QoS 다시 시도
- 속도 제한
- 부하 분산
- 로깅, 추적, 상관 관계
- 헤더, 쿼리 문자열 및 청구 변환
- IP 허용 목록에 추가

## Netflix Zuul 구현
- Spring Boot: 2.4.0 이하 에서 지원함. (최신 버전의 Spring Cloud Routing에서는 Zuul 지원하지 않음.)
- First Service, Second Service
  - Spring Boot: 2.3.8
  - Developer Tools: Lombok
  - Web: Spring Web
- Zuul Service
  - Spring Boot: 2.3.8
  - Web: Spring Web
  - Spring Cloud Routing: Zuul (API Gateway 역할) `@EnableZuulProxy`
    - ZuulFilter

## Spring Cloud Gateway - 기본
- Developer Tools: Spring Boot DevTools
- Spring Cloud Discovery: Eureka Discovery Client
- Spring Cloud Routing: Gateway

## Spring Cloud Gateway - Filter
- Filter using Java Code - FilterConfig.java
