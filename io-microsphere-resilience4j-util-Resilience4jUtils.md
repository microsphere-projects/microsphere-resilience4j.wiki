# Resilience4jUtils

**Type:** `Class` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/util/Resilience4jUtils.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/util/Resilience4jUtils.java)

## Overview

The utility class for Resilience4j

### Declaration

```java
public abstract class Resilience4jUtils implements Utils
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
import io.microsphere.resilience4j.util.Resilience4jUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createTemplates` | The resource-path for default templates |

### Method Details

#### `createTemplates`

```java
public static List<Resilience4jTemplate> createTemplates(Collection<Registry> registries)
```

The resource-path for default templates
/
private static final String DEFAULT_TEMPLATES_RESOURCE_PATH = "META-INF/default/templates.properties";

private static final Map getEntryMethodsCache;

private static final Map> defaultTemplates = loadDefaultTemplates();

static {
Resilience4jModule[] modules = values();
Map methodsCache = newFixedHashMap(modules.length);
for (Resilience4jModule module : modules) {
initGetEntryMethodsCache(module, methodsCache);
}
getEntryMethodsCache = unmodifiableMap(methodsCache);
}

private static void initGetEntryMethodsCache(Resilience4jModule module, Map methodsCache) {
Class entryClass = module.getEntryClass();
Class configClass = module.getConfigClass();
Class registryClass = module.getRegistryClass();
String methodName = decapitalize(entryClass.getSimpleName());
Method method = findMethod(registryClass, methodName, String.class, configClass);
methodsCache.put(module, method);
}

public static  E getEntry(Registry registry, String name) {
return getEntry(registry, name, registry.getDefaultConfig());
}

public static  E getEntry(Registry registry, String name, C configuration) {
Resilience4jModule module = valueOf(registry.getClass());
Method method = getEntryMethodsCache.get(module);
try {
return invokeMethod(registry, method, name, configuration);
} catch (Throwable e) {
throw new IllegalArgumentException(e);
}
}

public static  EventProcessor getEventProcessor(E entry) {
if (entry instanceof CircuitBreaker) {
return getEventProcessor((CircuitBreaker) entry);
} else if (entry instanceof Bulkhead) {
return getEventProcessor((Bulkhead) entry);
} else if (entry instanceof ThreadPoolBulkhead) {
return getEventProcessor((ThreadPoolBulkhead) entry);
} else if (entry instanceof RateLimiter) {
return getEventProcessor((RateLimiter) entry);
} else if (entry instanceof TimeLimiter) {
return getEventProcessor((TimeLimiter) entry);
} else if (entry instanceof Retry) {
return getEventProcessor((Retry) entry);
}
String errorMessage = format("The entry only supports these modules :  {}", Arrays.toString(values()));
throw new UnsupportedOperationException(errorMessage);
}

public static  EventProcessor getEventProcessor(Retry retry) {
return asEventProcessor(retry.getEventPublisher());
}

public static  EventProcessor getEventProcessor(TimeLimiter timeLimiter) {
return asEventProcessor(timeLimiter.getEventPublisher());
}

public static  EventProcessor getEventProcessor(RateLimiter rateLimiter) {
return asEventProcessor(rateLimiter.getEventPublisher());
}

public static  EventProcessor getEventProcessor(Bulkhead bulkhead) {
return asEventProcessor(bulkhead.getEventPublisher());
}

public static  EventProcessor getEventProcessor(ThreadPoolBulkhead threadPoolBulkhead) {
return asEventProcessor(threadPoolBulkhead.getEventPublisher());
}

public static  EventProcessor getEventProcessor(CircuitBreaker circuitBreaker) {
return asEventProcessor(circuitBreaker.getEventPublisher());
}

public static  EventProcessor getEventProcessor(Registry registry) {
Registry.EventPublisher eventPublisher = registry.getEventPublisher();
return asEventProcessor(eventPublisher);
}

static EventProcessor asEventProcessor(EventPublisher eventPublisher) {
if (eventPublisher instanceof EventProcessor) {
return (EventProcessor) eventPublisher;
}
String errorMessage = format("The eventPublisher should be an instance of EventProcessor, actual : {}", eventPublisher);
throw new IllegalArgumentException(errorMessage);
}

/**
Create an instance of `Resilience4jTemplate` from the specified `Registry`

## See Also

- `BaseUtils`

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
