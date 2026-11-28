🚀 Java Backend Interview Experience: Two Technical Rounds, One Big Lesson!  
  
Recently, I came across a Java Backend interview experience shared by a developer who went through two technical rounds.  
  
The interview covered Core Java, concurrency, microservices, Kafka, Kubernetes, and real-world production scenarios.  
  
Here are the questions discussed, which can help fellow Java developers prepare for similar opportunities.  
  
🔹 Round 1 – Coding, Concurrency, Microservices & Kubernetes  
  
1. Merge Intervals: Given `[[1,3],[5,8]]` and a new interval` [2,6],` insert it and merge overlapping intervals.  
2. Explain Java memory management: Weak, Soft, and Strong References.  
3. What is the difference between CompletableFuture.runAsync() and supplyAsync()?  
4. Explain Kubernetes liveness vs readiness probes. How do they work with multiple replicas, and how would you configure them?  
5. How does Google Cloud IAM differ from Azure Active Directory?  
6. How do you implement idempotency in event-driven microservices consuming Kafka events?  
7. What is Kafka backpressure, and how do you handle situations where producers outpace consumers?  
8. How do you handle failures and retries in REST calls between microservices?  
9. How would you upgrade a microservice with zero downtime and no impact on consumers?  
10. What are Spring Profiles, and how do they help in microservice setups?  
11. What happens internally when a thread enters and exits a synchronized block?  
12. Live Coding: Write the business logic for a given controller.  
  
🔹 Round 2 – Project Deep Dive & Core Java  
  
1. Walk me through your current project.  
2. What is a connection pool, and why does it matter?  
3. What are the key features introduced in Java 11 and Java 17, particularly Records and Sealed Classes?  
4. The database works in the development environment but crashes in QA. How would you debug and fix it?  
5. How does @Transactional work internally?  
6. Code Review: A batch migration service uses a cached map, a thread pool, and Kafka. What potential issues would you identify?  
7. Which AI tools have you used?  
  
💡 Key Takeaways  
  
The interview highlights some important preparation areas:  
  
* Know your projects end to end. Interviewers can dig into every line of your resume.  
* Understand trade-offs instead of just memorizing definitions.  
* Be comfortable with concurrency, shared mutable state, and thread-pool management.  
* Understand Kafka delivery guarantees, retries, and failure handling.  
* Practice reviewing code and identifying production-level issues.  
* Prepare to explain how things work internally, especially Spring transactions and Java concurrency.





---

🚀 Java Full Stack Developer Interview Experience | 3 Rounds | Java | Spring Boot | Microservices | React.js | AWS  
  
The process consisted of 3 rounds, testing technical fundamentals, hands-on coding, project architecture, and techno-managerial skills.  
  
🔹 Round 1: Online Screening (HackerRank)  
  
⏱️ Duration: 90 Minutes  
📌 Total Sections: 5  
  
The assessment was divided into:  
  
1. Core Java – Java fundamentals and programming concepts.  
2. Spring Boot – Spring Boot concepts and related questions.  
3. JavaScript & React.js – JavaScript fundamentals and React.js concepts.  
4. Microservices – Microservices architecture and related concepts.  
5. Coding – Programming and problem-solving questions.  
  
🔹 Round 2: Technical Interview  
  
1️⃣ Java & Collections Framework  
  
* Questions on the Java Collection Framework.  
* Implement a customized HashMap from scratch.  
* Implement a Deque data structure.  
* Explain different types of Functional Interfaces with syntax.  
* Explain four major design patterns: Singleton, Factory, Builder, and Prototype.  
  
2️⃣ SQL & Database  
  
* Write SQL queries using multiple tables.  
* Nested queries and subqueries.  
* Find the 4th highest salary from an employee table.  
* Difference between GROUP BY and HAVING.  
* Practical SQL query-writing scenarios.  
  
3️⃣ Spring Boot & Spring Batch  
  
* Spring Batch processing concepts.  
* Implementing schedulers in Spring Boot.  
* How to handle multiple instances of a scheduler?  
* How to prevent duplicate execution when multiple application instances are running?  
* Handling defective or invalid records during batch processing.  
  
4️⃣ Agentic AI  
  
* Basic concepts of Agentic AI.  
* How would you develop an AI agent to review source code?  
* Understanding AI agent workflows and automation possibilities.  
  
5️⃣ React.js  
  
* Theory-based questions on React.js and its core concepts.  
  
🔹 Round 3: Techno-Managerial Interview  
  
This round focused on technical decision-making, development practices, cloud knowledge, and automation.  
  
1️⃣ Agile Methodology  
  
* Agile ways of working.  
* Sprint planning and daily stand-ups.  
* Team collaboration and handling sprint deliverables.  
  
2️⃣ Agentic AI & Automation  
  
* How to create an agent for automating SAST-related fixes.  
* Defining rules and guidelines for identifying and fixing security vulnerabilities.  
* Designing an agent to automate code vulnerability fixes.  
* Workflow for reviewing, fixing, and validating code changes.  
  
3️⃣ AWS Lambda  
  
* Explain the complete flow of executing code using AWS Lambda.  
* How to deploy and trigger a Lambda function.  
* Execution flow and integration with other AWS services.  
  
4️⃣ React.js  
  
* Difference between functional and class components.  
* Their lifecycle and working.  
* CORS-related errors, their causes, troubleshooting, and possible solutions.






---

🚀 Latest Java Backend Interview Experiences | 3–6 YOE  
  
Preparing for Java Backend interviews? Don’t focus only on definitions and basic coding questions!  
  
Here are some important questions to prepare for. 👇  
  
☕ 1. Core Java & Collections  
🔹 How does HashMap work internally?  
🔹 HashMap vs ConcurrentHashMap — when would you use each?  
🔹 Fail-Fast vs Fail-Safe iterators  
🔹 ClassLoader vs Class.forName()  
🌱 2. Spring Boot & Spring Framework  
🔹 Explain the Spring Bean lifecycle and scopes.  
🔹 What happens when two beans implement the same interface?  
🔹 How would you resolve circular dependencies?  
🔹 Filter vs Interceptor — what’s the difference?  
🔹 How do Spring application events work?  
🔹 How would you implement request correlation IDs across microservices?  
🔹 Explain Spring transaction propagation.  
  
🗄️ 3. JPA, Hibernate & SQL  
🔹 What is the N+1 query problem, and how do you solve it?  
🔹 Explain LazyInitializationException.  
🔹 Optimistic locking vs pessimistic locking.  
🔹 Hibernate vs JPA.  
🔹 What is a covering index?  
🔹 How would you archive millions of records without disrupting production?  
  
⚡ 4. Kafka & Microservices  
🔹 What happens when a Kafka topic’s partition count increases?  
🔹 How would you coordinate a workflow across three independent microservices?  
🔹 Retry vs Circuit Breaker — when should you use each?  
🔹 How do you troubleshoot a circuit breaker that frequently enters the OPEN state?  
  
💻 5. Coding & Problem-Solving  
🔹 Two Sum  
🔹 Find the second-largest distinct integer.  
🔹 Use Java Streams to calculate total transaction amounts per customer.  
🔹 Design a rate limiter allowing 100 requests per user per minute.  
🔹 Make the rate limiter thread-safe and distribute it across multiple application instances.  
  
🏗️ 6. System Design  
🔹 Design a video-streaming platform similar to Crunchyroll.  
🔹 Design an idempotent payment API to prevent duplicate payments.  
🔹 How would you handle millions of users efficiently?  
🔹 Discuss video storage, transcoding, CDN, caching, and database design.  
🔹 How would you investigate an API that suddenly becomes slow?  
  
🚨 7. Real-World Production Scenarios  
Imagine your payment service processes the same transaction twice, even though the client sends only one request.  
  
This content was created by [Shiva Chourasiya](https://www.linkedin.com/in/shiva-chourasiya/) and is shared here purely to help fellow Java developers prepare. All credit belongs to the original author: we claim no ownership. If anything here is yours and you'd like it edited or removed, reach out anytime and we'll sort it out immediately.  
  
How would you investigate and prevent it?  
  
Consider:  
✅ Application logs and correlation IDs  
✅ Database transactions and concurrent requests  
✅ Kafka retries and duplicate event delivery  
✅ Idempotency keys and unique constraints  
✅ Monitoring, tracing, and failure recovery