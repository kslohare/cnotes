# Java 25 (LTS) Features Guide

Java 25, released on September 16, 2025, is a Long-Term Support (LTS) release featuring 18 JDK Enhancement Proposals (JEPs) across language syntax, concurrency, security, runtime performance, and observability.

---

## 1. Language Features

### 1.1 Compact Source Files and Instance Main Methods (JEP 512 — Final)
**Explanation:**  
Java 25 removes the boilerplate required for small programs, scripts, and beginner code. You can write a `main` method without `public`, `static`, or `String[] args`, and you no longer need an explicit class declaration—the compiler implicitly wraps top-level members in an unnamed class. Additionally, the new `java.lang.IO` helper class (automatically imported in compact source files) simplifies console input and output.

**Example 1: Minimal Hello World**
```java
void main() {
    IO.println("Hello, Java 25!");
}
```

**Example 2: Interactive Script with Helper Methods**
```java
String greet(String user) {
    return "Welcome back, " + user + "!";
}

void main() {
    String name = IO.readln("Enter your name: ");
    IO.println(greet(name));
}
```

---

### 1.2 Module Import Declarations (JEP 511 — Final)
**Explanation:**  
Instead of writing dozens of individual package imports or wildcard imports, `import module <module-name>;` imports all public top-level classes and interfaces from every package exported by that module (and its transitive dependencies). This is particularly useful when working with modular standard libraries like `java.base` or `java.sql`.

**Example 1: Importing `java.base`**
```java
import module java.base;

public class DataProcessor {
    public static void main(String[] args) {
        // List, Map, Collectors, Path, Files, and Instant are all available
        List<String> items = List.of("alpha", "beta", "gamma");
        Map<String, Integer> lengths = items.stream()
            .collect(Collectors.toMap(s -> s, String::length));
        System.out.println(lengths + " at " + Instant.now());
    }
}
```

**Example 2: Importing `java.sql` (including transitive `java.xml` / `java.logging`)**
```java
import module java.sql;

public class DbCheck {
    public void connect(String url) throws SQLException {
        try (Connection conn = DriverManager.getConnection(url);
             Statement stmt = conn.createStatement()) {
            ResultSet rs = stmt.executeQuery("SELECT 1");
            System.out.println("Connected: " + rs.next());
        }
    }
}
```

---

### 1.3 Flexible Constructor Bodies (JEP 513 — Final)
**Explanation:**  
Previously, calls to `super(...)` or `this(...)` had to be the very first statement in a constructor. Java 25 allows statements to appear *before* an explicit constructor invocation (the "prologue"), provided they do not reference the uninitialized `this` instance. This lets you validate arguments, compute derived values, or share setup logic cleanly before invoking a superclass constructor.

**Example 1: Validating Arguments Before `super(...)`**
```java
class Account {
    private final String id;
    Account(String id) { this.id = id; }
}

class SavingsAccount extends Account {
    private final double initialDeposit;

    SavingsAccount(String id, double initialDeposit) {
        if (id == null || id.isBlank()) {
            throw new IllegalArgumentException("Account ID cannot be blank");
        }
        if (initialDeposit < 100.0) {
            throw new IllegalArgumentException("Minimum deposit is 100.0");
        }
        super(id.trim().toUpperCase());
        this.initialDeposit = initialDeposit;
    }
}
```

**Example 2: Computing Shared Arguments Before `this(...)`**
```java
class Report {
    private final String title;
    private final String timestamp;

    Report(String title, String timestamp) {
        this.title = title;
        this.timestamp = timestamp;
    }

    Report(String rawTitle) {
        String sanitized = rawTitle == null ? "UNTITLED" : rawTitle.strip();
        String now = java.time.Instant.now().toString();
        this(sanitized, now);
    }
}
```

---

### 1.4 Primitive Types in Patterns, `instanceof`, and `switch` (JEP 507 — Third Preview)
**Explanation:**  
Pattern matching is extended to support all primitive types (`int`, `long`, `double`, `boolean`, etc.) in `instanceof` checks, `switch` expressions/statements, and record patterns. The compiler automatically checks whether a numeric conversion is exact (lossless) at runtime before matching.

**Example 1: Safe Narrowing with `instanceof`**
```java
// Compile & run with: --enable-preview
public class PrimitiveInstanceof {
    static void processSensorReading(double reading) {
        // Matches only if 'reading' can be represented as an exact int without data loss
        if (reading instanceof int exactInt) {
            System.out.println("Exact integer reading: " + exactInt);
        } else {
            System.out.println("Fractional reading: " + reading);
        }
    }
}
```

**Example 2: Switching Over Primitive Values and Types**
```java
// Compile & run with: --enable-preview
public class PrimitiveSwitch {
    static String classifyNumber(Object input) {
        return switch (input) {
            case int i when i == 0 -> "Zero";
            case int i -> "Integer: " + i;
            case double d -> "Double: " + d;
            case boolean b -> "Boolean flag: " + b;
            default -> "Other object";
        };
    }
}
```

---

## 2. Core Libraries & Concurrency

### 2.1 Scoped Values (JEP 506 — Final)
**Explanation:**  
Scoped Values provide a modern, lightweight alternative to `ThreadLocal` for sharing immutable data across methods in the same thread and with child virtual threads. Unlike `ThreadLocal`, a `ScopedValue` is bounded to a specific execution scope (`ScopedValue.where(...).run(...)`), automatically cleaned up when the scope exits, and requires no copying overhead when inherited by thousands of virtual threads.

**Example 1: Sharing Request Context Across Call Stacks**
```java
import java.lang.ScopedValue;

public class RequestContext {
    private static final ScopedValue<String> TRACE_ID = ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.where(TRACE_ID, "req-98765").run(() -> {
            handleOrder();
        });
    }

    static void handleOrder() {
        System.out.println("Processing order under trace: " + TRACE_ID.get());
    }
}
```

**Example 2: Inheriting Scoped Values in Child Virtual Threads**
```java
import java.lang.ScopedValue;
import java.util.concurrent.Executors;

public class VirtualThreadScope {
    private static final ScopedValue<String> TENANT = ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.where(TENANT, "acme-corp").run(() -> {
            try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
                executor.submit(() -> System.out.println("Task 1 tenant: " + TENANT.get()));
                executor.submit(() -> System.out.println("Task 2 tenant: " + TENANT.get()));
            }
        });
    }
}
```

---

### 2.2 Stable Values (JEP 502 — Preview)
**Explanation:**  
`StableValue` holds an immutable value that is initialized lazily at most once. Unlike a `final` field (which must be initialized eagerly in the constructor) or `volatile` lazy initialization (which prevents JIT constant-folding), a `StableValue` tells the JVM that once set, the value will never change—enabling full JIT constant-folding optimizations alongside deferred initialization.

**Example 1: Lazy Singleton / Service Initialization**
```java
// Compile & run with: --enable-preview
import java.lang.StableValue;

public class AppConfig {
    private final StableValue<String> apiEndpoint = StableValue.of();

    public String getEndpoint() {
        return apiEndpoint.orElseSet(() -> loadEndpointFromDisk());
    }

    private String loadEndpointFromDisk() {
        return "https://api.example.com/v2";
    }
}
```

**Example 2: Pre-configured Supplier with `StableValue.supplier`**
```java
// Compile & run with: --enable-preview
import java.lang.StableValue;
import java.util.function.Supplier;

public class HeavyResourceHolder {
    private static final Supplier<DatabasePool> POOL =
        StableValue.supplier(() -> new DatabasePool("jdbc:postgresql://localhost/app"));

    public static DatabasePool pool() {
        return POOL.get(); // Initialized once on first call, constant-folded thereafter
    }

    record DatabasePool(String url) {}
}
```

---

### 2.3 Structured Concurrency (JEP 505 — Fifth Preview)
**Explanation:**  
Structured Concurrency treats multiple concurrent subtasks forked within a `StructuredTaskScope` as a single unit of work. If one subtask fails or completes according to a configured `Joiner` policy, sibling subtasks are automatically cancelled, preventing thread leaks and simplifying error handling and observability.

**Example 1: Fail-Fast Aggregation (`Joiner.awaitAllSuccessfulOrThrow()`)**
```java
// Compile & run with: --enable-preview
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Joiner;

public class UserProfileService {
    record UserProfile(String user, int score) {}

    UserProfile fetchProfile(String userId) throws Exception {
        try (var scope = StructuredTaskScope.open(Joiner.awaitAllSuccessfulOrThrow())) {
            var userTask = scope.fork(() -> "User:" + userId);
            var scoreTask = scope.fork(() -> 95);

            scope.join(); // Cancels both if either throws an exception
            return new UserProfile(userTask.get(), scoreTask.get());
        }
    }
}
```

**Example 2: Racing Multiple Mirrors (`Joiner.anySuccessfulResultOrThrow()`)**
```java
// Compile & run with: --enable-preview
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Joiner;

public class FastestMirror {
    String fetchFromFastestRegion() throws Exception {
        try (var scope = StructuredTaskScope.open(Joiner.<String>anySuccessfulResultOrThrow())) {
            scope.fork(() -> queryRegion("us-east"));
            scope.fork(() -> queryRegion("eu-west"));
            scope.fork(() -> queryRegion("ap-south"));

            // Returns the first successful result and cancels slower tasks
            return scope.join();
        }
    }

    private String queryRegion(String region) {
        return "Payload from " + region;
    }
}
```

---

### 2.4 Vector API (JEP 508 — Tenth Incubator)
**Explanation:**  
The Vector API (`jdk.incubator.vector`) lets developers express data-parallel SIMD (Single Instruction, Multiple Data) computations in pure Java that reliably compile at runtime to optimal vector hardware instructions (such as AVX-512 on x64 or NEON/SVE on ARM).

**Example 1: Element-Wise Array Addition**
```java
// Compile & run with: --add-modules jdk.incubator.vector
import jdk.incubator.vector.*;

public class VectorAdd {
    static final VectorSpecies<Float> SPECIES = FloatVector.SPECIES_PREFERRED;

    public static void addArrays(float[] a, float[] b, float[] result) {
        int i = 0;
        int upperBound = SPECIES.loopBound(a.length);
        for (; i < upperBound; i += SPECIES.length()) {
            var va = FloatVector.fromArray(SPECIES, a, i);
            var vb = FloatVector.fromArray(SPECIES, b, i);
            va.add(vb).intoArray(result, i);
        }
        for (; i < a.length; i++) {
            result[i] = a[i] + b[i];
        }
    }
}
```

**Example 2: Vectorized Dot Product**
```java
// Compile & run with: --add-modules jdk.incubator.vector
import jdk.incubator.vector.*;

public class VectorDotProduct {
    static final VectorSpecies<Double> SPECIES = DoubleVector.SPECIES_PREFERRED;

    public static double dot(double[] a, double[] b) {
        var acc = DoubleVector.zero(SPECIES);
        int i = 0;
        int upperBound = SPECIES.loopBound(a.length);
        for (; i < upperBound; i += SPECIES.length()) {
            var va = DoubleVector.fromArray(SPECIES, a, i);
            var vb = DoubleVector.fromArray(SPECIES, b, i);
            acc = va.fma(vb, acc); // Fused multiply-add
        }
        double sum = acc.reduceLanes(VectorOperators.ADD);
        for (; i < a.length; i++) {
            sum += a[i] * b[i];
        }
        return sum;
    }
}
```

---

## 3. Security & Cryptography

### 3.1 Key Derivation Function (KDF) API (JEP 510 — Final)
**Explanation:**  
Java 25 introduces a standardized `javax.crypto.KDF` API for cryptographic key derivation algorithms such as HKDF (HMAC-based Key Derivation Function) and Argon2. KDFs derive cryptographically strong secret keys from initial keying material, salts, and contextual info, which is essential for modern protocols like TLS 1.3 and Hybrid Public Key Encryption (HPKE).

**Example 1: Deriving an AES Key with HKDF-SHA256**
```java
import javax.crypto.KDF;
import javax.crypto.SecretKey;
import javax.crypto.spec.HKDFParameterSpec;
import java.security.spec.AlgorithmParameterSpec;

public class HkdfKeyExample {
    public static SecretKey deriveAesKey(byte[] sharedSecret, byte[] salt, byte[] info) throws Exception {
        KDF hkdf = KDF.getInstance("HKDF-SHA256");
        AlgorithmParameterSpec params = HKDFParameterSpec.ofExtract()
            .addIKM(sharedSecret)
            .addSalt(salt)
            .thenExpand(info, 32); // 32 bytes = 256-bit AES key

        return hkdf.deriveKey("AES", params);
    }
}
```

**Example 2: Deriving Raw Key Material Bytes**
```java
import javax.crypto.KDF;
import javax.crypto.spec.HKDFParameterSpec;
import java.nio.charset.StandardCharsets;
import java.util.HexFormat;

public class HkdfBytesExample {
    public static void main(String[] args) throws Exception {
        KDF hkdf = KDF.getInstance("HKDF-SHA256");
        var params = HKDFParameterSpec.ofExtract()
            .addIKM("master-secret".getBytes(StandardCharsets.UTF_8))
            .addSalt("random-salt".getBytes(StandardCharsets.UTF_8))
            .thenExpand("session-token".getBytes(StandardCharsets.UTF_8), 16);

        byte[] derivedBytes = hkdf.deriveData(params);
        System.out.println("Derived Token: " + HexFormat.of().formatHex(derivedBytes));
    }
}
```

---

### 3.2 PEM Encodings of Cryptographic Objects (JEP 470 — Preview)
**Explanation:**  
Java 25 provides `PEMEncoder` and `PEMDecoder` in `java.security` to convert cryptographic keys, certificates, and CRLs directly to and from Base64-encoded Privacy-Enhanced Mail (PEM) strings without manual Base64 wrapping or third-party libraries.

**Example 1: Encoding a Public Key to PEM Text**
```java
// Compile & run with: --enable-preview
import java.security.KeyPairGenerator;
import java.security.PEMEncoder;

public class PemEncodeExample {
    public static void main(String[] args) throws Exception {
        var keyPair = KeyPairGenerator.getInstance("Ed25519").generateKeyPair();
        String pemPublicKey = PEMEncoder.of().encodeToString(keyPair.getPublic());
        System.out.println(pemPublicKey);
    }
}
```

**Example 2: Decoding a PEM String Back into a `PublicKey`**
```java
// Compile & run with: --enable-preview
import java.security.PEMDecoder;
import java.security.PublicKey;

public class PemDecodeExample {
    public static PublicKey loadPublicKey(String pemText) {
        return PEMDecoder.of().decode(pemText, PublicKey.class);
    }
}
```

---

## 4. Performance & Runtime Improvements (Project Leyden & GC)

### 4.1 Compact Object Headers (JEP 519 — Final)
**Explanation:**  
Promoted from experimental to a final product feature, Compact Object Headers shrink object header sizes on 64-bit JVMs from 128 bits (16 bytes) down to 64 bits (8 bytes). This reduces heap memory footprint by 10%–20% for object-dense workloads, improves CPU cache locality, and lowers garbage collection frequency.

**Example 1: Enabling Compact Object Headers on a Microservice**
```bash
java -XX:+UseCompactObjectHeaders -jar order-service.jar
```

**Example 2: Combining with G1GC and Memory Sizing**
```bash
java -XX:+UseG1GC -XX:+UseCompactObjectHeaders -Xms512m -Xmx512m -jar catalog-service.jar
```

---

### 4.2 Generational Shenandoah Garbage Collector (JEP 521 — Final)
**Explanation:**  
Shenandoah is an ultra-low-pause-time garbage collector. With JEP 521 finalized, Shenandoah now supports a generational mode that separates short-lived (young) objects from long-lived (old) objects, increasing throughput and lowering memory overhead under high allocation rates while preserving sub-millisecond pauses.

**Example 1: Running an Application with Generational Shenandoah**
```bash
java -XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational -jar trading-engine.jar
```

**Example 2: Enabling Generational Shenandoah with GC Logging**
```bash
java -XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational -Xlog:gc*:file=gc.log:time,uptime,level,tags -jar api-gateway.jar
```

---

### 4.3 Ahead-of-Time (AOT) Command-Line Ergonomics (JEP 514 — Final)
**Explanation:**  
Part of Project Leyden, JEP 514 simplifies creating an AOT cache to speed up application startup. Instead of running two separate commands (one to record a training configuration and another to assemble the cache), you can generate the AOT cache in a single command upon JVM exit.

**Example 1: Single-Step Training Run and Cache Creation**
```bash
# Runs the app, records loaded classes, and writes app.aot when the app exits
java -XX:AOTCacheOutput=app.aot -cp app.jar com.example.Main --smoke-test
```

**Example 2: Launching Production Using the Generated AOT Cache**
```bash
java -XX:AOTCache=app.aot -cp app.jar com.example.Main
```

---

### 4.4 Ahead-of-Time (AOT) Method Profiling (JEP 515 — Final)
**Explanation:**  
JEP 515 extends the AOT cache so it stores method execution profiles collected during training runs. When the application starts in production, the JIT compiler does not need to spend seconds interpreting code to gather profiling statistics—it can immediately compile hot methods to native machine code for faster warmup.

**Example 1: Recording Both Class Metadata and Method Profiles**
```bash
# Run realistic warmup traffic during training so method profiles are captured
java -XX:AOTCacheOutput=warmed-app.aot -jar web-service.jar
```

**Example 2: Starting with Instant JIT Warmup from AOT Profiles**
```bash
java -XX:AOTCache=warmed-app.aot -jar web-service.jar
```

---

## 5. Java Flight Recorder (JFR) & Observability

### 5.1 JFR Method Timing & Tracing (JEP 520 — Final)
**Explanation:**  
Developers can now measure exact execution durations and trace invocation stacks for specific methods directly through JFR—without modifying source code, adding bytecode agents, or restarting the application.

**Example 1: Timing All Methods in a Specific Class at Startup**
```bash
java -XX:StartFlightRecording:jdk.MethodTiming#filter=com.example.PaymentService,filename=timing.jfr -jar app.jar
```

**Example 2: Tracing a Specific Method via `jcmd` at Runtime**
```bash
jcmd <PID> JFR.start settings=profile jdk.MethodTrace#filter=com.example.DbRepository::executeQuery filename=trace.jfr
```

---

### 5.2 JFR Cooperative Sampling (JEP 518 — Final)
**Explanation:**  
JFR Cooperative Sampling improves the stability and accuracy of JFR stack sampling. Instead of pausing threads at arbitrary instruction points and walking unsafe stacks asynchronously, threads cooperatively record stack traces at safe points, eliminating crashes and reducing safepoint bias.

**Example 1: Continuous Low-Overhead Profiling in Production**
```bash
java -XX:StartFlightRecording:settings=profile,disk=true,maxage=1h,filename=prod.jfr -jar app.jar
```

**Example 2: Triggering an On-Demand 60-Second Recording via `jcmd`**
```bash
jcmd <PID> JFR.start name=cpu_check settings=profile duration=60s filename=snapshot.jfr
```

---

### 5.3 JFR CPU-Time Profiling (JEP 509 — Experimental, Linux)
**Explanation:**  
Traditional JFR execution sampling measures wall-clock time (which includes threads waiting on network I/O or locks). JEP 509 introduces an experimental `jdk.CPUTimeSample` event on Linux using POSIX CPU timers to accurately pinpoint methods consuming actual CPU cycles.

**Example 1: Enabling CPU-Time Sampling via Command Line**
```bash
java -XX:StartFlightRecording:jdk.CPUTimeSample#enabled=true,jdk.CPUTimeSample#throttle=10ms,filename=cpu.jfr -jar compute-job.jar
```

**Example 2: Inspecting Captured CPU-Time Events with the `jfr` CLI**
```bash
jfr print --events jdk.CPUTimeSample cpu.jfr
```

---

## 6. Platform Maintenance & Removals

### 6.1 Remove the 32-bit x86 Port (JEP 503 — Final)
**Explanation:**  
Java 25 completely removes source code and build support for the legacy 32-bit x86 architecture (which had already been deprecated for removal in Java 24). This streamlines OpenJDK maintenance and allows JVM engineers to focus on 64-bit architectures (`x64`, `AArch64`, `RISC-V`, etc.).

**Example 1: Checking Your Current JVM Architecture**
```bash
java -XshowSettings:properties -version 2>&1 | grep os.arch
# Expected output on modern systems: os.arch = amd64 or aarch64
```

**Example 2: Targeting 64-bit Base Images in Dockerfiles**
```dockerfile
# Always use a 64-bit base image for Java 25 deployments
FROM eclipse-temurin:25-jre-jammy
COPY target/app.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```
