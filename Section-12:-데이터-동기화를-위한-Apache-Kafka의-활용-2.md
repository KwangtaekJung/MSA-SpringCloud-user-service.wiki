## Kafka Source Connect 테스트
- Kafka Source Connect 추가 (MariaDB) 
  ```
  curl --location --request POST '127.0.0.1:8083/connectors'
  ```
  ```json
  {
    "name": "my-source-connect",
    "config": {
        "connector.class" : "io.confluent.connect.jdbc.JdbcSourceConnector",
        "connection.url": "jdbc:mysql://localhost:3306/mydb",
        "connection.user" : "root",
        "connection.password" : "jung050@14",
        "mode" : "incrementing",
        "table.whitelist" : "users",   ==> 변경을 체크할 테이블
        "topic.prefix" : "my_topic_",  ==> 변경 사항을 저장할 토픽의 prefix
        "tasks.max" : "1"
    }
  }
  ```
- Kafka Source Connect 테스트
  - Kafka Source Connector 등록 `==>Postmna을 이용하여 등록 가능함.`
  - mariaDB에서 users 테이블에 신규 컬럼 추가 
    - `insert into users(user_id, pwd, name) values('admin', 'admin1111', 'Administrator');`
  - Topic 확인
    ```
    PS C:\WorkSpace\tools\kafka_2.13-3.1.0> .\bin\windows\kafka-topics.bat --bootstrap-server localhost:9092 --list
    __consumer_offsets
    connect-configs
    connect-offsets
    connect-status
    my_topic_users  <==
    quickstart-events
    ```
  - Consumer에서 변경 사항 확인 가능
    ```
    PS C:\Workspace\tools\kafka_2.13-3.1.0> .\bin\windows\kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic my_topic_users --from- beginning
    {"schema":{"type":"struct","fields":[{"type":"int32","optional":false,"field":"id"},{"type":"string","optional":true,"field":"user_id"},    {"type":"string","optional":true,"field":"pwd"},{"type":"string","optional":true,"field":"name"},{"type":"int64","optional":true,"name":"org.apache.kafka.connect.data.Timestamp","version":1,"field":"created_at"}],"optional":false,"name":"users"},"payload":{"id":1,"user_id":"user1","pwd":"1111","name":"User name","created_at":1649192430000}}
{"schema":{"type":"struct","fields":[{"type":"int32","optional":false,"field":"id"},{"type":"string","optional":true,"field":"user_id"},{"type":"string","optional":true,"field":"pwd"},{"type":"string","optional":true,"field":"name"},{"type":"int64","optional":true,"name":"org.apache.kafka.connect.data.Timestamp","version":1,"field":"created_at"}],"optional":false,"name":"users"},"payload":{"id":2,"user_id":"admin","pwd":"admin1111","name":"Administrator","created_at":1649192644000}}
    ```

## Kafka Sink Connect 테스트
- Kafka Sink Connect 추가 (MariaDB)
  - sink connect와 연결된 table이 생성된 것을 mariaDB에서 확인 가능
  ```
  MariaDB [mydb]> show tables;
  +----------------+
  | Tables_in_mydb |
  +----------------+
  | my_topic_users |  <== 토픽과 동일한 이름의 table이 생성된다.
  | users          |
  +----------------+
  2 rows in set (0.001 sec)
  ```
### users 테이블에 insert -> source connect에 의해 topic에  등록됨. -> sink connect에 의해 my_topic_users 테이블에 자동으로 insert됨.
### kafka producer를 이용해 포멧을 맞춰 my_topic_users 토픽에 등록하면 sink connect에 의해 my_topic_users 테이블에 자동으로 insert됨.