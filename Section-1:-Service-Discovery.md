## Section 1: Service Discovery
: 외부의 서비스들이 Microservice를 찾을 수 있도록 해주는 것.
- Spring Cloud Netflix Eureka
- Eureka Service Discovery - 프로젝트 생성
- User Service = 프로젝트 생성
- User Service - 등록
  - 명령어로 실행하기
    ```
    $ ./mvnw spring-boot:run -Dspring-boot.run.jvmArguments='-Dserver.port=9003'
    ```
  - 명령어로 clean하고 재빌드 후 실행하기
    ```
    $ ./mvnw clean
    $ ./mvnw compile package
    $ java -jar -Dserver.port=9004 ./target/user-service-0.0.1-SNAPSHOT.jar  =>java -jar를 이용해서 실행하는 것도 가능함.
    ```
- User Service - Load Balancer

### 참고 사이트
- [Spring Cloud] Service Discover Server로 Netflix Eureka 이용하기: https://wonit.tistory.com/495