# Section 7: Configuration Service
- [Spring Coud Config](#Spring-Coud-Config)
- Local git Repository
- Microservice에 적용
- Spring Bot Actuator
- Profiels 적용
- Remote Git Respository
- Native file Respository

## Spring Cloud Config
- 분산 시스템에서 서버, 클라이언트 구성에 필요한 설정 정보(application.yml)을 외부 시스템에서 관리
- 하나의 중앙화 된 저장소에서 구성 요소 관리 기능
- 각 서비스를 다시 빌드하지 않고, 바로 적응 가능
- 애플리케이션 배포 파이프라인을 통해 DEV-UAT-PROD 환경에 맞는 구성 정보 사용
- 우선 순위
  - bootstrap.yml
  - applicatino.yml
  - application-name.yml `=>user-service.yml`
  - application-name-<profile>.yml `=>user-service-dev.yml`
- Changed configuration valeus => 아래 3가지 방법이 있음.
  - 서버 재기동 `=>불편하고 좋지 않다.`
  - Actuator refresh `=>재부팅하지 않고 가능함.` =>구버전에서만 동작하는 것인지???
  - Spring Cloud Bus 사용 `=>Actuator을 사용하는 것보다 더 편리함.`
- Spring Cloud Config 서버 동작 확인
  - http://localhost:8888/ecommerce/default