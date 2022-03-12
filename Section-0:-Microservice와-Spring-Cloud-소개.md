## Software Architecture
- Antifragile
  - Auto scaling
  - Microservices
  - Chaos engineering
  - Continuous deployments

## Cloud Native Architecture
- 확장 가능한 아키텍처
- 탄력적 아키텍처
- 장애 격리 (Fault isolation)
  - 특정 서비스에 오류가 발생해도 다른 서비스에 영향을 주지 않음.

## Cloud Native Application
- Microservices
- CI/CD
  - 지속적인 통합, CI(Continuous Integration)
    - 통합 서버, 소스관리(SCM), 빌드 도구, 테스트 도고
    - ex) Jenkins, Team CI, Travis CI
  - 지속적 배포
    - Continuous Delivery
    - Continuous Deployment
    - Pipe line
  - 카나리 배포와 블루 그린 배포
- DevOps
  - Development + Operations + QA(Quality Assurance)
- Containers
  - Container 가상화
## 12 Factors (https://12factor.net/)
- 12 Factors + 3 (피보탈에서 3가지를 더해 15가지를 제시함.)
  - 2. API first
  - 14. Telemetry
  - 15. Authentication and authorization
## Monolithic vs MSA
- Monolith vs Front & Back vs Microservice Architecture
## Microservice
## SOA와 MSA 와의 차이점
- 서비스의 공유 지향점
  - SOA -  재사용을 통한 비용 절감
  - MSA - 
## Microservice Architecture Structures 
- 참고: https://waspro.tistory.com/432
![image](https://user-images.githubusercontent.com/78452555/158013019-15e7bf8f-afe1-4556-846e-d02db429a324.png)
- MSA 표준 구성 요소
  - CNCF(Cloud Native Computing Foundation)
- MSA 기반 기술
![image](https://user-images.githubusercontent.com/78452555/158013438-7326e7bb-c74a-4a57-9755-40bdae55f658.png)
## Spring Cloud
- Centralized configuration management
  - Spring Cloud config Server
- Location transparency
  - Naming Server(Eureka)
- Load Distribution (Load Balancing)
  - Ribbon(Client Side)
  - Spring Cloud Gateway
- Easier REST Clients
  - Feign Client
- Visibility and monitoring
  - Zipkin Distributed Tracing
  - Netflix API gateway
- Fault Tolerance
  - Hystrix