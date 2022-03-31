# Section 8: Spring Cloud Bus
- Spring Cloud Bus
- RabbitMQ 설치
- 프로젝트 수정 - Actuator 추가
- 테스트

## Spring Cloud bus
- Previous - Changed cofnguration values
  - 서버 재기동 `=>서버를 재기동해야 하므로 의미 없음.`
  - Actuator refresh `=>수십~수백대의 Microservice에 모두 refresh를 날려줘야 하므로 매우 번거롭다.`
- 여기서는 Spring cloud bus 사용해 보자!!
  - 분산 시스템의 노드를 경량 메시지 브로커와 연결
  - 상태 및 구성에 대한 변경 사항을 연결된 노드에게 전달 (Broadcast)
- Spring Cloud Bus
  - AMQP (Advanced Message Queuing Protocol), 메시지 지향 미들웨어를 위한 개방형 표준 응용 계층 프로토콜
    - 메시지 지향, 큐잉, 라우팅 (P2P, Publisher-Subcriber), 신뢰성, 보안
    - Erlang, RabbitMQ에서 사용
  - Kakka 프로젝트
    - Apache Sofrware Foundation이 Scala 언어로 개발한 오픈 소스 메시지  브로커 프로젝트
    - 분산형 스트리밍 플랫폼
    - 대용량의 데이터를 처리 가능한 메시징 시스템
  - RabbitMQ vs Kakfa
    - RabbitMQ
      - 메시지 브로커
      - 초 당 20+ 메시지를 소비자에게 전달
      - `메시지 전달 보장`, 시스템 간 메시지 전달
      - 브로커, 소비자 중심
    - Kafka
      - `초 당 100k+ 이상의 대량의 이벤트 처리`
      - Pub/Sub Topic에 메시지 전달
      - Ack를 기다리지 않고 전달 가능
      - 생산자 중심
- Actuator bus-refresh Endpoint
  - 분산 시스템의 노드를 경량 메시지 브로커와 연결
  - 상태 및 구성에 대한 변경 사항을 연결된 노드에게 전달 (Broadcast)

- RabbitMQ 설치
