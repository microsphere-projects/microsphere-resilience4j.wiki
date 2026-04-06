# ThreadPoolBulkheadTemplate

**Type:** `Class` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.bulkhead` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/bulkhead/ThreadPoolBulkheadTemplate.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/bulkhead/ThreadPoolBulkheadTemplate.java)

## Overview

`Resilience4jTemplate` for `ThreadPoolBulkhead`

### Declaration

```java
public class ThreadPoolBulkheadTemplate extends Resilience4jTemplate<ThreadPoolBulkhead, ThreadPoolBulkheadConfig, ThreadPoolBulkheadRegistry>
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
import io.microsphere.resilience4j.bulkhead.ThreadPoolBulkheadTemplate;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createEntry` | Create the `ThreadPoolBulkhead` |
| `isBeginSupported` |  |
| `isEndSupported` |  |
| `call` |  |
| `onCallPermittedEvent` | Register the `EventConsumer` of `BulkheadOnCallPermittedEvent`. |
| `onCallRejectedEvent` | Register the `EventConsumer` of `BulkheadOnCallRejectedEvent`. |
| `onCallFinishedEvent` | Register the `EventConsumer` of `BulkheadOnCallFinishedEvent`. |

### Method Details

#### `onCallPermittedEvent`

```java
public ThreadPoolBulkheadTemplate onCallPermittedEvent(String entryName, EventConsumer<BulkheadOnCallPermittedEvent> eventConsumer)
```

Register the `EventConsumer` of `BulkheadOnCallPermittedEvent`.

#### `onCallRejectedEvent`

```java
public ThreadPoolBulkheadTemplate onCallRejectedEvent(String entryName, EventConsumer<BulkheadOnCallRejectedEvent> eventConsumer)
```

Register the `EventConsumer` of `BulkheadOnCallRejectedEvent`.

#### `onCallFinishedEvent`

```java
public ThreadPoolBulkheadTemplate onCallFinishedEvent(String entryName, EventConsumer<BulkheadOnCallFinishedEvent> eventConsumer)
```

Register the `EventConsumer` of `BulkheadOnCallFinishedEvent`.

## See Also

- `ThreadPoolBulkhead`
- `ThreadPoolBulkheadConfig`
- `ThreadPoolBulkheadRegistry`
- `Resilience4jTemplate`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
