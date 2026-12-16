# Lesson 1: Answer sheet

## Part A. Concepts and basic behavior

### 1. Division by zero

Both statements throw ArithmeticException because division by zero is not allowed in mathematics. I think the type of number does not change this.

### 2. Integer overflow

The value becomes -9223372036854775808. No exception occurs. I am not sure why the value becomes negative.

### 3. Exception handling in the JVM

The JVM creates an exception object and looks for a catch block that matches its type. If the current method cannot handle it, the JVM looks in the calling method. If nobody catches it, the entire application always terminates. We can catch an exception with try and catch.

### 4. Control flow with try and catch

For value = 30:

```text
value is too small
Continue after the catch block
```

For value = 50:

```text
Continue after the catch block
```

When the value is 30, the exception is thrown and the catch block prints the message. When it is 50, the condition is false and the catch block is skipped. In both cases execution continues after the catch block.

## Part B. Declaring, throwing and catching

### 5. Declaring exceptions

We use throws in the method header to tell the caller what exceptions the method might produce. Multiple exceptions can be separated by commas. I think all exceptions must be declared if they are not caught inside the method.

```java
void load() throws IOException, NumberFormatException {
    // implementation
}
```

### 6. Throwing exceptions

The throw keyword throws an exception object. Only one object can be thrown by a single throw statement.

```java
throw new IllegalArgumentException("Invalid value");
```

### 7. throw versus throws

throw is used inside a method to actually throw an exception. throws is used in the method header to tell the caller about possible exceptions. I think throws also handles the exception automatically if the caller does not catch it.

### 8. Selecting an exception handler

```text
Exception
```

The array has ten elements, so index 10 is outside the array. This produces an ArrayIndexOutOfBoundsException. I think the last catch block is selected because there is no catch block specifically for ArrayIndexOutOfBoundsException.

## Part C. Propagation and execution tracing

### 9. Propagation across method calls

```text
ArithmeticException
```

The division by zero in method() causes an ArithmeticException. The exception is passed back to main and the first catch block handles it. The statement after the method call is skipped because the method did not finish normally.

### 10. Execution flow with finally

a. 1, 2, 3, 5, 6, 7. There is no exception, so the catch block is skipped and finally runs.

b. 1, 2, 4, 5, 6, 7. The exception is caught, so execution continues after finally.

c. 1, 2, 5, 7. The exception is not caught in m(), but finally still runs. Since main declares Exception2, I think it can continue with statement7.

d. Not sure. I think statement5 might be skipped if the exception is not caught.
