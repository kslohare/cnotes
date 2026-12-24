# Java 17 (JDK 17 LTS) Key Features & Examples

Java 17 (released in September 2021) is a major Long-Term Support (LTS) release that finalized modern data-modeling and control-flow features introduced between Java 12 and 16—including **Sealed Classes**, **Records**, **Text Blocks**, **Switch Expressions**, and **Pattern Matching for `instanceof`**.

---

## 1. Sealed Classes and Interfaces (JEP 409)

Sealed classes and interfaces restrict which other classes or interfaces may extend or implement them. They use the `sealed` and `permits` modifiers, while permitted subclasses must be declared `final`, `sealed`, or `non-sealed`.

### Example 1: Sealed Class Hierarchy
```java
public sealed class Shape permits Circle, Rectangle {
    public abstract double area();
}

final class Circle extends Shape {
    private final double radius;
    public Circle(double radius) { this.radius = radius; }

    @Override
    public double area() { return Math.PI * radius * radius; }
}

non-sealed class Rectangle extends Shape {
    private final double width, height;
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public double area() { return width * height; }
}

public class SealedClassExample {
    public static void main(String[] args) {
        Shape c = new Circle(5);
        Shape r = new Rectangle(4, 6);
        System.out.println("Circle area: " + c.area());
        System.out.println("Rectangle area: " + r.area());
    }
}
```

### Example 2: Sealed Interface with Records
```java
sealed interface PaymentResult permits Success, Failure {}

record Success(String transactionId) implements PaymentResult {}
record Failure(String reason) implements PaymentResult {}

public class SealedInterfaceExample {
    public static void main(String[] args) {
        PaymentResult result = new Success("TXN-98765");

        if (result instanceof Success s) {
            System.out.println("Payment succeeded: " + s.transactionId());
        } else if (result instanceof Failure f) {
            System.out.println("Payment failed: " + f.reason());
        }
    }
}
```

---

## 2. Records (Finalized in Java 16, Core in JDK 17 LTS)

Records provide a compact syntax for declaring immutable data-carrier classes. The compiler automatically generates `private final` fields, canonical constructors, accessor methods, `equals()`, `hashCode()`, and `toString()`.

### Example 1: Basic Record Declaration and Usage
```java
record Employee(int id, String name, String department) {}

public class RecordExample1 {
    public static void main(String[] args) {
        Employee emp1 = new Employee(101, "Aarav", "Engineering");
        Employee emp2 = new Employee(101, "Aarav", "Engineering");

        System.out.println(emp1.name());           // Accessor method (not getName())
        System.out.println(emp1);                  // Auto-generated toString()
        System.out.println(emp1.equals(emp2));     // Output: true
    }
}
```

### Example 2: Compact Constructor for Validation
```java
record Product(String name, double price) {
    // Compact constructor validates inputs without repeating parameter list
    public Product {
        if (price < 0) {
            throw new IllegalArgumentException("Price cannot be negative");
        }
        name = name.trim();
    }
}

public class RecordExample2 {
    public static void main(String[] args) {
        Product laptop = new Product("  MacBook Pro  ", 1999.99);
        System.out.println(laptop); // Output: Product[name=MacBook Pro, price=1999.99]
    }
}
```

---

## 3. Pattern Matching for `instanceof` (Finalized in Java 16, Core in JDK 17 LTS)

Pattern matching eliminates boilerplate explicit casting after an `instanceof` check by binding a pattern variable directly when the type test succeeds.

### Example 1: Simplifying Type Checks and Casting
```java
public class PatternInstanceofExample1 {
    public static void printLength(Object obj) {
        if (obj instanceof String s) {
            // 's' is already cast to String and in scope here
            System.out.println("String length: " + s.length());
        } else {
            System.out.println("Not a String");
        }
    }

    public static void main(String[] args) {
        printLength("Java 17 LTS");
        printLength(42);
    }
}
```

### Example 2: Combining Pattern Variable with Additional Conditions (`&&`)
```java
public class PatternInstanceofExample2 {
    public static void checkDiscountEligibility(Object item) {
        if (item instanceof String code && code.startsWith("PROMO_") && code.length() == 10) {
            System.out.println("Valid promo code applied: " + code);
        } else {
            System.out.println("Invalid promo code");
        }
    }

    public static void main(String[] args) {
        checkDiscountEligibility("PROMO_2026"); // Valid
        checkDiscountEligibility("INVALID");    // Invalid
    }
}
```

---

## 4. Text Blocks (Finalized in Java 15, Core in JDK 17 LTS)

Text blocks (`"""`) allow multi-line string literals without ugly escape sequences (`\n`, `\"`) or string concatenation, automatically managing incidental leading indentation.

### Example 1: Formatting Clean JSON Payloads
```java
public class TextBlockJsonExample {
    public static void main(String[] args) {
        String json = """
                {
                  "version": 17,
                  "lts": true,
                  "features": ["Sealed Classes", "Records", "Text Blocks"]
                }
                """;

        System.out.println(json);
    }
}
```

### Example 2: Writing Multi-Line SQL Queries with `.formatted()`
```java
public class TextBlockSqlExample {
    public static void main(String[] args) {
        String query = """
                SELECT id, username, email
                FROM users
                WHERE status = '%s'
                  AND role = '%s'
                ORDER BY created_at DESC;
                """.formatted("ACTIVE", "ADMIN");

        System.out.println(query);
    }
}
```

---

## 5. Switch Expressions (Finalized in Java 14, Core in JDK 17 LTS)

Switch expressions allow `switch` to return a value directly, use arrow labels (`->`) that prevent accidental fall-through, match multiple constants per case, and use `yield` for multi-statement blocks.

### Example 1: Returning Values with Arrow Syntax (`->`)
```java
public class SwitchExpressionExample1 {
    public static void main(String[] args) {
        String day = "SATURDAY";

        String dayType = switch (day) {
            case "MONDAY", "TUESDAY", "WEDNESDAY", "THURSDAY", "FRIDAY" -> "Weekday";
            case "SATURDAY", "SUNDAY" -> "Weekend";
            default -> throw new IllegalArgumentException("Invalid day: " + day);
        };

        System.out.println(day + " is a " + dayType);
    }
}
```

### Example 2: Using Multi-Line Blocks and `yield`
```java
public class SwitchExpressionExample2 {
    public static int calculateShipping(String tier, double orderAmount) {
        return switch (tier) {
            case "GOLD" -> 0;
            case "SILVER" -> {
                System.out.println("Applying 50% shipping discount for Silver tier");
                yield orderAmount > 50 ? 0 : 5;
            }
            default -> 10;
        };
    }

    public static void main(String[] args) {
        System.out.println("Shipping cost: $" + calculateShipping("SILVER", 40.0));
    }
}
```

---

## 6. Helpful `NullPointerException`s (Enabled by Default in JDK 17)

Originally introduced in Java 14 (JEP 358) and enabled by default in later releases, the JVM analyzes bytecode instructions to pinpoint the exact variable or method return value that was `null` in chained expressions.

### Example 1: Pinpointing Null in Chained Method Calls
```java
public class HelpfulNpeExample1 {
    static class Address { String city; }
    static class User { Address address; }

    public static void main(String[] args) {
        User user = new User();
        // Throws NPE with clear message:
        // Cannot read field "city" because "user.address" is null
        System.out.println(user.address.city.toUpperCase());
    }
}
```

### Example 2: Pinpointing Null in Array Access
```java
public class HelpfulNpeExample2 {
    public static void main(String[] args) {
        String[][] matrix = new String[2][];
        // Throws NPE with clear message:
        // Cannot store to object array because "matrix[0]" is null
        matrix[0][1] = "Java 17";
    }
}
```

---

## 7. Enhanced Pseudo-Random Number Generators (JEP 356)

Java 17 introduced the `RandomGenerator` interface and `RandomGeneratorFactory`, providing a unified API and new algorithms (such as LXM generators) for stream-based and jumpable pseudo-random number generation.

### Example 1: Using `RandomGeneratorFactory` with Specific Algorithms
```java
import java.util.random.RandomGenerator;
import java.util.random.RandomGeneratorFactory;

public class RandomGeneratorExample1 {
    public static void main(String[] args) {
        RandomGenerator generator = RandomGeneratorFactory.of("L64X128MixRandom").create();

        generator.ints(5, 1, 100)
                 .forEach(n -> System.out.println("Random number: " + n));
    }
}
```

### Example 2: Listing Available Random Generator Algorithms
```java
import java.util.random.RandomGeneratorFactory;

public class RandomGeneratorExample2 {
    public static void main(String[] args) {
        RandomGeneratorFactory.all()
                .map(RandomGeneratorFactory::name)
                .sorted()
                .forEach(System.out::println);
    }
}
```

---

## 8. `Stream.toList()` Method (Added in Java 16, Core in JDK 17 LTS)

Java 16 added a convenient `toList()` method directly on `Stream<T>`, returning an unmodifiable `List` without needing `.collect(Collectors.toList())`.

### Example 1: Converting a Stream Directly to an Unmodifiable List
```java
import java.util.List;
import java.util.stream.Stream;

public class StreamToListExample1 {
    public static void main(String[] args) {
        List<String> upperNames = Stream.of("java", "kotlin", "scala")
                .map(String::toUpperCase)
                .toList();

        System.out.println(upperNames); // Output: [JAVA, KOTLIN, SCALA]
    }
}
```

### Example 2: Verifying Immutability of `Stream.toList()`
```java
import java.util.List;

public class StreamToListExample2 {
    public static void main(String[] args) {
        List<Integer> evens = List.of(1, 2, 3, 4, 5, 6).stream()
                .filter(n -> n % 2 == 0)
                .toList();

        System.out.println("Evens: " + evens);
        try {
            evens.add(8); // Throws UnsupportedOperationException
        } catch (UnsupportedOperationException e) {
            System.out.println("List returned by Stream.toList() is unmodifiable.");
        }
    }
}
```

---

## 9. `HexFormat` Utility Class (`java.util.HexFormat`)

Java 17 introduced `java.util.HexFormat` to convert between bytes, primitive types, and hexadecimal strings with customizable delimiters, prefixes, and casing.

### Example 1: Converting Byte Arrays to Hex Strings and Back
```java
import java.nio.charset.StandardCharsets;
import java.util.HexFormat;

public class HexFormatExample1 {
    public static void main(String[] args) {
        HexFormat hex = HexFormat.of();

        byte[] data = "JDK17".getBytes(StandardCharsets.UTF_8);
        String hexString = hex.formatHex(data);
        System.out.println("Hex: " + hexString); // Output: 4a444b3137

        byte[] parsed = hex.parseHex(hexString);
        System.out.println("Parsed: " + new String(parsed, StandardCharsets.UTF_8));
    }
}
```

### Example 2: Formatting MAC-Style Delimited Hex Strings
```java
import java.util.HexFormat;

public class HexFormatExample2 {
    public static void main(String[] args) {
        HexFormat macFormat = HexFormat.ofDelimiter(":").withUpperCase();

        byte[] macBytes = {(byte) 0x00, (byte) 0x1A, (byte) 0x2B, (byte) 0x3C, (byte) 0x4D, (byte) 0x5E};
        String formattedMac = macFormat.formatHex(macBytes);

        System.out.println("MAC Address: " + formattedMac); // Output: 00:1A:2B:3C:4D:5E
    }
}
```

---

## 10. Strongly Encapsulate JDK Internals (JEP 403)

Java 17 completed the encapsulation of internal `sun.*` and `jdk.internal.*` APIs (except critical APIs like `sun.misc.Unsafe`), improving security and maintainability by removing the `--illegal-access` relaxed mode.

### Example 1: Migrating from Internal Base64 to Standard `java.util.Base64`
```java
import java.nio.charset.StandardCharsets;
import java.util.Base64;

public class EncapsulationMigrationExample1 {
    public static void main(String[] args) {
        // Legacy internal sun.misc.BASE64Encoder is inaccessible in JDK 17
        // Use standard java.util.Base64 instead:
        String encoded = Base64.getEncoder().encodeToString("SecureApp".getBytes(StandardCharsets.UTF_8));
        System.out.println("Standard Base64: " + encoded);
    }
}
```

### Example 2: Using `MethodHandles.Lookup` Instead of `setAccessible(true)` on JDK Internals
```java
import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

public class EncapsulationMigrationExample2 {
    private int counter = 10;

    public static void main(String[] args) throws Throwable {
        EncapsulationMigrationExample2 obj = new EncapsulationMigrationExample2();

        // Modern, supported reflection alternative using VarHandle
        VarHandle handle = MethodHandles.lookup()
                .findVarHandle(EncapsulationMigrationExample2.class, "counter", int.class);

        handle.set(obj, 25);
        System.out.println("Updated counter via VarHandle: " + obj.counter);
    }
}
```
