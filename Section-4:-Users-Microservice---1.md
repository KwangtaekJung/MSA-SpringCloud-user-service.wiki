# Users Mocroservice 1
[Users Microservice 개요](#Users-Microservice-개요)  
[Users Microservice 프로젝트 생성](#Users-Microservice-프로젝트-생성)  
[Users Microservice DB](#Users-Microservice-DB)  
[Users Microservice 회원 가입](#Users-Microservice-회원-가입)  
[Users Microservice Security](#Users-Microservice-Security)  


## Users Microservice 개요
- APIs  

|기능|URI(API Gateway 사용 시)|URI(API Gateway 미 사용 시)|HTTP Method|
|--|--|--|--|
|사용자 정보 등록|/user-service/users|/users|POST|
|전체 사용자 조회|/suer-service/users|/suers|GET|
|사용자 정보, 주문 내역 조회|/user-service/users/{user_id}|/users/{user_id}|GET|
|작동 상태 확인|/user-service/suers/health_check|/users/health_check|GET|
|환영 메시지|/user-service/users/welcome|/users/welcome|GET|

## Users Microservice 프로젝트 생성
- Dependencies
  - DevTools, Lombok, Web, Eureka Discovery Client
  - Spring Boot 2.4.1

## Users Microservice DB
- H2 Database
  - 자바로 작성된 오픈 소스 RDBMS
  - Embedded, Server-Client 가능
  - JPA 연동 가능
  - h2.1.4.198 이 후 버전부터는 보안 문제로 자동으로 데이터베이스 생성하지 않음.

## Users Microservice 회원 가입

## Users Microservice Security
- Authentication + Authorization
- BCryptPasswordEncoder
  - Password를 해싱 하기 위해 Bcrypt 알고리즘 사용
  - 랜덤 Salt를 부여하여 여러 번 Hash를 적용한 암호화 방식
