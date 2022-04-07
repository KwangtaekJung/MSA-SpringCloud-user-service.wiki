# Section 14: Microservice 모니터링
- Hystrix Dashborad + Turbine Server
- Micrometer
- Prometheus
- Grafana

### Turbine Server
- 마이크로 서비스에 설치된 Hystrix 클라이언트의 스트림을 통합
  - 마이크로 서비스에서 생성되는 Hystrix 클라이언트 스트림 메시지를 터빈 서버로 수집

### Micrometer + Monitoring
- Micrometer
  - JVM 기반의 애플리케이션의 Metrics 제공
  - Spring Framework 5, Spring Boot 2부터 Spring의 Metrics 처리
  - Prometheus 등의 다양한 모니터링 시스템 지원
- Timer
  - 짧은 지연 시간, 이벤트의 사용 빈도를 측정
  - 시계열로 이벤트의 시간, 호출 빈도 등을 제공
  - @Timed 제공
- Actuator의 endpoint에 metrics, prometheus 추가
  - welcome, status api에 @Timed 추가
  - postman 이용해 호출한다.
    - http://host.docker.internal:54042/actuator/metrics 에서 확인 가능 (실제 호출하기 전에는 안보임.)
    - http://host.docker.internal:54042/actuator/prometheus
