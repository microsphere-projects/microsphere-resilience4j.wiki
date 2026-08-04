# ChainableResilience4jFacade

**Type:** `Class` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.common` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/ChainableResilience4jFacade.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/ChainableResilience4jFacade.java)

## Overview

`Resilience4jFacade` implementation delegates to the instances of `Resilience4jOperations`.

### Declaration

```java
public class ChainableResilience4jFacade implements Resilience4jFacade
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
import io.microsphere.resilience4j.common.ChainableResilience4jFacade;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `call` |  |
| `begin` |  |
| `end` |  |
| `getTemplates` | Get the delegates |
| `getSize` | Get the size of delegates |
| `destroy` | Destroy all the delegates |

## See Also

- `Resilience4jFacade`
- `Resilience4jOperations`
- `Resilience4jTemplate`
- `Resilience4jModule`
- `Registry`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
