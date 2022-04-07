## Section 13: 장애 처리와 Microservice 분산 추적
- CircuitBreaker
- Resilience4j
- Distributd Tracing
- Trace ID and Span ID
- Zipkin server 활용

### Microservice 통신 시 연쇄 오류

### CircuitBreaker
- 장애가 발생하는 서비스에 반복적인 호출이 되지 못하게 차단
- 특정 서비스가 정상적으로 동작하지 않을 경우 다른 기능으로 대체 수행 -> 장애 회피

### Spring Cloud Netflix Hystrix
- Spring Cloud Netflix Hystrix <= 더 이상 지원하지 않음.
- 대체제로 Resilience4j를 사용

