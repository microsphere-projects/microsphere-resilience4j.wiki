# CircuitBreakerTemplate

**Type:** `Class` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.circuitbreaker` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/circuitbreaker/CircuitBreakerTemplate.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/circuitbreaker/CircuitBreakerTemplate.java)

## Overview

`Resilience4jTemplate` for `CircuitBreaker`

### Declaration

```java
public class CircuitBreakerTemplate extends Resilience4jTemplate<CircuitBreaker, CircuitBreakerConfig, CircuitBreakerRegistry>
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
import io.microsphere.resilience4j.circuitbreaker.CircuitBreakerTemplate;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createEntry` | Create the `CircuitBreaker` |
| `call` |  |
| `onCallNotPermittedEvent` | Register the `EventConsumer` for `CircuitBreakerOnCallNotPermittedEvent`. |
| `onErrorEvent` | Register the `EventConsumer` for `CircuitBreakerOnErrorEvent`. |
| `onFailureRateExceededEvent` | Register the `EventConsumer` for `CircuitBreakerOnFailureRateExceededEvent`. |
| `onIgnoredErrorEvent` | Register the `EventConsumer` for `CircuitBreakerOnIgnoredErrorEvent`. |
| `onResetEvent` | Register the `EventConsumer` for `CircuitBreakerOnResetEvent`. |
| `onSlowCallRateExceededEvent` | Register the `EventConsumer` for `CircuitBreakerOnSlowCallRateExceededEvent`. |
| `onStateTransitionEvent` | Register the `EventConsumer` for `CircuitBreakerOnSlowCallRateExceededEvent`. |
| `onSuccessEvent` | Register the `EventConsumer` for `CircuitBreakerOnSuccessEvent`. |

### Method Details

#### `onCallNotPermittedEvent`

```java
public CircuitBreakerTemplate onCallNotPermittedEvent(String entryName, EventConsumer<CircuitBreakerOnCallNotPermittedEvent> eventConsumer)
```

Register the `EventConsumer` for `CircuitBreakerOnCallNotPermittedEvent`.

#### `onErrorEvent`

```java
public CircuitBreakerTemplate onErrorEvent(String entryName, EventConsumer<CircuitBreakerOnErrorEvent> eventConsumer)
```

Register the `EventConsumer` for `CircuitBreakerOnErrorEvent`.

#### `onFailureRateExceededEvent`

```java
public CircuitBreakerTemplate onFailureRateExceededEvent(String entryName, EventConsumer<CircuitBreakerOnFailureRateExceededEvent> eventConsumer)
```

Register the `EventConsumer` for `CircuitBreakerOnFailureRateExceededEvent`.

#### `onIgnoredErrorEvent`

```java
public CircuitBreakerTemplate onIgnoredErrorEvent(String entryName, EventConsumer<CircuitBreakerOnIgnoredErrorEvent> eventConsumer)
```

Register the `EventConsumer` for `CircuitBreakerOnIgnoredErrorEvent`.

#### `onResetEvent`

```java
public CircuitBreakerTemplate onResetEvent(String entryName, EventConsumer<CircuitBreakerOnResetEvent> eventConsumer)
```

Register the `EventConsumer` for `CircuitBreakerOnResetEvent`.

#### `onSlowCallRateExceededEvent`

```java
public CircuitBreakerTemplate onSlowCallRateExceededEvent(String entryName, EventConsumer<CircuitBreakerOnSlowCallRateExceededEvent> eventConsumer)
```

Register the `EventConsumer` for `CircuitBreakerOnSlowCallRateExceededEvent`.

#### `onStateTransitionEvent`

```java
public CircuitBreakerTemplate onStateTransitionEvent(String entryName, EventConsumer<CircuitBreakerOnStateTransitionEvent> eventConsumer)
```

Register the `EventConsumer` for `CircuitBreakerOnSlowCallRateExceededEvent`.

#### `onSuccessEvent`

```java
public CircuitBreakerTemplate onSuccessEvent(String entryName, EventConsumer<CircuitBreakerOnSuccessEvent> eventConsumer)
```

Register the `EventConsumer` for `CircuitBreakerOnSuccessEvent`.

## See Also

- `CircuitBreaker`
- `CircuitBreakerConfig`
- `CircuitBreakerRegistry`
- `Resilience4jTemplate`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
