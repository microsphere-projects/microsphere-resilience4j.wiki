# Resilience4jTemplate

**Type:** `Class` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.common` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/Resilience4jTemplate.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/Resilience4jTemplate.java)

## Overview

The abstract template class for `AdvancedResilience4jOperations Resilience4j operations`.

### Declaration

```java
public abstract class Resilience4jTemplate<E, C, R extends Registry<E, C>> implements AdvancedResilience4jOperations<E, C, R>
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
import io.microsphere.resilience4j.common.Resilience4jTemplate;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getRegistry` | Local Cache using `HashMap` with better performance, |
| `getModule` | Get the `Resilience4jModule Resilience4j's module` |
| `getDefaultConfig` | Get the default `C configuration` |
| `getEntryClass` | Get the class of Resilience4j's entry |
| `getConfigClass` | Get the class of Resilience4j's configuration |
| `getLogger` |  |
| `getEntry` | Initialize the local entries cache |
| `getConfiguration` | Default, an instance of `HashMap` will be created as a local cache to enhance better performance , |
| `begin` |  |
| `end` |  |
| `destroy` | Register the `EventConsumer` of `EntryAddedEvent` |

### Method Details

#### `getRegistry`

```java
public final R getRegistry()
```

Local Cache using `HashMap` with better performance,
it's no thread-safe and can be thread-safe if and only if it's initialized by
`#initLocalEntriesCache(String)` at the initialization phase.
/
protected final Map localEntriesCache;

private int priority;

public Resilience4jTemplate(R registry) {
this(registry, true);
}

public Resilience4jTemplate(R registry, boolean localEntriesCached) {
assertNotNull(registry, "The registry must not be null");
this.registry = registry;
this.module = valueOf(registry.getClass());
this.registryEventProcessor = getEventProcessor(registry);
this.localEntriesCache = localEntriesCached ? createLocalEntriesCache() : null;
this.priority = this.module.getDefaultAspectOrder();
logger.trace("Resilience4jTemplate was created : {}", this);
}

/**
Get the Resilience4j Registry

#### `getModule`

```java
public final Resilience4jModule getModule()
```

Get the `Resilience4jModule Resilience4j's module`

#### `getConfiguration`

```java
public final C getConfiguration(String configName)
```

Default, an instance of `HashMap` will be created as a local cache to enhance better performance ,
it's no thread-safe and can be thread-safe if and only if it's initialized by
`#initLocalEntriesCache(String)` at the initialization phase.

#### `destroy`

```java
public void destroy()
```

Register the `EventConsumer` of `EntryAddedEvent`

## See Also

- `Resilience4jModule`
- `Resilience4jContext`
- `Registry`
- `RegistryEventConsumer`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
