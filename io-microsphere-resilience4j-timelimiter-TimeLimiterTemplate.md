# TimeLimiterTemplate

**Type:** `Class` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.timelimiter` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/timelimiter/TimeLimiterTemplate.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/timelimiter/TimeLimiterTemplate.java)

## Overview

`Resilience4jTemplate` for `TimeLimiter`

### Declaration

```java
public class TimeLimiterTemplate extends Resilience4jTemplate<TimeLimiter, TimeLimiterConfig, TimeLimiterRegistry>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.3-SNAPSHOT`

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
    <artifactId>microsphere-resilience4j-commons</artifactId>
    <version>${microsphere-resilience4j.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-resilience4j-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-resilience4j#getting-started) guide.

### Import

```java
import io.microsphere.resilience4j.timelimiter.TimeLimiterTemplate;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createEntry` | Create the `TimeLimiter` |
| `isBeginSupported` |  |
| `isEndSupported` |  |
| `call` |  |
| `onSuccessEvent` | Register the `EventConsumer` for `TimeLimiterOnSuccessEvent`. |
| `onErrorEvent` | Register the `EventConsumer` for `TimeLimiterOnErrorEvent`. |
| `onTimeoutEvent` | Register the `EventConsumer` for `TimeLimiterOnTimeoutEvent`. |

### Method Details

#### `onSuccessEvent`

```java
public TimeLimiterTemplate onSuccessEvent(String entryName, EventConsumer<TimeLimiterOnSuccessEvent> eventConsumer)
```

Register the `EventConsumer` for `TimeLimiterOnSuccessEvent`.

#### `onErrorEvent`

```java
public TimeLimiterTemplate onErrorEvent(String entryName, EventConsumer<TimeLimiterOnErrorEvent> eventConsumer)
```

Register the `EventConsumer` for `TimeLimiterOnErrorEvent`.

#### `onTimeoutEvent`

```java
public TimeLimiterTemplate onTimeoutEvent(String entryName, EventConsumer<TimeLimiterOnTimeoutEvent> eventConsumer)
```

Register the `EventConsumer` for `TimeLimiterOnTimeoutEvent`.

## See Also

- `TimeLimiter`
- `TimeLimiterConfig`
- `TimeLimiterRegistry`
- `Resilience4jTemplate`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
