# Section 10: Microservice 간 통신
- Communication types
- RestTemplate
- Feign Client - Log, Exception
- ErrorDecoder
- Multiple Orders ervice

## Communication Types
- Synchronous HTTP communication
- Asynchronous communication over AMQP

## RestTemplate

## Feign Web Service Client
- FeigClient -> HTTP Client
  - REST Call을 추상화 한 Spring Cloud Netflix 라이브러리
- 사용 방법
  - 호출하려는 HTTP Endpoint에 대한 interface 생성
  - @FeignClient 선언
- Load balanced 지원

## FeignClient 로그 사용


## FeignException
- FeignException 발생  `=>원래 발생하는 Exception이 아닌 FeignException 발생함.`
- 