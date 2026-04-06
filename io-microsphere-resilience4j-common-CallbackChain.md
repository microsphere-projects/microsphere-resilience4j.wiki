# CallbackChain

**Type:** `Class` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.common` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/CallbackChain.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/CallbackChain.java)

## Overview

Resilience4j `ThrowableSupplier callback` Chain

### Declaration

```java
class CallbackChain<T> implements ThrowableSupplier<T>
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
import io.microsphere.resilience4j.common.CallbackChain;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `get` |  |

## See Also

- `ThrowableSupplier`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
