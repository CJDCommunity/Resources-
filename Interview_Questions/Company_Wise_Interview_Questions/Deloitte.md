**My Deloitte interview experience (Sr. Software Engineer, Java Backend)** 💚  
A few people asked me how I cracked Deloitte USI, so here's every round, every topic, exactly as it happened. 👇  
**🔹 Round 1: Core Java + Coding (Technical)**  
✅ **HashMap internals:** hashing, buckets, collisions, treeification, resizing  
✅ **String manipulation** coding questions  
✅ **Coding:** find the non-repeating elements in an array and sort them **without using streams**  
✅ **Garbage collection:** types of GC (Serial, Parallel, G1, ZGC) and when to use which  
✅ **Deadlock:** how it happens and how to prevent it  
✅ **Future** in multithreading: how to get results from async tasks  
✅ **try-with-resources:** how it works and why it's better than finally  
✅ **SQL:** list employees who are from India and have the same age  
💡 Tip: They wanted the logic, not just the answer. Explain your approach before you code.  
**🔹 Round 2: Advanced Java + Spring (Technical)**  
✅ **SOLID principles** with real use cases from my project  
✅ **Output-based questions** on synchronization  
✅ **ExecutorService** and the methods used in asynchronous programming  
✅ **@Transactional** internal working (proxies, propagation, rollback)  
✅ **How to configure multiple databases** in Spring Boot  
💡 Tip: "Explain it with a project example" was asked for almost every answer. Prepare real stories.  
**🔹 Round 3: Techno-Managerial (System Design + Production)**  
✅ What happens if there's a **sudden spike in traffic** on an API?  
✅ How does a **load balancer** distribute traffic?  
✅ What is **TTL**?  
✅ How do you **apply caching**, and what do you need to take care of? (invalidation, stale data, eviction)  
✅ **Circuit breaker:** real use case  
✅ How do you **find memory usage in production** and fix it? (heap dumps, GC logs, profiling, leak analysis)  
💡 Tip: This round tests how you think in real production situations, not textbook definitions.  
**What I learned:**  
→ Core Java depth matters more than the number of frameworks you know  
→ Multithreading and Spring internals came up in every technical round  
→ Production experience (scaling, caching, memory issues) is what sets senior candidates apart


---

🎯 Deloitte SDE2 (Java) Interview Experience | Technical Rounds & Preparation Questions  
  
Preparing for an SDE2 Java Developer role at Deloitte? Here are some commonly discussed interview questions covering DSA, Core Java, Spring Boot, SQL, and system design.  
  
Round 1 – Online Assessment  
  
* Find the first non-repeating character in a string.  
* Detect a cycle in a linked list.  
* MCQs on OOP, exception handling, DBMS normalization, and aptitude.  
  
Round 2 – Core Java & DSA  
  
* Difference between == and equals().  
* Why should equals() and hashCode() be overridden together?  
* How does HashMap work internally? What’s new in Java 8?  
* HashMap vs LinkedHashMap vs TreeMap.  
* Explain the four pillars of OOP with real-world examples.  
* Interface vs Abstract Class.  
* Method Overloading vs Method Overriding.  
* Two Sum problem.  
* What is the Diamond Problem in Java?  
  
Round 3 – Spring Boot, SQL & Design  
  
* What is Dependency Injection? Why prefer constructor injection?  
* Default Spring Bean scopes.  
* @Component vs @Service vs @Repository vs @Controller.  
* What is the N+1 query problem in Hibernate?  
* @Transactional: REQUIRED vs REQUIRES_NEW.  
* What is idempotency in REST APIs?  
* Design a rate limiter for an API.  
* synchronized vs ReentrantLock.  
  
Round 4 – Managerial / HR  
  
* Walk me through a challenging bug you fixed.  
* Why Deloitte?  
* Tell me about a technical disagreement with a teammate.  
* What questions do you have for the interviewer?
---

🚀 Deloitte USI Java Full-Stack Interview Experience | Round 2 | 4+ YOE  
  
Think Java interviews are only about Core Java and Spring Boot? Think again! 👀  
  
This interview covered much more than theoretical concepts. The focus was on real-world engineering challenges, production debugging, system design, security, and performance optimization.  
  
Here are some of the key areas discussed:  
  
☕ Core Java & Concurrency  
  
* ConcurrentHashMap internals  
* JVM Garbage Collection pauses  
* Thread pool management and graceful shutdown  
* Spring Bean lifecycle and circular dependencies  
* Optimistic vs. pessimistic locking  
  
🌱 Spring Boot, Security & Hibernate  
  
* Debugging API latency  
* @ConfigurationProperties and profiles  
* N+1 problem and solutions  
* CSRF and OWASP risks  
* Filter vs. Interceptor  
* JWT authentication and token management  
* Authentication vs. authorization  
  
⚡ Microservices & System Design  
  
* Saga pattern: Order, Payment and Inventory  
* Circuit Breaker and Bulkhead patterns  
* Handling 10K RPS traffic with a 1K RPS downstream service  
* Kafka duplicates, idempotency and ordering  
* Exactly-once semantics  
* Safely updating millions of database records  
  
🔍 Production Debugging & Performance  
  
* Handling JVM GC pauses  
* Investigating HTTP 500 errors after deployment  
* Improving legacy Spring Boot applications  
* Code review and identifying performance bottlenecks  
* Optimizing slow database queries  
  
🗄️ SQL & Databases  
  
* Top 5 customers by revenue per region  
* Large-table query optimization  
* Updating millions of rows with minimal production impact  
  
⚛️ React & Frontend  
  
* React re-renders and performance optimization  
* Context API vs. Redux vs. TanStack Query  
* Memory leaks and race conditions  
* Debugging stale data and blank screens  
  
🤖 AI Tools & Developer Productivity  
  
* Using AI tools to explore large Spring Boot codebases  
* Finding APIs efficiently  
* Understanding codebase search using fewer tokens  
* grep and other code-search techniques  
  
💻 Coding  
  
* Maximum number of non-overlapping intervals  
  
🎯 My Key Takeaway  
  
For experienced developers, interviews are increasingly focused on how you approach real production problems.  
  
Knowing concepts is important, but understanding trade-offs, debugging issues, designing resilient systems, and explaining your technical decisions can make a real difference.  
  
📌 Save this post for your next Java interview preparation and share it with someone preparing for a switch.






---

🚀 Deloitte Interview Experience | Java Backend / Software Engineer | 4 Rounds  
  
Recently, I went through a four-round interview process at Deloitte for a Software Engineer role in AI & Engineering / Engineering Consulting.  
  
The process covered everything from Core Java and problem-solving to advanced backend concepts, system design, project discussions, and behavioral questions.  
  
Sharing the experience to help fellow Java developers prepare for similar opportunities. 👇  
  
💻 Round 1 – Core Java & Problem Solving  
  
The first round focused on fundamentals and coding skills.  
  
Topics discussed:  
  
* Core Java concepts and Java features  
* JVM architecture and internal working  
* Java memory management and Garbage Collection  
* OOP principles  
* Collections Framework and internal concepts  
* DSA and problem-solving  
* Coding approach, optimization, and code quality  
  
⚙️ Round 2 – Advanced Java, Scenarios & System Design  
  
This round focused on practical engineering knowledge and designing scalable applications.  
  
Advanced Java & Concurrency  
  
* Internal working of ConcurrentHashMap  
* Thread safety and concurrency  
* ExecutorService and thread pools  
* Task execution and management  
* Asynchronous programming using CompletableFuture  
* Handling multiple asynchronous operations and exceptions  
  
Design Patterns  
  
* Singleton  
* Factory  
* Builder  
* Saga  
  
System Design / HLD  
  
* Designing scalable applications  
* Service-level architecture and API design  
* Database considerations and caching  
* Handling high traffic and horizontal scaling  
* Asynchronous processing  
* Reliability and fault tolerance  
* Choosing appropriate components based on requirements  
  
🧩 Round 3 – Project, Managerial & Behavioral  
  
This round explored how I approach real-world engineering challenges and collaborate with teams.  
  
Project discussion:  
  
* Role, responsibilities, and project architecture  
* Features and modules personally implemented  
* Individual contribution to the team  
* Implementation challenges and production issues  
* Root-cause analysis and resolution  
* Coordination with developers, QA, and stakeholders  
  
Scenario-based questions:  
  
* Describe a challenging problem you faced.  
* How did you identify the root cause?  
* What alternatives did you consider?  
* How did your solution affect performance and scalability?  
* How would you redesign it if traffic increased significantly?  
  
Behavioral topics:  
  
* Handling pressure and deadlines  
* Taking ownership  
* Managing disagreements  
* Working with team members  
* Learning from mistakes  
  
🤝 Round 4 – HR & Compensation Discussion  
  
The final round focused on HR-related discussions and compensation negotiation.  
  
📌 Key Takeaways  
  
This interview was a reminder that strong fundamentals are only one part of backend engineering interviews.





---

🎯 Deloitte SDE-2 (Java) Interview Experience | Important Questions for 4+ YOE  
  
Preparing for a Java SDE-2 role at Deloitte? Here’s a structured list of interview questions compiled by Sarad Kumar Yadav based on patterns reported by candidates across interview-preparation communities.  
  
The focus goes beyond definitions — expect Core Java internals, coding, Spring Boot, SQL, API design, concurrency, and real-world problem-solving. 👇  
  
💻 Round 1 — Online Assessment  
  
🔹 Find the first non-repeating character in a string.  
🔹 Detect a cycle in a linked list.  
🔹 MCQs on OOP, exception handling, DBMS normalization, and aptitude.  
  
☕ Round 2 — Core Java & DSA  
  
1️⃣ == vs equals() — why does String behave differently?  
  
2️⃣ Why should equals() and hashCode() be overridden together?  
  
3️⃣ How does HashMap work internally? What changed in Java 8?  
  
4️⃣ HashMap vs LinkedHashMap vs TreeMap.  
  
5️⃣ Explain the four pillars of OOP with real project examples.  
  
6️⃣ Interface vs abstract class — when would you choose each?  
  
7️⃣ Method overloading vs overriding — compile-time vs runtime resolution.  
  
8️⃣ Solve the Two Sum problem.  
  
9️⃣ What is the diamond problem, and how does Java handle it?  
  
🌱 Round 3 — Spring Boot, SQL & Design  
  
🔹 What is Dependency Injection, and why prefer constructor injection over field injection?  
  
🔹 What are Spring’s default bean scopes? When would you use a scope other than Singleton?  
  
🔹 @Component vs @Service vs @Repository vs @Controller.  
  
🔹 What is the N+1 query problem in Hibernate/JPA, and how do you fix it?  
  
🔹 @Transactional — default propagation vs REQUIRES_NEW.  
  
🔹 What is API idempotency, and why is it important for REST APIs?  
  
🔹 Design a rate limiter for an API.  
  
🔹 synchronized vs ReentrantLock — when would you use an explicit lock?  
  
🤝 Round 4 — Managerial / HR  
  
🔹 Walk me through a challenging bug you fixed.  
  
🔹 Why Deloitte?  
  
🔹 Tell me about a time you disagreed with a teammate on a technical decision.  
  
🔹 What questions would you ask the interviewer?  
  
💡 My takeaway for Java developers  
  
Don’t just memorize definitions. Prepare to explain why a particular approach works, discuss trade-offs, and connect concepts to your real project experience.  
  
Prioritize:  
✅ Core Java and Collections internals  
✅ DSA and coding practice  
✅ Spring Boot, JPA/Hibernate, and transactions  
✅ API design and system design fundamentals  
✅ Real-world examples from your project






---


Deloitte round 2, 4yoe

ConcurrentHashMap internals in Java 8+
What AI coding tool are you using, and how would you use it to find all APIs in a Spring Boot project?
JVM GC pauses and production debugging
What does AI use to scan a large codebase without consuming too many tokens?
Thread pool 1000 tasks, 10 concurrent, retry + graceful shutdown
What is grep and how is it useful for codebase searching?
Spring Bean lifecycle + circular dependency
Spring Boot API latency issue debugging
What is OWASP and what are its common security risks?
Configuration management using @ConfigurationProperties + profiles
N+1 problem and ways to solve it
What is CSRF and how do you prevent it?
JPA optimistic vs pessimistic locking
Filter vs Interceptor in Spring Boot
Debugging slow JPA queries on large tables
Saga pattern for order-payment-inventory
Cascading failure + circuit breaker/bulkhead
Handling 10K RPS with a 1K RPS downstream
JWT authentication flow in Spring Security
Authentication vs authorization / IDOR issue
Your frontend screen is lagging, but the API response is fast with no errors, how would you debug it?
Access + refresh token architecture
Kafka duplicate event processing / idempotency
Kafka event ordering
Kafka exactly-once semantics
Handling 5% HTTP 500 after production release
Improving a legacy Spring Boot application
Code review: duplication, large methods, poor tests
Updating 10M rows safely in production
Top 5 customers by revenue per region
Debugging slow query after DB growth
React re-rendering and optimization
State management: Context vs Redux vs TanStack Query
React architecture for 100+ screens
React memory leak debugging
Search API race condition
Production-only stale data / blank screen issue







---

Deloitte Interview Experience – Java Developer

Round 1 – Technical Interview : -
# CoreJava & Java 8
1. What are the key features introduced in Java 8?
2. Difference between map() and flatMap().
3. What are intermediate and terminal operations in Stream API?
4. Functional interface vs marker interface.
5. Can we overload the main() method? Which one does JVM execute?
6. Difference between this and super keywords.
7. How do you create and handle custom exceptions? 

# Multithreading & Concurrency
1. Difference between Runnable and Callable.
2. Difference between start() and run(). 
3. Difference between wait() and sleep().
4. What is synchronization in Java?
5. Explain Java memory areas: Heap, Stack, Method Area, and Program Counter. 
6. What is garbage collection? What is the purpose of finalize()? 

# Coding & SQL
1. Find the minimum-length subarray whose sum equals a given target.
2. Write an SQL query to rank employees based on their experience.
3. Difference between RANK(), DENSE_RANK(), and ROW_NUMBER().
4. Explain the order of execution of SQL query clauses.

All the best!

---

Deloitte round 1 | 4 Yoe

- Abstract class vs interface after java 8
- Locking 
- Wait notify notify all
- ReentrantLock vs ReentrantReadWriteLock 
- Future vs CompletableFuture 
- Hashmap internal working
- Fail fast vs fail safe 
- ConcurrentModificationException 
- Optional
- Generices extend vs super 
- Rest Controller vs service vs repository vs component
- Component vs configuration & bean
- Global exception handler 
- Saga orchestration choreography 
- Resilience circuit breaker retry bulkhead jitters 
- Microservices communication sercurity
- Filter vs intercepter
- Hibernate 2 level caches 
- N+1 how to solve
- Kafka consumer group offset topic partitioning dlq acks replication 
- Sql indexing composite key procedures triggers  
- Sql code Find all employee salary more than manager 
- Stream code - list of integer give reverse order ed disctint odd first then even
- Coding que - correct brackets ([]){}, first explain. Then followup, how without using stackk

---

Deloitte L2 Questions– Java/Microservices

Experience level: 3 years

- Give brief details about your project and tech stacks on which you worked?
- Before moving code into the production environment, what checks, guidelines, environments, and coverage are there? 
- What tools are used for these production-readiness checks?
- Explain one critical challenge you faced and what strategies you built to resolved it?
- What are the different design patterns used in microservices? 
- How do you handle authentication and authorization in microservices? 
- Explain in detail how a token is generated, how it is validated, and what is the complete process involved. 
- How does one microservice connect with another microservice? How do microservices communicate with each other?
- If your application performance is slow, how would you optimize it and make sure that it works as expected in production? 
- How is authentication and authorization maintained in Spring Boot? 
- What are the different ways to create a thread in Java, and which approach is feasible/preferred? 
- How do threads work with conditions / thread condition handling? 
- What is a race condition? How can we avoid a race condition? 
- What is the difference between checked and unchecked exceptions? 
- What is the difference between String Buffer and StringBuilder? 
- What type of work have you done with MySQL? 
- Can you write the query to fetch average of all employee salary department wise? 
- Coding: Given a String [] where all strings have common starting characters, write a Java program to compare the strings and return the common characters. 
Example: 
["apple", "apply", "approach"]
Output: ap

---




Interview Deloite 2026

🚀 Deloitte Interview Experience | Java Backend Developer
Recently, I had the opportunity to interview with Deloitte for a Java Backend Developer role.

Here are some of the topics/questions discussed during the interview:
- Java & OOP Concepts
- Aggregation vs Composition 
- this vs super
- Why runtime polymorphism is used in method overriding 
- Fail-Fast vs Fail-Safe iterators
- Sleep vs Wait in multithreading
- Liskov Substitution Principle (SOLID principle)

- Java 8
- Map vs FlatMap

- Concurrency
- ExecutorService and its important methods

- Testing
- Which version for Junit used in your project. 

- Spring / Backend
- IoC Container (Inversion of Control)
- Spring Bean Lifecycle
- AOP and how it was implemented in my project 

- Database
- Normalization and its types
- Difference between View and Procedure 

- System Design / Architecture
- Design patterns used in projects
- Saga Design Pattern

- Cloud
- AWS related discussion

- Coding Question
- Convert Infix Expression to Postfix Expression

- Project Discussion
- Detailed questions about project architecture, implementation, and real-world scenarios
Overall, it was a very insightful interview focusing on practical understanding, real project experience, and core fundamentals.
Grateful for the opportunity and the learning from this experience. Looking forward to more such discussions!
