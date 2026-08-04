# Resilience4jContext

**Type:** `Class` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.common` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/Resilience4jContext.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/Resilience4jContext.java)

## Overview

The context of Resilience4j

### Declaration

```java
public class Resilience4jContext<E>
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
import io.microsphere.resilience4j.common.Resilience4jContext;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getEntryName` | The name of Resilience4j's entry. |
| `getEntry` | Get the Resilience4j's entry, e.g., `CircuitBreaker` |
| `setStartTime` | Set the start time of the execution. |
| `getStartTime` | Get the start time of the execution. |
| `setResult` | Set the result of the execution. |
| `getResult` | Set the result of the execution. |
| `setFailure` | Set the failure of the execution. |
| `getFailure` | Set the failure of the execution. |
| `setAttribute` | Set the attribute name and value. |
| `hasAttribute` | Check whether the attribute exists by name. |
| `getAttribute` | Get the attribute value by name. |
| `getAttribute` | Get the attribute value by name. |
| `removeAttribute` | Remove the attribute by name. |
| `removeAttributes` | Remove all attributes. |
| `withinContext` | Get the attributes. |
| `getContext` | Get the current `Resilience4jContext` |
| `setContext` | Set the current `Resilience4jContext` |
| `removeContext` | Remove and return the current `Resilience4jContext` |
| `doInContext` | Do something in the current `Resilience4jContext` |
| `doInContext` | Do something in the current `Resilience4jContext` |

### Method Details

#### `getEntryName`

```java
public String getEntryName()
```

The name of Resilience4j's entry.
/
private final String entryName;

/**
The Resilience4j's entry, e.g., `CircuitBreaker`.
/

#### `getEntry`

```java
public E getEntry()
```

Get the Resilience4j's entry, e.g., `CircuitBreaker`

#### `removeContext`

```java
public static Resilience4jContext removeContext()
```

Remove and return the current `Resilience4jContext`

#### `doInContext`

```java
public static void doInContext(@Nonnull Consumer<Resilience4jContext> contextConsumer)
```

Do something in the current `Resilience4jContext`

#### `doInContext`

```java
public static void doInContext(@Nonnull Consumer<Resilience4jContext> contextConsumer, boolean forRemoval)
```

Do something in the current `Resilience4jContext`

## See Also

- `Resilience4jModule`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
