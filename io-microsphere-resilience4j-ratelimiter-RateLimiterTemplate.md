# RateLimiterTemplate

**Type:** `Class` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.ratelimiter` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/ratelimiter/RateLimiterTemplate.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/ratelimiter/RateLimiterTemplate.java)

## Overview

`Resilience4jTemplate` for `RateLimiter`

### Declaration

```java
public class RateLimiterTemplate extends Resilience4jTemplate<RateLimiter, RateLimiterConfig, RateLimiterRegistry>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.0-SNAPSHOT`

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
import io.microsphere.resilience4j.ratelimiter.RateLimiterTemplate;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createEntry` |  |
| `call` |  |
| `doBegin` |  |
| `onSuccessEvent` | Register the `EventConsumer` of `RateLimiterOnSuccessEvent`. |
| `onFailureEvent` | Register the `EventConsumer` of `RateLimiterOnFailureEvent`. |
| `onDrainedEvent` | Register the `EventConsumer` of `RateLimiterOnDrainedEvent`. |

### Method Details

#### `onSuccessEvent`

```java
public RateLimiterTemplate onSuccessEvent(String entryName, EventConsumer<RateLimiterOnSuccessEvent> eventConsumer)
```

Register the `EventConsumer` of `RateLimiterOnSuccessEvent`.

#### `onFailureEvent`

```java
public RateLimiterTemplate onFailureEvent(String entryName, EventConsumer<RateLimiterOnFailureEvent> eventConsumer)
```

Register the `EventConsumer` of `RateLimiterOnFailureEvent`.

#### `onDrainedEvent`

```java
public RateLimiterTemplate onDrainedEvent(String entryName, EventConsumer<RateLimiterOnDrainedEvent> eventConsumer)
```

Register the `EventConsumer` of `RateLimiterOnDrainedEvent`.

## See Also

- `RateLimiter`
- `RateLimiterConfig`
- `RateLimiterRegistry`
- `Resilience4jTemplate`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
