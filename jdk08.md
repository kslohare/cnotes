# Java 8 (JDK 8) Key Features & Examples

Java 8 (released in March 2014) was a landmark release that introduced functional programming paradigms, a modern Date/Time API, and powerful stream processing capabilities to the Java ecosystem.

---

## 1. Lambda Expressions

Lambda expressions enable you to treat functionality as a method argument or code as data. They provide a clear and concise way to represent a single-method interface (Functional Interface) using an expression.

### Example 1: Implementing a Custom Functional Interface
```java
@FunctionalInterface
interface MathOperation {
    int operate(int a, int b);
}

public class LambdaExample1 {
    public static void main(String[] args) {
        MathOperation addition = (a, b) -> a + b;
        MathOperation multiplication = (a, b) -> a * b;

        System.out.println("10 + 5 = " + addition.operate(10, 5));
        System.out.println("10 * 5 = " + multiplication.operate(10, 5));
    }
}
```

### Example 2: Sorting a List with Comparator
```java
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

public class LambdaExample2 {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Charlie", "Alice", "Bob");

        // Sorting in descending order using a lambda expression
        Collections.sort(names, (s1, s2) -> s2.compareTo(s1));

        System.out.println(names); // Output: [Charlie, Bob, Alice]
    }
}
```

---

## 2. Functional Interfaces (`java.util.function`)

A Functional Interface is an interface that contains exactly one abstract method. Java 8 introduced the `@FunctionalInterface` annotation and a rich set of built-in functional interfaces like `Predicate`, `Function`, `Consumer`, and `Supplier`.

### Example 1: Using `Predicate` and `Consumer`
```java
import java.util.Arrays;
import java.util.List;
import java.util.function.Consumer;
import java.util.function.Predicate;

public class FunctionalInterfaceExample1 {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);

        Predicate<Integer> isEven = n -> n % 2 == 0;
        Consumer<Integer> printNumber = n -> System.out.println("Even number: " + n);

        numbers.stream()
               .filter(isEven)
               .forEach(printNumber);
    }
}
```

### Example 2: Using `Function` and `Supplier`
```java
import java.util.function.Function;
import java.util.function.Supplier;

public class FunctionalInterfaceExample2 {
    public static void main(String[] args) {
        Supplier<Double> randomValueSupplier = () -> Math.random() * 100;
        Function<Double, String> formatter = val -> String.format("Generated Value: %.2f", val);

        Double randomVal = randomValueSupplier.get();
        System.out.println(formatter.apply(randomVal));
    }
}
```

---

## 3. Streams API (`java.util.stream`)

The Streams API allows functional-style operations on streams of elements, such as map-reduce transformations on collections, without modifying the underlying data source.

### Example 1: Filtering, Mapping, and Collecting
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class StreamExample1 {
    public static void main(String[] args) {
        List<String> languages = Arrays.asList("Java", "Python", "JavaScript", "C++", "Julia");

        List<String> jLanguages = languages.stream()
                .filter(lang -> lang.startsWith("J"))
                .map(String::toUpperCase)
                .collect(Collectors.toList());

        System.out.println(jLanguages); // Output: [JAVA, JAVASCRIPT, JULIA]
    }
}
```

### Example 2: Reducing and Aggregating Numbers
```java
import java.util.Arrays;
import java.util.List;

public class StreamExample2 {
    public static void main(String[] args) {
        List<Integer> prices = Arrays.asList(100, 200, 300, 400);

        int totalAfterDiscount = prices.stream()
                .map(price -> (int) (price * 0.9)) // 10% discount
                .reduce(0, Integer::sum);

        System.out.println("Total discounted price: " + totalAfterDiscount); // Output: 900
    }
}
```

---

## 4. Method References

Method references are compact, easy-to-read lambda expressions for methods that already have a name. They use the `::` operator.

### Example 1: Reference to a Static Method
```java
import java.util.Arrays;
import java.util.List;

public class MethodRefExample1 {
    public static void printUpperCase(String s) {
        System.out.println(s.toUpperCase());
    }

    public static void main(String[] args) {
        List<String> words = Arrays.asList("hello", "world");
        words.forEach(MethodRefExample1::printUpperCase);
    }
}
```

### Example 2: Reference to an Instance Method of an Arbitrary Object
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class MethodRefExample2 {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Alice", "Bob", "Alexander");

        List<Integer> nameLengths = names.stream()
                .map(String::length) // Equivalent to s -> s.length()
                .collect(Collectors.toList());

        System.out.println(nameLengths); // Output: [5, 3, 9]
    }
}
```

---

## 5. Default and Static Methods in Interfaces

Java 8 allows interfaces to have concrete methods using `default` and `static` keywords. This enabled backward compatibility so existing interfaces (like `Collection`) could be updated with new methods without breaking implementing classes.

### Example 1: Default Method in an Interface
```java
interface Vehicle {
    void drive();

    default void honk() {
        System.out.println("Beep! Beep!");
    }
}

class Car implements Vehicle {
    @Override
    public void drive() {
        System.out.println("Car is driving...");
    }
}

public class DefaultMethodExample {
    public static void main(String[] args) {
        Vehicle myCar = new Car();
        myCar.drive();
        myCar.honk(); // Calls default implementation
    }
}
```

### Example 2: Static Method in an Interface
```java
interface Validator {
    static boolean isNullOrEmpty(String str) {
        return str == null || str.trim().isEmpty();
    }
}

public class StaticMethodExample {
    public static void main(String[] args) {
        System.out.println(Validator.isNullOrEmpty(""));      // Output: true
        System.out.println(Validator.isNullOrEmpty("Java 8")); // Output: false
    }
}
```

---

## 6. `Optional` Class (`java.util.Optional`)

`Optional<T>` is a container object used to contain not-null objects. It helps developers avoid `NullPointerException` by explicitly handling absent values.

### Example 1: Avoiding Null Checks with `orElse` and `ifPresent`
```java
import java.util.Optional;

public class OptionalExample1 {
    public static void main(String[] args) {
        Optional<String> email = Optional.ofNullable(null);

        // Provide a fallback value if absent
        String result = email.orElse("no-reply@example.com");
        System.out.println("Email: " + result);

        // Execute code only if value is present
        Optional<String> username = Optional.of("dev_user");
        username.ifPresent(name -> System.out.println("Welcome, " + name));
    }
}
```

### Example 2: Transforming Values with `map` and `orElseThrow`
```java
import java.util.Optional;

public class OptionalExample2 {
    public static void main(String[] args) {
        Optional<String> city = Optional.of("pune");

        String upperCity = city.map(String::toUpperCase)
                               .orElseThrow(() -> new IllegalArgumentException("City not found"));

        System.out.println("City: " + upperCity); // Output: City: PUNE
    }
}
```

---

## 7. New Date and Time API (`java.time`)

Java 8 replaced the error-prone, mutable `java.util.Date` and `Calendar` classes with an immutable, thread-safe API inspired by Joda-Time (`LocalDate`, `LocalTime`, `LocalDateTime`, `ZonedDateTime`, `Period`, `Duration`).

### Example 1: Working with `LocalDate` and `LocalDateTime`
```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class DateTimeExample1 {
    public static void main(String[] args) {
        LocalDate today = LocalDate.now();
        LocalDate nextWeek = today.plusWeeks(1);
        System.out.println("Today: " + today + ", Next Week: " + nextWeek);

        LocalDateTime now = LocalDateTime.now();
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm");
        System.out.println("Formatted DateTime: " + now.format(formatter));
    }
}
```

### Example 2: Handling Time Zones and Calculating Differences (`ZonedDateTime` & `Period`)
```java
import java.time.LocalDate;
import java.time.Month;
import java.time.Period;
import java.time.ZoneId;
import java.time.ZonedDateTime;

public class DateTimeExample2 {
    public static void main(String[] args) {
        ZonedDateTime indiaTime = ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));
        ZonedDateTime utcTime = ZonedDateTime.now(ZoneId.of("UTC"));
        System.out.println("IST: " + indiaTime);
        System.out.println("UTC: " + utcTime);

        LocalDate startDate = LocalDate.of(2014, Month.MARCH, 18); // Java 8 release date
        LocalDate currentDate = LocalDate.now();
        Period age = Period.between(startDate, currentDate);
        System.out.println("Years since Java 8 release: " + age.getYears());
    }
}
```

---

## 8. Collectors & Grouping (`java.util.stream.Collectors`)

The `Collectors` utility class provides advanced reduction operations, such as grouping elements by a classifier, partitioning, and joining strings.

### Example 1: Grouping Elements with `groupingBy`
```java
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class CollectorsExample1 {
    public static void main(String[] args) {
        List<String> items = Arrays.asList("apple", "banana", "apricot", "blueberry", "cherry");

        Map<Character, List<String>> groupedByFirstLetter = items.stream()
                .collect(Collectors.groupingBy(word -> word.charAt(0)));

        System.out.println(groupedByFirstLetter);
        // Output: {a=[apple, apricot], b=[banana, blueberry], c=[cherry]}
    }
}
```

### Example 2: Joining Strings with Delimiter, Prefix, and Suffix
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class CollectorsExample2 {
    public static void main(String[] args) {
        List<String> roles = Arrays.asList("ADMIN", "USER", "MODERATOR");

        String formattedRoles = roles.stream()
                .collect(Collectors.joining(", ", "[", "]"));

        System.out.println(formattedRoles); // Output: [ADMIN, USER, MODERATOR]
    }
}
```

---

## 9. Parallel Array Sorting & Parallel Streams

Java 8 introduced `Arrays.parallelSort()` and `Collection.parallelStream()` to leverage multi-core processors using the Fork/Join framework under the hood.

### Example 1: `Arrays.parallelSort()`
```java
import java.util.Arrays;

public class ParallelExample1 {
    public static void main(String[] args) {
        int[] numbers = {9, 3, 1, 5, 13, 12, 7, 4};

        Arrays.parallelSort(numbers);

        System.out.println(Arrays.toString(numbers)); // Output: [1, 3, 4, 5, 7, 9, 12, 13]
    }
}
```

### Example 2: Processing Data with `parallelStream()`
```java
import java.util.stream.IntStream;

public class ParallelExample2 {
    public static void main(String[] args) {
        long count = IntStream.rangeClosed(1, 1_000_000)
                .parallel()
                .filter(n -> n % 2 == 0)
                .count();

        System.out.println("Even numbers count: " + count); // Output: 500000
    }
}
```

---

## 10. Base64 Encoding and Decoding (`java.util.Base64`)

Java 8 added a standard, built-in API for Base64 encoding and decoding (Basic, URL-safe, and MIME), eliminating the need for third-party libraries or internal `sun.misc` classes.

### Example 1: Basic Base64 Encoding and Decoding
```java
import java.nio.charset.StandardCharsets;
import java.util.Base64;

public class Base64Example1 {
    public static void main(String[] args) {
        String original = "Java 8 Base64 Encoding";

        String encoded = Base64.getEncoder().encodeToString(original.getBytes(StandardCharsets.UTF_8));
        System.out.println("Encoded: " + encoded);

        byte[] decodedBytes = Base64.getDecoder().decode(encoded);
        String decoded = new String(decodedBytes, StandardCharsets.UTF_8);
        System.out.println("Decoded: " + decoded);
    }
}
```

### Example 2: URL-Safe Base64 Encoding
```java
import java.nio.charset.StandardCharsets;
import java.util.Base64;

public class Base64Example2 {
    public static void main(String[] args) {
        String urlParam = "https://example.com/search?q=java+8&page=1";

        String urlEncoded = Base64.getUrlEncoder().encodeToString(urlParam.getBytes(StandardCharsets.UTF_8));
        System.out.println("URL-Safe Encoded: " + urlEncoded);

        String urlDecoded = new String(Base64.getUrlDecoder().decode(urlEncoded), StandardCharsets.UTF_8);
        System.out.println("URL-Safe Decoded: " + urlDecoded);
    }
}
```

---

## 11. `CompletableFuture` (Asynchronous Programming)

`CompletableFuture` extends `Future` and provides a powerful, non-blocking way to write asynchronous, event-driven code and chain multiple dependent tasks.

### Example 1: Chaining Asynchronous Tasks with `supplyAsync` and `thenApply`
```java
import java.util.concurrent.CompletableFuture;

public class CompletableFutureExample1 {
    public static void main(String[] args) {
        CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
            return "Order #1024";
        }).thenApply(order -> {
            return order + " -> Payment Processed";
        }).thenApply(status -> {
            return status + " -> Shipped";
        });

        System.out.println(future.join());
    }
}
```

### Example 2: Combining Two Independent Futures with `thenCombine`
```java
import java.util.concurrent.CompletableFuture;

public class CompletableFutureExample2 {
    public static void main(String[] args) {
        CompletableFuture<Double> priceFuture = CompletableFuture.supplyAsync(() -> 250.0);
        CompletableFuture<Double> taxRateFuture = CompletableFuture.supplyAsync(() -> 0.18);

        CompletableFuture<Double> totalFuture = priceFuture.thenCombine(
                taxRateFuture,
                (price, tax) -> price + (price * tax)
        );

        System.out.println("Final Price with Tax: " + totalFuture.join()); // Output: 295.0
    }
}
```
