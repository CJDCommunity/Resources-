🚀 Nagarro Interview Experience | Java Developer | 5–7 Years Experience  
Recently attended an interview at Nagarro for a Java Developer role. Sharing some of the questions and topics covered during the interview process. Hope this helps developers preparing for similar roles.  
📌 Round 1 – Online Assessment  
The first round was an MCQ-based assessment consisting of:  
✅ Aptitude Questions  
✅ Logical Reasoning  
✅ General Technical Questions  
✅ Core Java Fundamentals  
📌 Round 2 – Technical Coding Interview  
The technical round focused on live coding, problem-solving approach, Java 8 Stream API, and Core Java fundamentals.  
1. Given an array containing only 0s and 1s, move all 1s to the left and all 0s to the right.  
Input: [1,0,1,1,0,0,1,1,0]  
Output: [1,1,1,1,1,0,0,0,0]  
Solve the problem specifically using the Two Pointer approach.  
Explain the approach and logic used in the solution.  
2. What is the Time and Space Complexity of the solution?  
Given an integer, find the sum of all its digits using Java Stream API.  
Input: 54365463  
Output: 36  
3. Predict the output of a Java exception-handling code containing try, multiple catch blocks, and finally.  
public class ExceptionTest {  
  
  public static void main(String[] args) {  
  
    try {  
      int a = 10;  
      int b = 0;  
  
      int result = a / b;  
  
      System.out.println("Result: " + result);  
  
    } catch (NullPointerException e) {  
  
      System.out.println("NullPointerException caught");  
  
    } catch (Exception e) {  
  
      System.out.println("Exception caught");  
  
    } catch (ArithmeticException e) {  
  
      System.out.println("ArithmeticException caught");  
  
    } finally {  
  
      System.out.println("Finally block executed");  
    }  
  
    System.out.println("Program continues...");  
  }  
}  
What happens when the catch blocks are arranged in the following order?  
NullPointerException → Exception → ArithmeticException  
Will the program execute or result in a compilation error?  
What should be the correct ordering of catch blocks when dealing with parent and child exception classes?



----

Interview Nagaro 2026
- Basic core java 
- Spring boot
- Oops 
- Final finally finalize 
- Abstract vs interface 
- Exception handling 
- Null pointer exception, optional class 
- Validation in Java 
- Pros cons of AI coding 
- Spring cloud 
- Service repo controller  
- Http methods 
- Solid
- Lazy eager
- Mock vs mock bean  
- Jenkins
