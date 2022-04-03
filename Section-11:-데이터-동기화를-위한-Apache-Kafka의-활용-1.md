# Section 11: 데이터 동기화를 위한 Apache Kafka의 활용 1
- Kafka 란?
- Kafka 설치
- kafka PRoducer / Consumer
- Kafka Connect

## Apache Kafka
- Apache Sofrware Foundation의 Scalar 언어로 된 오픈 소스 메시지 브로커 프로젝트
  - Open Source Message Broker Project
- 실시간 데이터 피드를 관리하기 위해 통일된 높은 처리량, 낮은 지연 시간을 지닌 플랫폼 제공
- 모든 시스템으로 데이터를 실시간 전송하여 처리할 수 있는 시스템
- 데이터가 많아지더라도 확장이 용이한 시스템
- Kafka Broker
  - 실행 된 Kafka 애플리케이션 서버
  - 3대 이상의 Broker Cluster 구성
  - Zookeeper 연동 (Cluster로 구성된 Kafka Broker 서버를 코디네이팅하는 역할)
  - n개 Broker 중 1대는 Controller 기능 수행

## Kafka 설치
