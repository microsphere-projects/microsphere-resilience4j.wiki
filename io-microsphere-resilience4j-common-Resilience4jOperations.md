# Resilience4jOperations

**Type:** `Interface` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.common` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/Resilience4jOperations.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/Resilience4jOperations.java)

## Overview

The common operations for the single `Resilience4jModule Resilience4j module`:

    - One-Time Operations :
     
         - execution with result : `#call(String, ThrowableSupplier)` or `#execute(String, Supplier)`
         - execution without result : `#call(String, ThrowableAction)` or `#execute(String, Runnable)`
     
    
    - Two-Phase Operations :
       - `#begin(String) the first phase` if `#isBeginSupported() supported`
       - `#end(Resilience4jContext) the second phase` if `#isEndSupported() supported`

### Declaration

```java
public interface Resilience4jOperations<E>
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
import io.microsphere.resilience4j.common.Resilience4jOperations;
```

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
