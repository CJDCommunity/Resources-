🚀 Hotfoot Interview Experience | Java Backend Developer | 5+ Years Experience  
Recently attended an interview at Hotfoot for a Java Backend Developer role. The interview was focused on real-world backend development, production troubleshooting, Core Java, multithreading, REST APIs, design patterns, Kafka, and distributed systems.  
Sharing the questions asked during the interview. Hope this helps developers preparing for similar Java Backend roles.  
  
📌 Technical Interview Questions  
1. How do you handle a production issue? Explain your complete approach step by step.  
2. How do you identify whether a production issue is coming from the application, database, Kafka, or a downstream service?  
3. After resolving a production issue, how do you perform Root Cause Analysis and prevent the same issue from happening again?  
4. How many types of Garbage Collectors are there in Java?  
5. Suppose you receive a requirement to create a new REST API endpoint. 6. 7. How would you proceed from requirement gathering to production deployment? Explain the complete process step by step.  
8.What functional and non-functional requirements would you clarify before developing a new REST API?  
6. Suppose there is an existing REST endpoint. Explain the complete request flow from the client to the database.  
7. Explain what happens internally when a request reaches a Spring Boot application and how it travels through Controller, Service, Repository, Hibernate, JDBC, and the database.  
8. How have you used multithreading in your project? Explain a real use case.  
9. Suppose a REST API receives a payload containing 100 records and your ThreadPoolExecutor has only 8 threads. How would you process all 100 records and ensure that the final response is returned only after all records are processed?  
10. What happens internally when 100 tasks are submitted to a ThreadPoolExecutor with only 8 worker threads?  
11. What is the difference between Future.get() and CompletableFuture?  
Is Future.get() synchronous or asynchronous?  
12. Why would you use a custom ExecutorService with CompletableFuture?  
13. What makes the FinTech domain technically different from other domains?  
14. How would you prevent duplicate financial transactions if the client times out but the server successfully completes the transaction and the client retries the same request?  
15. How do you maintain data consistency in your application?  
16. How do you maintain consistency within a single database transaction?  
17. How do you maintain data consistency across multiple microservices?  
18. How do you achieve exactly-once business processing when the messaging s  
19. Which Design Patterns have you used in your project? Explain with real project examples.  
20. Where have you used the Singleton Design Pattern in your project?  
21. Should a database Connection object be Singleton? Why or why not?