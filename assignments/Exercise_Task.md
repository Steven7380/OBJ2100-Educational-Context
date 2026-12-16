# Lesson 1: Exception Handling

OBJ2100 | Object-Oriented Programming 2

Post-lecture exercise | Experimental version 1.0

Complete the tasks independently before requesting AI-supported self-assessment. Record your answers in a separate answer sheet using the question numbers. Explain your reasoning, predict exact output where requested, and indicate any uncertainty. For code tracing, predict the result before running the code; record any later observations separately.

## Part A. Concepts and basic behavior

### 1. Division by zero

Consider each statement independently. Does it throw an exception? If so, identify its type; otherwise, state the output. Explain the difference.

```java
System.out.println(1 / 0);
System.out.println(1.0 / 0);
```

### 2. Integer overflow

Identify the problem in the following code. Predict the output and explain whether an exception occurs.

```java
long value = Long.MAX_VALUE + 1;
System.out.println(value);
```

### 3. Exception handling in the JVM

What happens when an exception occurs? Explain how the JVM searches for a handler, what happens if none is found, and how a programmer can catch an exception.

### 4. Control flow with try and catch

Predict the exact output for value = 30 and then for value = 50. Explain the execution path in each case.

```java
public class Test {
    public static void main(String[] args) {
        try {
            int value = 30;
            if (value < 40)
                throw new Exception("value is too small");
        } catch (Exception ex) {
            System.out.println(ex.getMessage());
        }
        System.out.println("Continue after the catch block");
    }
}
```

## Part B. Declaring, throwing and catching

### 5. Declaring exceptions

What is the purpose of declaring exceptions? Explain where and how exceptions are declared, whether multiple exceptions can be declared in one method header, and when a declaration is required. Give a short example.

### 6. Throwing exceptions

How do you throw an exception? Can one throw statement throw multiple exception objects at once? Explain and give a short example.

### 7. throw versus throws

Explain the difference between the keywords throw and throws, including their effect on execution and the method declaration.

### 8. Selecting an exception handler

Predict the exact output. Identify the exception type and explain why the selected catch block handles it.

```java
public class Test {
    public static void main(String[] args) {
        try {
            int[] list = new int[10];
            System.out.println("list[10] is " + list[10]);
        } catch (ArithmeticException ex) {
            System.out.println("ArithmeticException");
        } catch (RuntimeException ex) {
            System.out.println("RuntimeException");
        } catch (Exception ex) {
            System.out.println("Exception");
        }
    }
}
```

## Part C. Propagation and execution tracing

### 9. Propagation across method calls

Predict the exact output. Explain how the exception propagates, which handler is selected, and whether the statement after the method call executes.

```java
public class Test {
    public static void main(String[] args) {
        try {
            method();
            System.out.println("After the method call");
        } catch (ArithmeticException ex) {
            System.out.println("ArithmeticException");
        } catch (RuntimeException ex) {
            System.out.println("RuntimeException");
        } catch (Exception e) {
            System.out.println("Exception");
        }
    }

    static void method() throws Exception {
        System.out.println(1 / 0);
    }
}
```

### 10. Execution flow with finally

Treat the following as Java-like pseudocode. Exception1 and Exception2 are unrelated exception types. Assume the indicated exceptions can propagate legally, all other statements complete normally, and no external interruption occurs.

```java
public static void main(String[] args) throws Exception2 {
    m();
    statement7;
}

public static void m() {
    try {
        statement1;
        statement2;
        statement3;
    } catch (Exception1 ex1) {
        statement4;
    } finally {
        statement5;
    }
    statement6;
}
```

For each case, list the executed statement numbers in order and explain why.

a. No exception occurs.

b. statement2 throws Exception1.

c. statement2 throws Exception2.

d. statement2 throws an exception matching neither type.
