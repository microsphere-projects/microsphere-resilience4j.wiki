# EventConsumerMethodFilter

**Type:** `Class` | **Module:** `microsphere-resilience4j-spring` | **Package:** `io.microsphere.resilience4j.spring.common.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-spring/src/main/java/io/microsphere/resilience4j/spring/common/event/EventConsumerMethodFilter.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-spring/src/main/java/io/microsphere/resilience4j/spring/common/event/EventConsumerMethodFilter.java)

## Overview

The `MethodFilter` for The `EventPublisher`s' `EventConsumer`

### Declaration

```java
public class EventConsumerMethodFilter implements MethodFilter
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.2-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-resilience4j-spring</artifactId>
    <version>${microsphere-resilience4j.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-resilience4j-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-resilience4j#getting-started) guide.

### Import

```java
import io.microsphere.resilience4j.spring.common.event.EventConsumerMethodFilter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `matches` |  |

## See Also

- `MethodFilter`
- `EventConsumer`
- `EventPublisher`
- `Bulkhead.EventPublisher`
- `CircuitBreaker.EventPublisher`
- `RateLimiter.EventPublisher`
- `Registry.EventPublisher`
- `Retry.EventPublisher`
- `TimeLimiter.EventPublisher`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
