# EnableThreadPoolBulkhead

**Type:** `Annotation` | **Module:** `microsphere-resilience4j-spring` | **Package:** `io.microsphere.resilience4j.spring.bulkhead.annotation`

> **Source:** [`microsphere-resilience4j-spring/src/main/java/io/microsphere/resilience4j/spring/bulkhead/annotation/EnableThreadPoolBulkhead.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-spring/src/main/java/io/microsphere/resilience4j/spring/bulkhead/annotation/EnableThreadPoolBulkhead.java)

## Overview

`EnableThreadPoolBulkhead` is a annotation in the `io.microsphere.resilience4j.spring.bulkhead.annotation` package of the `microsphere-resilience4j-spring` module.

### Declaration

```java
public @interface EnableThreadPoolBulkhead
```

## Version Information

- **Introduced in:** `0.2.3-SNAPSHOT` (current)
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
    <artifactId>microsphere-resilience4j-spring</artifactId>
    <version>${microsphere-resilience4j.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-resilience4j-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-resilience4j#getting-started) guide.

### Import

```java
import io.microsphere.resilience4j.spring.bulkhead.annotation.EnableThreadPoolBulkhead;
```

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
