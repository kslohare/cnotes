## Common Application Properties

[https://docs.spring.io/spring-boot/appendix/application-properties/index.html](https://docs.spring.io/spring-boot/appendix/application-properties/index.html)

### heap dump

is a complete, point-in-time snapshot of the Java Virtual Machine (JVM) heap memory. It captures every live Java object, its primitive values, and the references pointing between them.

```text
Diagnosing Memory Leaks: If your memory usage keeps climbing and never goes down, a
 heap dump helps you pinpoint which objects are accumulating and 
 refusing to be garbage collected.Fixing OutOfMemoryError (OOM): When your application crashes because it runs out of memory, 
 analyzing a heap dump tells you exactly what caused the overflow.Optimizing Memory Footprint: It allows you to see if you are excessively 
 creating heavy objects, helping you optimize code and reduce infrastructure costs.
```

### Profiling Tool in IntelliJintel

[https://www.jetbrains.com/pages/idea/profiler/](https://www.jetbrains.com/pages/idea/profiler/)

Monitor and analyze your application’s performance right in IntelliJ IDEA.

Profile your application without leaving the IDE.

### savepoint

```text
In Java, a safepoint is a specific point during a program's execution where all application threads are paused in a known, consistent state. This allows the Java Virtual Machine (JVM) to safely perform critical internal maintenance tasks without data corruption or race conditions.When a Java profiler captures certain types of data, it relies on these safepoints to get an accurate snapshot of the JVM's state.
```