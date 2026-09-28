# LazyResilience4jFacade

**Type:** `Class` | **Module:** `microsphere-resilience4j-spring` | **Package:** `io.microsphere.resilience4j.spring` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-spring/src/main/java/io/microsphere/resilience4j/spring/LazyResilience4jFacade.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-spring/src/main/java/io/microsphere/resilience4j/spring/LazyResilience4jFacade.java)

## Overview

Delegating `Resilience4jFacade` based on the lazy-initialized `Registry` beans

### Declaration

```java
public class LazyResilience4jFacade implements Resilience4jFacade, ApplicationListener<ContextRefreshedEvent>, DelegatingWrapper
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
    <artifactId>microsphere-resilience4j-spring</artifactId>
    <version>${microsphere-resilience4j.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-resilience4j-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-resilience4j#getting-started) guide.

### Import

```java
import io.microsphere.resilience4j.spring.LazyResilience4jFacade;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `execute` |  |
| `execute` |  |
| `call` |  |
| `call` |  |
| `call` |  |
| `call` |  |
| `isBeginSupported` |  |
| `begin` |  |
| `isEndSupported` |  |
| `end` |  |
| `onApplicationEvent` |  |
| `setModules` |  |
| `getModules` |  |
| `getDelegate` |  |

## See Also

- `Resilience4jFacade`
- `Registry`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
