# Java 21 Features

> Java 21 is a Long-Term Support (LTS) release. This guide covers the major Java 21 JEPs, with a clear explanation and two examples for each.
>
> **Important:** Some Java 21 features were finalized, while others were preview or incubator features. Preview/incubator features are not recommended as production dependencies without checking the target JDK version and support status.

## 1. Virtual Threads (JEP 444) — Final

### What it is

Virtual threads are lightweight threads managed by the Java runtime. They make it easier to write highly concurrent applications, especially applications that spend time waiting for network, database, or file operations.

**Analogy:** Traditional platform threads are like assigning one large truck to every delivery. Virtual threads are like using many lightweight delivery slips while a smaller fleet of trucks does the actual work.

Virtual threads are useful for high-throughput, I/O-bound services. They do not make CPU-intensive work execute faster.

### Example 1: Start a virtual thread

```java
public class VirtualThreadExample1 {
    public static void main(String[] args) throws InterruptedException {
        Thread thread = Thread.startVirtualThread(() ->
            System.out.println("Running on: " + Thread.currentThread())
        );

        thread.join();
    }
}
```

### Example 2: Create many virtual threads

```java
import java.util.concurrent.Executors;

public class VirtualThreadExample2 {
    public static void main(String[] args) throws Exception {
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 1; i <= 5; i++) {
                int taskId = i;
                executor.submit(() -> {
                    System.out.println("Task " + taskId + " running");
                    Thread.sleep(500);
                    return taskId;
                });
            }
        }
    }
}
```

---

## 2. Sequenced Collections (JEP 431) — Final

### What it is

Java adds interfaces for collections that have a defined encounter order. You can consistently access the first and last elements and obtain a reversed view.

Main interfaces:
- `SequencedCollection`
- `SequencedSet`
- `SequencedMap`

### Example 1: First, last, and reversed elements

```java
import java.util.*;

public class SequencedExample1 {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(
            List.of("Amit", "Neha", "Raj")
        );

        System.out.println(names.getFirst()); // Amit
        System.out.println(names.getLast());  // Raj
        System.out.println(names.reversed()); // [Raj, Neha, Amit]
    }
}
```

### Example 2: Add at either end of a sequenced set

```java
import java.util.*;

public class SequencedExample2 {
    public static void main(String[] args) {
        SequencedSet<String> names = new LinkedHashSet<>();

        names.addFirst("Amit");
        names.addLast("Neha");
        names.addLast("Raj");

        System.out.println(names);             // [Amit, Neha, Raj]
        System.out.println(names.reversed());  // [Raj, Neha, Amit]
    }
}
```

---

## 3. Record Patterns (JEP 440) — Final

### What it is

Record patterns let you unpack a record directly in an `instanceof` check or a `switch` case. This avoids repeatedly calling accessor methods and makes nested data extraction clearer.

**Analogy:** Instead of opening a parcel and manually taking out each item, a record pattern describes the items you want to unpack.

### Example 1: Deconstruct a record with `instanceof`

```java
record Employee(String name, int age) {}

public class RecordPatternExample1 {
    public static void main(String[] args) {
        Object value = new Employee("Asha", 30);

        if (value instanceof Employee(String name, int age)) {
            System.out.println(name + " is " + age);
        }
    }
}
```

### Example 2: Nested record patterns

```java
record Address(String city, String country) {}
record Customer(String name, Address address) {}

public class RecordPatternExample2 {
    static void printCity(Object value) {
        if (value instanceof Customer(
                String name,
                Address(String city, String country))) {
            System.out.println(name + " lives in " + city + ", " + country);
        }
    }

    public static void main(String[] args) {
        printCity(new Customer("Ravi", new Address("Pune", "India")));
    }
}
```

---

## 4. Pattern Matching for `switch` (JEP 441) — Final

### What it is

A `switch` can select a branch based on an object's type and can bind a matching value to a variable. This reduces long `if-else` chains and makes type-based branching clearer.

### Example 1: Match different types

```java
public class SwitchPatternExample1 {
    static String describe(Object value) {
        return switch (value) {
            case Integer i -> "Integer: " + i;
            case String s  -> "String: " + s;
            case Double d  -> "Double: " + d;
            case null      -> "Value is null";
            default        -> "Unknown type";
        };
    }

    public static void main(String[] args) {
        System.out.println(describe(100));
        System.out.println(describe("Java"));
    }
}
```

### Example 2: Use a guarded pattern

```java
public class SwitchPatternExample2 {
    static String classify(Object value) {
        return switch (value) {
            case String s when s.length() > 10 -> "Long text";
            case String s                      -> "Short text";
            case Integer i when i > 0          -> "Positive number";
            case Integer i                     -> "Zero or negative";
            default                            -> "Other value";
        };
    }

    public static void main(String[] args) {
        System.out.println(classify("Hello Java 21"));
        System.out.println(classify(25));
    }
}
```

---

## 5. String Templates (JEP 430) — Preview in Java 21

### What it is

String templates combine literal text with embedded expressions through a template processor. Java 21 introduced this as a preview feature, not a permanent Java 21 language feature.

**Note:** The Java 21 preview syntax shown here requires preview to be enabled. String Templates were subsequently withdrawn; do not assume this syntax is available in later Java releases.

### Example 1: Interpolate values

```java
public class StringTemplateExample1 {
    public static void main(String[] args) {
        String name = "Amit";
        int age = 30;

        String message = STR."Name: \{name}, Age: \{age}";
        System.out.println(message);
    }
}
```

### Example 2: Calculate inside a template

```java
public class StringTemplateExample2 {
    public static void main(String[] args) {
        int quantity = 3;
        double price = 250.0;

        String bill = STR."Total amount: \{quantity * price}";
        System.out.println(bill);
    }
}
```

---

## 6. Unnamed Patterns and Variables (JEP 443) — Preview in Java 21

### What it is

The underscore (`_`) can represent a value that the code intentionally does not use. This makes code clearer when only some record components or exception details matter.

### Example 1: Ignore an unused record component

```java
record Employee(String name, int age) {}

public class UnnamedExample1 {
    static void printName(Object value) {
        if (value instanceof Employee(String name, _)) {
            System.out.println(name);
        }
    }

    public static void main(String[] args) {
        printName(new Employee("Neha", 28));
    }
}
```

### Example 2: Ignore an unused exception variable

```java
public class UnnamedExample2 {
    public static void main(String[] args) {
        try {
            Integer.parseInt("not-a-number");
        } catch (NumberFormatException _) {
            System.out.println("Invalid number supplied");
        }
    }
}
```

---

## 7. Unnamed Classes and Instance `main` Methods (JEP 445) — Preview in Java 21

### What it is

This preview feature reduces the ceremony required for small programs. A beginner can write an instance `main` method without declaring a class or a `public static void main` method.

### Example 1: Simple program

```java
void main() {
    System.out.println("Hello, Java 21!");
}
```

### Example 2: Program with an instance field and method

```java
String applicationName = "Payment Processor";

void main() {
    printApplicationName();
}

void printApplicationName() {
    System.out.println(applicationName);
}
```

---

## 8. Scoped Values (JEP 446) — Preview in Java 21

### What it is

Scoped values provide a controlled way to share immutable data with methods and child operations during a bounded execution scope. They can be an alternative to some uses of `ThreadLocal`, particularly with structured concurrency.

### Example 1: Bind and read a scoped value

```java
import java.lang.ScopedValue;

public class ScopedValueExample1 {
    private static final ScopedValue<String> USER =
        ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.where(USER, "Asha").run(() ->
            System.out.println("User: " + USER.get())
        );
    }
}
```

### Example 2: Read the same scoped value in a called method

```java
import java.lang.ScopedValue;

public class ScopedValueExample2 {
    private static final ScopedValue<String> REQUEST_ID =
        ScopedValue.newInstance();

    static void processRequest() {
        System.out.println("Processing request: " + REQUEST_ID.get());
    }

    public static void main(String[] args) {
        ScopedValue.where(REQUEST_ID, "REQ-101").run(() -> {
            processRequest();
        });
    }
}
```

---

## 9. Structured Concurrency (JEP 453) — Preview in Java 21

### What it is

Structured concurrency treats related concurrent tasks as one unit of work. It simplifies task lifetime management, cancellation, and error handling.

**Analogy:** A manager assigns several tasks to a team and waits for the team to finish before closing the project, rather than leaving independent workers running without supervision.

### Example 1: Run two tasks together

```java
import java.util.concurrent.StructuredTaskScope;

public class StructuredConcurrencyExample1 {
    public static void main(String[] args) throws Exception {
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            var user = scope.fork(() -> "Asha");
            var order = scope.fork(() -> "Order-101");

            scope.join();
            scope.throwIfFailed();

            System.out.println(user.get());
            System.out.println(order.get());
        }
    }
}
```

### Example 2: Return the first successful result

```java
import java.util.concurrent.StructuredTaskScope;

public class StructuredConcurrencyExample2 {
    public static void main(String[] args) throws Exception {
        try (var scope = new StructuredTaskScope.ShutdownOnSuccess<String>()) {
            scope.fork(() -> {
                Thread.sleep(300);
                return "Response from service A";
            });

            scope.fork(() -> {
                Thread.sleep(100);
                return "Response from service B";
            });

            scope.join();
            System.out.println(scope.result());
        }
    }
}
```

---

## 10. Foreign Function & Memory API (JEP 442) — Third Preview in Java 21

### What it is

The Foreign Function & Memory (FFM) API allows Java code to call native functions and access memory outside the Java heap without relying on JNI boilerplate. Java 21 contains its third preview; the API was not yet final in this release.

### Example 1: Allocate native memory in an arena

```java
import java.lang.foreign.Arena;
import java.lang.foreign.MemorySegment;
import java.lang.foreign.ValueLayout;

public class FfmExample1 {
    public static void main(String[] args) {
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment memory =
                arena.allocate(ValueLayout.JAVA_INT);

            memory.set(ValueLayout.JAVA_INT, 0, 21);
            int value = memory.get(ValueLayout.JAVA_INT, 0);

            System.out.println(value);
        }
    }
}
```

### Example 2: Read and write a native memory segment

```java
import java.lang.foreign.Arena;
import java.lang.foreign.MemorySegment;
import java.lang.foreign.ValueLayout;

public class FfmExample2 {
    public static void main(String[] args) {
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment memory =
                arena.allocate(2 * ValueLayout.JAVA_LONG.byteSize());

            memory.set(ValueLayout.JAVA_LONG, 0, 100L);
            memory.set(ValueLayout.JAVA_LONG, 8, 200L);

            long first = memory.get(ValueLayout.JAVA_LONG, 0);
            long second = memory.get(ValueLayout.JAVA_LONG, 8);

            System.out.println(first + second);
        }
    }
}
```

---

## 11. Vector API (JEP 448) — Sixth Incubator in Java 21

### What it is

The Vector API enables vector computations that can use CPU vector instructions to process multiple values in parallel. It is useful for numerical, scientific, and data-processing workloads. Java 21 provides an incubator API, so its API can change.

### Example 1: Add integer vectors

```java
import jdk.incubator.vector.*;

public class VectorExample1 {
    public static void main(String[] args) {
        var species = IntVector.SPECIES_PREFERRED;

        int[] a = {1, 2, 3, 4, 5, 6, 7, 8};
        int[] b = {10, 20, 30, 40, 50, 60, 70, 80};
        int[] result = new int[a.length];

        for (int i = 0; i < a.length; i += species.length()) {
            var mask = species.indexInRange(i, a.length);
            var va = IntVector.fromArray(species, a, i, mask);
            var vb = IntVector.fromArray(species, b, i, mask);
            va.add(vb).intoArray(result, i, mask);
        }

        System.out.println(java.util.Arrays.toString(result));
    }
}
```

### Example 2: Multiply vector elements

```java
import jdk.incubator.vector.*;

public class VectorExample2 {
    public static void main(String[] args) {
        var species = IntVector.SPECIES_PREFERRED;
        int[] values = {1, 2, 3, 4, 5, 6, 7, 8};
        int[] result = new int[values.length];

        for (int i = 0; i < values.length; i += species.length()) {
            var mask = species.indexInRange(i, values.length);
            var vector = IntVector.fromArray(species, values, i, mask);
            vector.mul(10).intoArray(result, i, mask);
        }

        System.out.println(java.util.Arrays.toString(result));
    }
}
```

---

## 12. Generational ZGC (JEP 439) — Final

### What it is

Generational ZGC divides the heap into young and old generations. Most objects are short-lived, so collecting young objects more frequently can reduce garbage-collection overhead.

It is a garbage collector feature, not a new Java syntax feature.

### Example 1: Enable Generational ZGC

```bash
java -XX:+UseZGC -XX:+ZGenerational -jar application.jar
```

### Example 2: Enable it with a heap limit and GC logging

```bash
java -Xms512m -Xmx2g \
     -XX:+UseZGC \
     -XX:+ZGenerational \
     -Xlog:gc* \
     -jar application.jar
```

---

## 13. Key Encapsulation Mechanism API (JEP 452) — Final

### What it is

A Key Encapsulation Mechanism (KEM) is a cryptographic technique that allows two parties to establish a shared secret using public-key cryptography. Java 21 adds a standard KEM API.

The shared secret can then be used with a symmetric encryption algorithm. KEM itself is not a replacement for all encryption or key-management practices.

### Example 1: Generate a KEM key pair

```java
import java.security.*;

public class KemExample1 {
    public static void main(String[] args) throws Exception {
        KeyPairGenerator generator = KeyPairGenerator.getInstance("X25519");
        KeyPair keyPair = generator.generateKeyPair();

        System.out.println(keyPair.getPublic().getAlgorithm());
        System.out.println(keyPair.getPrivate().getAlgorithm());
    }
}
```

### Example 2: Encapsulate and decapsulate a shared secret

```java
import javax.crypto.*;
import java.security.*;

public class KemExample2 {
    public static void main(String[] args) throws Exception {
        KeyPairGenerator generator = KeyPairGenerator.getInstance("X25519");
        KeyPair keyPair = generator.generateKeyPair();

        KEM kem = KEM.getInstance("DHKEM");
        KEM.Encapsulated encapsulated =
            kem.newEncapsulator(keyPair.getPublic()).encapsulate();

        SecretKey senderSecret = encapsulated.key();
        byte[] encapsulation = encapsulated.encapsulation();

        SecretKey receiverSecret =
            kem.newDecapsulator(keyPair.getPrivate())
               .decapsulate(encapsulation);

        System.out.println(
            java.util.Arrays.equals(
                senderSecret.getEncoded(),
                receiverSecret.getEncoded()
            )
        );
    }
}
```

---

## 14. Prepare to Disallow the Dynamic Loading of Agents (JEP 451)

### What it is

Java 21 issues warnings when tools dynamically load Java agents into an already-running JVM. This prepares the platform for a future default restriction. Agents used at JVM startup with `-javaagent` are not the same as dynamically attached agents.

This is mainly relevant to profilers, monitoring tools, APM agents, and instrumentation libraries.

### Example 1: Load an agent at JVM startup

```bash
java -javaagent:my-agent.jar -jar application.jar
```

### Example 2: Enable dynamic agent loading explicitly

```bash
java -XX:+EnableDynamicAgentLoading -jar application.jar
```

Use this option only when your tooling genuinely requires dynamic agent attachment. Check the documentation for the specific profiler or monitoring agent.

---

## 15. Deprecate the Windows 32-bit x86 Port for Removal (JEP 449)

### What it is

Java 21 deprecated the Windows 32-bit x86 port for future removal. This is a platform-support change, not a Java programming-language feature. Applications targeting supported 64-bit platforms are generally unaffected.

### Example 1: Check the Java runtime architecture

```bash
java -XshowSettings:properties -version
```

Look for the `os.arch` property in the output.

### Example 2: Check the installed Java version

```bash
java -version
```

Use a supported 64-bit JDK distribution for new Windows deployments.

---

## Preview and Incubator Features: How to Run Them

Java 21 preview language features generally require preview to be enabled at compile time and runtime:

```bash
javac --release 21 --enable-preview Example.java
java --enable-preview Example
```

For the Vector API, add the incubator module:

```bash
javac --release 21 --add-modules jdk.incubator.vector VectorExample1.java
java --add-modules jdk.incubator.vector VectorExample1
```

The FFM API and other preview APIs may also require `--enable-preview`. Always compile and run with the matching Java 21 JDK.

## Quick Revision Table

| Feature | JEP | Java 21 status | Main benefit |
|---|---:|---|---|
| Virtual Threads | 444 | Final | Lightweight concurrency |
| Sequenced Collections | 431 | Final | Consistent first/last/reversed collection operations |
| Record Patterns | 440 | Final | Deconstruct record values |
| Pattern Matching for switch | 441 | Final | Type-based switch branches |
| String Templates | 430 | Preview | Interpolate expressions into strings |
| Unnamed Patterns and Variables | 443 | Preview | Ignore values intentionally |
| Unnamed Classes and Instance Main Methods | 445 | Preview | Reduce beginner-program boilerplate |
| Scoped Values | 446 | Preview | Share immutable data within a bounded scope |
| Structured Concurrency | 453 | Preview | Manage related concurrent tasks as one unit |
| Foreign Function & Memory API | 442 | Third preview | Work with native code and memory |
| Vector API | 448 | Sixth incubator | Vectorized computation |
| Generational ZGC | 439 | Final | Generational garbage collection |
| Key Encapsulation Mechanism API | 452 | Final | Standard API for establishing shared secrets |
| Dynamic Agent Loading warning | 451 | JDK change | Prepare for stronger agent-loading integrity |
| Windows 32-bit x86 port deprecation | 449 | JDK change | Platform support lifecycle |

## Recommended Learning Order

For enterprise Java and Spring Boot development, study these first:

1. Virtual Threads — useful for high-concurrency services.
2. Pattern Matching for `switch` — clearer business-rule implementation.
3. Record Patterns — cleaner DTO and domain-data processing.
4. Sequenced Collections — useful collection APIs.
5. Generational ZGC — JVM performance and memory management.
6. Key Encapsulation Mechanism API — useful to understand modern cryptographic APIs.

Then explore preview and incubator features for awareness, experimentation, and future compatibility.

## Official References

- [Oracle Java 21 Release Notes](https://www.oracle.com/java/technologies/javase/21all-relnotes.html)
- [Oracle Java 21 Language Changes](https://docs.oracle.com/en/java/javase/21/language/java-language-changes-release.html)
- [Oracle JDK 21 Migration Guide](https://docs.oracle.com/en/java/javase/21/migrate/jdk-migration-guide.html)
- [OpenJDK JEP Index](https://openjdk.org/jeps/0)



## State of Java 2026 Performance
![alt text](image.png)