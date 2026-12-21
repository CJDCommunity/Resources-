🚀 KuKu FM Interview Experience | Backend Developer – Round 1  
  
Recently, a candidate shared their first technical interview experience at KuKu FM for a Backend Developer role.  
  
The interview covered backend fundamentals, distributed systems, Apache Kafka, RabbitMQ, microservices communication, project discussions, and problem-solving.  
  
Sharing the topics and questions to help fellow backend developers prepare for similar opportunities.  
  
1️⃣ Introduction & Project Discussion  
  
* Tell me about yourself.  
* Explain your projects and experience in the Trading Domain.  
* Explain the stock trading lifecycle involving NSE/BSE, OMS, and Broker API integrations.  
  
2️⃣ Backend Communication  
  
Frontend ↔ Backend  
  
* REST APIs vs WebSockets.  
  
Microservices Communication  
  
* Kafka, RabbitMQ, REST APIs, and gRPC.  
* Authentication vs Authorization.  
* How do you implement security in microservices?  
  
3️⃣ Apache Kafka – Deep Dive  
  
The discussion covered Kafka architecture and internals:  
  
1. Brokers, Topics, and Partitions.  
2. Message ordering and Consumer Groups.  
3. Max Poll Records.  
4. Backpressure handling.  
5. Producer and Consumer configurations.  
6. Multiple broker setup and avoiding Single Points of Failure.  
7. High availability and fault tolerance.  
8. Log segments, retention policies, and storage management.  
9. Consumer offsets and message consumption.  
  
4️⃣ Kafka vs RabbitMQ  
  
Apache Kafka  
  
* Distributed event streaming and partitioned log architecture.  
* Message persistence, replay, and retention.  
* Replication and fault tolerance.  
  
RabbitMQ  
  
* Exchanges, Queues, and message routing.  
* Message acknowledgements (ACK).  
* Consumer behaviour, unacknowledged messages, and redelivery.  
* What happens internally during message consumption?  
  
The discussion also covered how both technologies handle message storage and reliability.  
  
5️⃣ Coding Round – DFS/BFS  
  
Problem: 2D Matrix Traversal  
  
A 2D matrix traversal problem involving searching for an element, with traversal potentially starting from any of the four corners.  
  
The problem involved four-directional movement using direction arrays:  
  
```
int[] dx = {-1, 1, 0, 0};  
int[] dy = {0, 0, -1, 1};  
```
  
The candidate approached the problem using recursive DFS, exploring neighbouring cells while handling boundary conditions and visited positions.