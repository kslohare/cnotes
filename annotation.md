# How Java Annotations Work Internally

## 1. What is an annotation?

An annotation is **metadata attached to Java code** such as a class, method, field, parameter, or constructor.

An annotation does not normally execute business logic by itself. A compiler, runtime library, or framework reads the metadata and decides what action to take.

```java
@Override
public String toString() {
    return "Example";
}
```

Here, `@Override` tells the Java compiler that this method is intended to override a method from a superclass or interface. The compiler checks that intention.

## 2. How do you define an annotation?

Use `@interface` to declare a custom annotation.

```java
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface MyLogger {
    String value() default "INFO";
}
```

Important parts:

| Element | Purpose |
|---|---|
| `@interface` | Declares a new annotation type |
| `@Retention` | Specifies how long the annotation is retained |
| `@Target` | Specifies where the annotation can be applied |
| `value()` | Declares an annotation element (similar to an attribute) |
| `default` | Supplies a default value for an element |

Usage:

```java
public class PaymentService {

    @MyLogger("DEBUG")
    public void processPayment() {
        System.out.println("Processing payment");
    }
}
```

## 3. Retention policies

The `@Retention` meta-annotation controls whether annotation metadata is retained in the compiled class and available at runtime.

| Policy | Meaning | Typical use |
|---|---|---|
| `SOURCE` | Available only in source code; discarded by the compiler | `@Override`, `@SuppressWarnings` |
| `CLASS` | Stored in the `.class` file, but not required to be available through runtime reflection | Bytecode tools and some build-time tools |
| `RUNTIME` | Stored in the `.class` file and available through reflection | Frameworks such as Spring |

Example:

```java
@Retention(RetentionPolicy.RUNTIME)
public @interface MyAnnotation {
}
```

If you want to inspect an annotation using Java reflection at runtime, it generally needs `RUNTIME` retention.

## 4. Target types

`@Target` controls which Java program elements can use an annotation.

| Target | Where it can be applied |
|---|---|
| `TYPE` | Class, interface, enum, or annotation declaration |
| `METHOD` | Method |
| `FIELD` | Field |
| `PARAMETER` | Method or constructor parameter |
| `CONSTRUCTOR` | Constructor |
| `LOCAL_VARIABLE` | Local variable |
| `ANNOTATION_TYPE` | Another annotation declaration |
| `PACKAGE` | Package declaration |
| `TYPE_PARAMETER` | Generic type parameter |
| `TYPE_USE` | Use of a type, such as a cast or generic type |

Example:

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Audited {
}
```

This annotation can be applied to methods, but not directly to classes or fields.

## 5. What happens internally?

A simplified lifecycle looks like this:

```text
Java source code
      |
      v
Java compiler (javac)
      |
      v
Compiled .class files
      |
      v
Class loading
      |
      v
Framework or application inspects annotation metadata
      |
      v
Framework performs configured action
```

For example, Spring may find `@Component` on a class and register an object definition in its application context. The annotation is metadata; Spring supplies the behavior.

**Important:** The JVM does not automatically know that `@Component`, `@Transactional`, or `@JmsListener` should trigger Spring behavior. Spring reads and interprets those annotations.

## 6. Read an annotation using reflection

Reflection lets a Java program inspect runtime metadata.

```java
import java.lang.reflect.Method;

public class AnnotationReader {

    public static void main(String[] args) throws Exception {
        Class<PaymentService> type = PaymentService.class;

        Method method = type.getMethod("processPayment");

        MyLogger logger = method.getAnnotation(MyLogger.class);

        if (logger != null) {
            System.out.println("Log level: " + logger.value());
        }
    }
}
```

Output:

```text
Log level: DEBUG
```

What happened?

1. Java obtained the `PaymentService` class metadata.
2. It looked up the `processPayment()` method.
3. It checked whether that method has `@MyLogger`.
4. It read the annotation's `value`.
5. The application used that value.

The annotation did not print anything. The reflection code read it and printed the value.

## 7. How Spring processes annotations

Spring uses several mechanisms to discover and process annotations. Depending on the feature, it may inspect class metadata without loading every class, use bean post-processors, create proxies, or register infrastructure objects.

A simplified component-scanning flow:

```text
@ComponentScan
      |
      v
Spring scans configured packages
      |
      v
Finds classes marked with @Component
(or supported stereotype annotations)
      |
      v
Registers bean definitions
      |
      v
Creates and configures bean instances
      |
      v
Beans become available in the Spring container
```

Example:

```java
import org.springframework.stereotype.Component;

@Component
public class PaymentService {
    public void pay() {
        System.out.println("Payment completed");
    }
}
```

`@Component` marks the class as a candidate for Spring component scanning. Spring discovers it and registers it as a bean when component scanning is configured.

## 8. How `@Transactional` works

`@Transactional` is a good example of an annotation whose behavior is implemented by a framework.

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class PaymentService {

    @Transactional
    public void transferMoney() {
        // Debit one account
        // Credit another account
    }
}
```

Simplified flow:

```text
Caller
  |
  v
Spring proxy
  |
  v
Transaction interceptor
  |
  +--> Begin transaction
  |
  v
Call transferMoney()
  |
  +--> Success: commit
  |
  +--> Failure: rollback according to rollback rules
```

The proxy and transaction infrastructure perform the work; `@Transactional` supplies configuration metadata.

**Important limitation:** In Spring's usual proxy mode, a call from one method to another method on the same object (self-invocation) bypasses the proxy. Therefore, the inner method's `@Transactional` annotation may not be applied as expected. Other transaction-management modes can behave differently.

## 9. How `@JmsListener` works in Spring

`@JmsListener` is a Spring JMS annotation used to mark a method as a message listener.

```java
import org.springframework.jms.annotation.JmsListener;
import org.springframework.stereotype.Component;

@Component
public class OrderListener {

    @JmsListener(destination = "orders.queue")
    public void receiveOrder(String message) {
        System.out.println("Received: " + message);
    }
}
```

A simplified lifecycle:

```text
Spring application starts
        |
        v
Spring discovers the @JmsListener method
        |
        v
Spring registers a listener endpoint
        |
        v
A JMS listener container is configured
        |
        v
Container connects using a JMS ConnectionFactory
        |
        v
Container listens to orders.queue
        |
        v
A message arrives
        |
        v
Spring converts/adapts the message as needed
        |
        v
receiveOrder(message) is invoked
```

In Spring, `JmsListenerAnnotationBeanPostProcessor` is one of the key components involved in detecting `@JmsListener` methods and registering listener endpoints. The listener container handles receiving messages and invoking the configured listener.

## 10. Three common ways annotations are processed

| Processing approach | When it happens | Example |
|---|---|---|
| Compiler checks | During compilation | `@Override`, `@SuppressWarnings` |
| Annotation processing | During compilation, through annotation processors | Generated source code or metadata |
| Runtime/framework processing | When the application runs or starts | Spring `@Component`, `@JmsListener`, `@Transactional` |

Java annotation processors use the `javax.annotation.processing` API. This package remains under `javax` in modern Java; it is not part of the `jakarta.*` namespace.

Not every annotation is processed through reflection. Frameworks can also inspect class-file metadata using bytecode or metadata-reading tools.

## 11. Analogy: Annotation as a parcel label

Imagine sending a parcel with an **EXPRESS** label.

- The label describes how the parcel should be handled.
- The label does not transport the parcel.
- The courier company reads the label.
- The courier's delivery system takes the required action.

Annotations work similarly:

| Parcel delivery | Java |
|---|---|
| EXPRESS label | `@Transactional` or `@JmsListener` |
| Courier reads the label | Spring reads annotation metadata |
| Delivery system performs the work | Spring infrastructure performs the configured behavior |

The annotation provides instructions or metadata; the software component that processes it supplies the behavior.

## 12. Key points to remember

1. An annotation is metadata, not automatically executable business logic.
2. `@interface` is used to define a custom annotation.
3. `@Retention` controls how long annotation metadata is retained.
4. `@Target` controls where an annotation can be applied.
5. Runtime reflection can read annotations that have `RUNTIME` retention.
6. Frameworks such as Spring interpret annotations and connect them to framework behavior.
7. Some annotations are checked by the compiler; others are processed during compilation or at runtime.
8. `@Transactional` commonly works through Spring proxies and transaction interceptors.
9. `@JmsListener` is detected by Spring, which registers listener infrastructure to receive JMS messages.

**One-line summary:** An annotation supplies metadata; a compiler, annotation processor, or framework reads that metadata and decides what to do with it.
