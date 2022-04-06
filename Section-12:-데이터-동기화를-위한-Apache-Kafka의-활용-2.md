# Section 12: 데이터 동기화를 위한 Apache Kafka의 활용 2

## Orders Microservice와 Catalogs Microservice에 Kafka Topic의 적용
### 데이터 동기화 1 Orders -> Catalogs
- Orders Service에 요청 된 주문의 수량 정보를 Catalogs Service에 반영
- Orders Service에서 Kafka Topic으로 메시지 전송 -> Producer
- Catalogs Service에서 Kafka에 전송된 메시지 취득 -> Consumer

### Catalogs Microservice 수정

### Orders Microservice 수정

### Kafka를 활용한 데이터 동기화 테스트 1

###  