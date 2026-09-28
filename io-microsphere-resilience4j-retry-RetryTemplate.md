# RetryTemplate

**Type:** `Class` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.retry` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/retry/RetryTemplate.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/retry/RetryTemplate.java)

## Overview

`Resilience4jTemplate` for `Retry`

### Declaration

```java
public class RetryTemplate extends Resilience4jTemplate<Retry, RetryConfig, RetryRegistry>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.5-SNAPSHOT`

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
import io.microsphere.resilience4j.retry.RetryTemplate;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createEntry` |  |
| `call` |  |
| `isBeginSupported` |  |
| `isEndSupported` |  |
| `onErrorEvent` | Register the `EventConsumer` for `RetryOnErrorEvent`. |
| `onIgnoredErrorEvent` | Register the `EventConsumer` for `RetryOnIgnoredErrorEvent`. |
| `onRetryEvent` | Register the `EventConsumer` for `RetryOnRetryEvent`. |
| `onSuccessEvent` | Register the `EventConsumer` for `RetryOnSuccessEvent`. |

### Method Details

#### `onErrorEvent`

```java
public RetryTemplate onErrorEvent(String entryName, EventConsumer<RetryOnErrorEvent> eventConsumer)
```

Register the `EventConsumer` for `RetryOnErrorEvent`.

#### `onIgnoredErrorEvent`

```java
public RetryTemplate onIgnoredErrorEvent(String entryName, EventConsumer<RetryOnIgnoredErrorEvent> eventConsumer)
```

Register the `EventConsumer` for `RetryOnIgnoredErrorEvent`.

#### `onRetryEvent`

```java
public RetryTemplate onRetryEvent(String entryName, EventConsumer<RetryOnRetryEvent> eventConsumer)
```

Register the `EventConsumer` for `RetryOnRetryEvent`.

#### `onSuccessEvent`

```java
public RetryTemplate onSuccessEvent(String entryName, EventConsumer<RetryOnSuccessEvent> eventConsumer)
```

Register the `EventConsumer` for `RetryOnSuccessEvent`.

## See Also

- `Retry`
- `RetryConfig`
- `RetryRegistry`
- `Resilience4jTemplate`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
