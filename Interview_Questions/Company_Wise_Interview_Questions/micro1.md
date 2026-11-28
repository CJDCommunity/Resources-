🚀 micro1 Java Backend Engineer Interview Experience | AI-Led Technical Assessment  
  
A developer recently shared their experience going through multiple AI-led technical interview assessments at micro1, with Zara as the AI interviewer.  
  
The interviews focused on Core Java, Multithreading, Kafka, Distributed Systems, System Design, and real-world production scenarios.  
  
Here are 25 questions discussed during the assessments:  
  
🔹 Core Java & Collections  
  
1. Explain the equals() and hashCode() contract.  
2. Can modifying a mutable object used as a HashMap key cause problems?  
3. How does HashMap handle collisions?  
4. What is treeification in HashMap?  
5. HashMap vs ConcurrentHashMap vs synchronizedMap.  
6. Explain volatile vs synchronized vs AtomicInteger.  
7. ArrayList vs LinkedList.  
8. How does PriorityQueue work internally?  
9. Explain ArrayDeque and its internal implementation.  
10. Difference between thenApply(), thenCompose(), and thenApplyAsync().  
  
🔹 Multithreading & Concurrency  
  
11. Explain wait(), notify(), and notifyAll().  
12. What happens when a thread calls wait()?  
13. How do you handle thread safety in concurrent applications?  
  
🔹 Kafka & Distributed Systems  
  
14. How do you maintain message ordering in Kafka?  
15. How would you design an idempotent order-processing system?  
16. What happens during consumer rebalancing?  
17. How do you handle in-flight messages during a rebalance?  
18. Manual offset commits vs automatic commits.  
19. How do you handle duplicate events and message replay?  
20. How would you implement retry mechanisms and Dead Letter Queues?  
  
🔹 System Design & Production Engineering  
  
21. How would you design an Order Management System using Kafka?  
22. How would you manage order states and valid state transitions?  
23. How would you ensure consistency between Redis and persistent storage?  
24. How would you approach crash recovery and event replay?  
25. What information should be included in a production incident report?  
  
💡 Key takeaway: The assessment emphasized correctness over simply making an implementation work. Handling duplicate messages, consumer failures, state transitions, and concurrency requires deeper engineering reasoning.