# Java 11 (JDK 11 LTS) Key Features & Examples

Java 11 (released in September 2018) was the first Long-Term Support (LTS) release under Java's six-month release cadence. It standardized the modern HTTP Client API, added convenient `String` and `Files` utility methods, and allowed running single-file source code directly.

---

## 1. Standard HTTP Client API (`java.net.http`)

Introduced as an incubator in Java 9 and standardized in Java 11, the `HttpClient` API supports HTTP/1.1, HTTP/2, WebSockets, and both synchronous and asynchronous requests without third-party libraries.

### Example 1: Synchronous GET Request
```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class HttpClientSyncExample {
    public static void main(String[] args) throws Exception {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://httpbin.org/get"))
                .GET()
                .build();

        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println("Status Code: " + response.statusCode());
        System.out.println("Body: " + response.body());
    }
}
```

### Example 2: Asynchronous POST Request
```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.concurrent.CompletableFuture;

public class HttpClientAsyncExample {
    public static void main(String[] args) {
        HttpClient client = HttpClient.newHttpClient();
        String jsonPayload = "{\"name\":\"Java 11\",\"type\":\"LTS\"}";

        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://httpbin.org/post"))
                .header("Content-Type", "application/json")
                .POST(HttpRequest.BodyPublishers.ofString(jsonPayload))
                .build();

        CompletableFuture<String> responseFuture = client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
                .thenApply(HttpResponse::body);

        System.out.println("Async Response: " + responseFuture.join());
    }
}
```

---

## 2. New `String` Utility Methods

Java 11 added six practical methods to `java.lang.String`: `isBlank()`, `lines()`, `strip()`, `stripLeading()`, `stripTrailing()`, and `repeat(int)`.

### Example 1: `isBlank()`, `strip()`, and `repeat()`
```java
public class StringMethodsExample1 {
    public static void main(String[] args) {
        String whitespaceStr = "   \t\n  ";
        System.out.println("Is Blank: " + whitespaceStr.isBlank()); // Output: true

        // strip() is Unicode-aware, unlike trim()
        String padded = "  \u2005Hello Java 11\u2005  ";
        System.out.println("Stripped: '" + padded.strip() + "'");

        String divider = "-".repeat(20);
        System.out.println(divider); // Output: --------------------
    }
}
```

### Example 2: Splitting Multi-line Strings with `lines()`
```java
import java.util.List;
import java.util.stream.Collectors;

public class StringMethodsExample2 {
    public static void main(String[] args) {
        String multiLine = "Line 1\nLine 2\r\nLine 3";

        List<String> linesList = multiLine.lines()
                .map(String::toUpperCase)
                .collect(Collectors.toList());

        System.out.println(linesList); // Output: [LINE 1, LINE 2, LINE 3]
    }
}
```

---

## 3. Local-Variable Syntax for Lambda Parameters (`var` in Lambdas)

Building on `var` introduced in Java 10, Java 11 allows `var` to be used when declaring formal parameters of implicitly typed lambda expressions. This is primarily useful when you want to apply annotations (such as `@NonNull`) to lambda parameters.

### Example 1: Using `var` with Annotations in Lambdas
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class VarLambdaExample1 {
    public static void main(String[] args) {
        List<String> items = Arrays.asList("apple", "banana", "cherry");

        // Using var allows modifiers or annotations like (@Deprecated var x)
        List<String> result = items.stream()
                .map((@Deprecated var s) -> s.toUpperCase())
                .collect(Collectors.toList());

        System.out.println(result);
    }
}
```

### Example 2: Uniform Syntax Across Lambda Parameters
```java
import java.util.function.BiFunction;

public class VarLambdaExample2 {
    public static void main(String[] args) {
        // Note: If var is used for one parameter, it must be used for all parameters
        BiFunction<Integer, Integer, Integer> multiply = (var a, var b) -> a * b;

        System.out.println("Product: " + multiply.apply(6, 7)); // Output: 42
    }
}
```

---

## 4. Reading and Writing Files Easily (`Files.readString` & `Files.writeString`)

Java 11 simplified file I/O for small text files by adding `Files.readString(Path)` and `Files.writeString(Path, CharSequence)`, eliminating boilerplate `BufferedReader` or `byte[]` conversions.

### Example 1: Writing Text to a File
```java
import java.nio.file.Files;
import java.nio.file.Path;

public class FilesWriteExample {
    public static void main(String[] args) throws Exception {
        Path tempFile = Files.createTempFile("jdk11-demo-", ".txt");
        Files.writeString(tempFile, "Hello from Java 11 Files API!");

        System.out.println("Written to: " + tempFile);
    }
}
```

### Example 2: Reading Text from a File
```java
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

public class FilesReadExample {
    public static void main(String[] args) throws Exception {
        Path tempFile = Files.createTempFile("jdk11-read-", ".txt");
        Files.writeString(tempFile, "Line A\nLine B", StandardCharsets.UTF_8);

        String content = Files.readString(tempFile, StandardCharsets.UTF_8);
        System.out.println("File Content:\n" + content);
    }
}
```

---

## 5. `Collection.toArray(IntFunction)`

Java 11 added an overloaded `toArray(IntFunction<T[]> generator)` default method to the `Collection` interface, making it cleaner to convert collections into typed arrays without passing a dummy empty array (`new String[0]`).

### Example 1: Converting a `List` to a Typed Array
```java
import java.util.Arrays;
import java.util.List;

public class CollectionToArrayExample1 {
    public static void main(String[] args) {
        List<String> frameworks = List.of("Spring Boot", "Micronaut", "Quarkus");

        // Clean constructor reference syntax
        String[] array = frameworks.toArray(String[]::new);

        System.out.println(Arrays.toString(array));
    }
}
```

### Example 2: Converting a Filtered `Set` to an Array
```java
import java.util.Arrays;
import java.util.Set;
import java.util.stream.Collectors;

public class CollectionToArrayExample2 {
    public static void main(String[] args) {
        Set<Integer> numbers = Set.of(10, 25, 30, 45, 50);

        Integer[] multiplesOfTen = numbers.stream()
                .filter(n -> n % 10 == 0)
                .collect(Collectors.toSet())
                .toArray(Integer[]::new);

        System.out.println(Arrays.toString(multiplesOfTen));
    }
}
```

---

## 6. `Predicate.not()` Method

Java 11 introduced the static `Predicate.not(Predicate<T>)` helper method to negate existing predicates or method references cleanly without awkward lambda casts.

### Example 1: Filtering Non-Blank Strings Using Method References
```java
import java.util.Arrays;
import java.util.List;
import java.util.function.Predicate;
import java.util.stream.Collectors;

public class PredicateNotExample1 {
    public static void main(String[] args) {
        List<String> lines = Arrays.asList("Java", "  ", "Python", "", "Go");

        List<String> nonBlank = lines.stream()
                .filter(Predicate.not(String::isBlank))
                .collect(Collectors.toList());

        System.out.println(nonBlank); // Output: [Java, Python, Go]
    }
}
```

### Example 2: Negating a Reusable Custom Predicate
```java
import java.util.List;
import java.util.function.Predicate;
import java.util.stream.Collectors;

public class PredicateNotExample2 {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6);
        Predicate<Integer> isEven = n -> n % 2 == 0;

        List<Integer> oddNumbers = numbers.stream()
                .filter(Predicate.not(isEven))
                .collect(Collectors.toList());

        System.out.println("Odd numbers: " + oddNumbers); // Output: [1, 3, 5]
    }
}
```

---

## 7. `Optional.isEmpty()`

Complementing `Optional.isPresent()`, Java 11 added `Optional.isEmpty()` so developers no longer have to write `!optional.isPresent()`.

### Example 1: Checking for Missing Values Directly
```java
import java.util.Optional;

public class OptionalIsEmptyExample1 {
    public static void main(String[] args) {
        Optional<String> emptyOpt = Optional.empty();

        if (emptyOpt.isEmpty()) {
            System.out.println("No value present!");
        }
    }
}
```

### Example 2: Validating Input Parameters
```java
import java.util.Optional;

public class OptionalIsEmptyExample2 {
    public static void processToken(Optional<String> token) {
        if (token.isEmpty() || token.get().isBlank()) {
            System.out.println("Invalid or missing token.");
            return;
        }
        System.out.println("Processing token: " + token.get());
    }

    public static void main(String[] args) {
        processToken(Optional.empty());
        processToken(Optional.of("abc-123"));
    }
}
```

---

## 8. Launch Single-File Source-Code Programs (JEP 330)

Java 11 enhanced the `java` launcher so you can run a single `.java` source file directly without manually compiling it with `javac` first—ideal for quick scripts and learning.

### Example 1: Running a Single `.java` File Directly
```java
// Save as HelloScript.java and run directly via: java HelloScript.java
public class HelloScript {
    public static void main(String[] args) {
        System.out.println("Executed directly without running javac first!");
    }
}
```

### Example 2: Passing Command-Line Arguments to a Source File
```java
// Save as Greeter.java and run via: java Greeter.java Developer
public class Greeter {
    public static void main(String[] args) {
        String name = args.length > 0 ? args[0] : "World";
        System.out.println("Hello, " + name + "!");
    }
}
```

---

## 9. Nest-Based Access Control (JEP 181)

Java 11 introduced *nests*—an access-control context that allows classes that are logically part of the same code entity (such as an outer class and its inner/nested classes) to access each other's `private` members directly without the compiler generating synthetic bridge methods.

### Example 1: Direct Private Access Between Outer and Inner Classes
```java
public class OuterClass {
    private String secret = "Top Secret Data";

    class InnerClass {
        void revealSecret() {
            // Direct bytecode access in Java 11 without synthetic bridge methods
            System.out.println("Accessing: " + secret);
        }
    }

    public static void main(String[] args) {
        OuterClass outer = new OuterClass();
        OuterClass.InnerClass inner = outer.new InnerClass();
        inner.revealSecret();
    }
}
```

### Example 2: Inspecting Nest Mates via Reflection
```java
import java.util.Arrays;

public class NestReflectionExample {
    static class NestedA {}
    static class NestedB {}

    public static void main(String[] args) {
        System.out.println("Nest Host: " + NestedA.class.getNestHost().getName());
        System.out.println("Are Nestmates: " + NestedA.class.isNestmateOf(NestedB.class));
        System.out.println("All Nest Members: " + Arrays.toString(NestReflectionExample.class.getNestMembers()));
    }
}
```
