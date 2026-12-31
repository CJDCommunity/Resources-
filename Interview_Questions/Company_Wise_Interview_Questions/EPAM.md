
🚀 EPAM Interview Experience | Java Developer | 3–6 Years Experience  
  
Recently shared EPAM interview experience covering Core Java, Multithreading, Spring Boot, Databases, System Design, Distributed Systems, and DSA.  
  
Here are the questions discussed during the interview.  
  
1️⃣ Core Java & Multithreading  
  
1. How do method references work? Are they exclusive to the Stream API?  
2. What is volatile? When should we avoid using it?  
3. Difference between Thread.start() and  Thread.run
4. Can we directly invoke run()?  
5. Implement the Producer-Consumer problem using multithreading.  
  
2️⃣ Spring Boot & Testing  
  
6. Explain the Spring Bean Lifecycle.  
7. What happens when multiple beans have the same name?  
8. @Mock vs @InjectMocks.  
9. JPA vs Spring Data JPA.  
10. Explain propagation types and isolation levels in @Transactional.  
  
3️⃣ REST API & Caching  
  
11. Explain API versioning techniques. How would you implement API versioning in Spring Boot?  
12. Explain caching techniques and different levels of caching.  
13. Local caching vs Distributed caching.  
  
4️⃣ Database & SQL  
  
14. How do indexes affect read and write performance?  
15. Explain different types of database indexes.  
16. Database partitioning vs sharding.  
  
5️⃣ System Design & Distributed Systems  
  
17. Explain the CAP theorem with practical examples.  
18. How do you configure Kafka consumers to maintain message ordering?  
19. How do Kafka partitions and consumer groups affect message ordering?  
  
6️⃣ DSA – Without IDE  
  
Problem: Sum of Minimum and Maximum Elements of All Subarrays of Size K  
  
Given an integer array and K, consider every contiguous subarray of size K. Find its minimum and maximum, add them, and return the sum across all windows.  
  
Input:  
`arr = [4, 3, -1, 7, 0, 3, -3, 2]  `
  
K = 4  
  
Output: 22  
  
Expected Optimization: Sliding Window + Monotonic Deque.  
  
Time Complexity: O(N)  
Auxiliary Space: O(K)  
  
🎯 Preparation Tips  
  
* Core Java, Java 8 and Collections.  
* Multithreading and Concurrency.  
* Spring Boot Internals and Transactions.  
* JPA, Hibernate and SQL Optimization.  
* System Design and Distributed Systems.  
* Kafka Architecture and Message Ordering.  
* DSA: Sliding Window, Stack, Queue and Deque.  
  
Key Takeaway: This interview tested much more than Java fundamentals. Be prepared to explain implementation details, architectural decisions, scalability, concurrency, and real-world trade-offs.


----

🚀 EPAM Interview Experience | Java Developer  
  
Recently, a candidate shared their technical interview experience with EPAM Systems for a Java Developer role. The interview covered coding, Core Java, Java 8 Streams, OOP concepts, and Spring Boot.  
  
Sharing the questions to help fellow Java developers prepare for similar opportunities.  
  
👨‍💻 1. Coding Questions  
  
1. Given an integer array and a number K, calculate the sum of the current element and the previous K-1 elements.  
2. Given a list of products, filter out-of-stock products, sort by price, preserve the original order for equal prices, apply a limit, and return only product names using Java 8 Streams.  
  
☕ 2. Core Java & Java 8  
  
3. How does HashMap locate a non-null key during lookup?  
4. What does the equals() and hashCode() contract require?  
5. Which interface declaration qualifies as a Functional Interface?  
6. How can encapsulation prevent direct field modifications while allowing validated updates?  
  
🌱 3. Spring Boot  
  
7. What is the main purpose of Spring Boot auto-configuration?  
  
💡 Key Takeaways  
  
The interview focused on a combination of:  
  
* Java fundamentals and Collections  
* Java 8 Streams and Functional Interfaces  
* HashMap internals  
* OOP concepts and encapsulation  
* Spring Boot auto-configuration  
* Practical coding and problem-solving  
  
Preparation Tip: Don’t focus only on memorizing definitions. Understand how Java concepts work internally, practice coding problems, and be comfortable explaining your approach with real-world examples.  
  
📢 Have you recently appeared for an EPAM interview?



----

🚀 EPAM Java Backend Developer Interview Experience | 5+ Years of Experience  
  
Preparing for a Senior Java Backend Developer interview? Here are some important topics and coding problems to include in your preparation! 📌  
  
Recently, an interview for a Senior Java Backend Developer role at EPAM Systems covered several key areas of backend engineering, from Core Java and Spring Boot to microservices, SQL, and system design.  
  
☕ 1. Core Java & Collections  
  
🔹 Explain HashMap internals and the Collections Framework.  
🔹 What are the important features of Java 8?  
🔹 Explain Stream API and functional interfaces.  
🔹 How does multithreading and concurrency work in Java?  
🔹 StringBuilder vs StringBuffer.  
  
🌱 2. Spring Boot & Hibernate  
  
🔹 Explain the Spring Bean lifecycle and auto-configuration.  
🔹 How does `@Transactional` work internally?  
🔹 Explain transaction propagation types.  
🔹 What is the N+1 query problem, and how can you solve it?  
🔹 Explain JPA relationships, REST API design, and exception handling.  
  
🔄 3. Microservices & Kafka  
  
🔹 Explain the Circuit Breaker and Retry patterns.  
🔹 How do you handle duplicate requests using idempotency?  
🔹 Explain Kafka messaging and Dead Letter Queues (DLQs).  
🔹 How do you manage distributed transactions using the Saga pattern?  
🔹 How do you build resilient microservices?  
  
💻 4. Coding & Problem Solving  
🔹 Find the longest substring without repeating characters.  
🔹 Group anagrams from a list of strings.  
🔹 Find the first non-repeating character in a string.  
🔹 Solve coding problems using Java 8 Streams.  
  
🗄️ 5. SQL & System Design  
  
🔹 How do you optimize SQL queries using indexes?  
🔹 Explain different types of joins.  
🔹 Write a query to find the second-highest salary.  
🔹 How would you design scalable and fault-tolerant backend services?  
  
💡 Key Takeaway: For senior-level interviews, knowing definitions is not enough. Be prepared to explain implementation details, trade-offs, production challenges, and the reasoning behind your technical decisions.


---

🚀 EPAM Java Developer Interview Experience | 💻  
Sharing questions from a recent EPAM Java interview, covering DSA, Java Internals, Spring Boot, Multithreading, Security & Microservices.  
🔥 Questions Asked  
💻 Coding & Java Streams  
DSA: Arrange elements around a given threshold — smaller elements first, larger elements after.  
Java Streams: Convert "I love Java" → "[hashtag#ILoveJava](https://www.linkedin.com/search/results/all/?keywords=%23ilovejava&origin=HASH_TAG_FROM_FEED)"  
Streams: Find anagrams using Java Streams.  
☕ Core Java  
HashMap & HashSet internals  
Treeification  
wait() vs sleep() vs yield()  
Thread vs Runnable  
Thread & Multithreading  
ReentrantLock vs synchronized  
Java Memory Model (JMM)  
Garbage Collection basics  
Design a Thread Pool  
🌱 Spring Boot & Security  
@Configuration, @Service, @SpringBootApplication — output-based questions  
How do Spring Boot annotations work internally?  
Global Exception Handling  
Spring Security  
Authentication vs Authorization  
🏗️ Microservices  
Microservices Design  
Designing scalable and reliable services  
🎯 Key Areas  
DSA | Java Internals | Streams | Concurrency | Spring Boot | Security | Microservices



---

🚀 EPAM L1 Coding Round – Java Questions You Should Practice  
  
Here are two practical Java coding questions that test problem-solving fundamentals and your understanding of Java Streams.  
  
1️⃣ Reverse an Array In-Place  
  
Input:  
  
["h", "e", "l", "l", "o"]  
  
Expected Output:  
  
["o", "l", "l", "e", "h"]  
  
Requirements:  
  
* No Java Streams  
* No additional array or collection  
* Reverse the array in-place  
  
Solution — Two-Pointer Approach:  
  
public static void reverse(String[] arr) {  
int left = 0;  
int right = arr.length - 1;  
while (left < right) {  
String temp = arr[left];  
arr[left] = arr[right];  
arr[right] = temp;  
left++;  
right--;  
}  
}  
  
Complexity:  
  
* ⏱️ Time: O(n)  
* 💾 Auxiliary Space: O(1)  
  
⸻  
  
2️⃣ Java Streams — Find Distinct Skills of Certified Trainers  
  
Given a list of trainers, each containing:  
  
* Skill  
* Certification status  
  
Sample Data:  
  
Skill Certified  
Java true  
Spring Boot true  
Java true  
Kafka false  
Kafka true  
  
Expected Output:  
  
Java, Spring Boot, Kafka  
  
Solution:  
  
String result = [trainers.stream](http://trainers.stream/)()  
.filter(Trainer::isCertified)  
.map(Trainer::getSkill)  
.distinct()  
.collect(Collectors.joining(", "));  
  
How the Stream pipeline works:  
  
* filter() → Keeps only certified trainers.  
* map() → Extracts each trainer’s skill.  
* distinct() → Removes duplicate skills.  
* joining() → Combines the skills into a comma-separated string.  
  
⸻  
  
💡 Interview Tip  
  
Don’t just write the code. Be prepared to explain your approach:  
  
👉 Why did you choose this solution?  
👉 What are the time and space complexities?  
👉 Can you solve the problem without using extra space?  
👉 Why is distinct() required?  
👉 How would you handle duplicate or null values?  
  
Strong fundamentals and clear communication matter just as much as writing working code.




---


EPAM Systems | Java Backend Developer Interview Experience  
  
Recently, Jagdish Khetre shared his Java Backend Developer interview experience at EPAM Systems.  
  
The interview covered a wide range of topics — from Core Java and Spring Boot to Microservices, Distributed Systems, Kubernetes, AI and System Design.  
  
☕ Java & Concurrency  
  
🔹 Stream vs Collection  
🔹 Java Streams — filtering, sorting & finding top elements  
🔹 How to make LinkedList synchronized  
🔹 synchronized vs Lock  
🔹 Optimistic vs Pessimistic Locking  
  
🌱 Spring Boot & JPA  
  
🔹 Purpose of Interceptors  
🔹 Commit & Rollback in Spring  
🔹 Identifying and solving the N+1 problem  
🔹 Skipping a field from JPA persistence  
  
🔗 Microservices & Distributed Systems  
  
🔹 Transactions in distributed systems  
🔹 Outbox Design Pattern  
🔹 Saga Design Pattern  
🔹 2-Phase Commit (2PC)  
🔹 Circuit Breaker Pattern  
🔹 Securing 100+ microservices  
🔹 API Gateway  
🔹 JWT authentication flow  
  
☸️ Kubernetes  
  
🔹 Liveness Probe  
🔹 Readiness Probe  
  
🤖 AI  
  
🔹 Basics of prompting  
🔹 Effective token usage in AI applications  
  
💼 Project Discussion  
  
🔹 Current project & architecture  
🔹 Roles and responsibilities  
🔹 Key technical challenges  
🔹 Real-world problem-solving  
  
📌 Key takeaway:  
For experienced Java developers, interview preparation is no longer just about memorizing definitions.  
  
You should be able to explain why you chose a particular approach, how you would troubleshoot production issues, and how you would design systems for reliability, scalability and security.  
  
If you’re preparing for a Java / Spring Boot / Microservices interview, save this list for your revision. 📚  
  
And if you’ve recently appeared for an interview, share your interview experience and questions — your experience might help another developer prepare better. 🤝






---

Had all, AI virtual(2coding) then 1 technical and 1 technomanager

- Coding had 1 DSA(threshold) 
where need to arrange elements in such order where less than threshold elements must be at start and more at the end
1 stream, “I love Java” is input and expected output is “#ILoveJava”

Technical
- Hashset internals
- Hashmap internals
- Treefication
- Wait sleep yield
- Authentication and authorization
- Spring security
- 2D array
- 1D array
- Output based questions(@Configuration, @Service, @SpringBotApp) 
- Thread
- Multithread
- Runnable
- Thread vs runnable
- Design thread pool

Technimanager
- Can we reused streams? Why? 
- Global exception handler? 
- How Spring boot annotation work? 
- JMM
- GC(basics) 
- Thread and multithread
- Stream qn was for annagrams 
- Dsa qn not sure, will share soon
- Reeentrant lock vs Synchronized
- Microservices design