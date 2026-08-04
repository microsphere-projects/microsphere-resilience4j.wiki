# Resilience4jModule

**Type:** `Enum` | **Module:** `microsphere-resilience4j-commons` | **Package:** `io.microsphere.resilience4j.common` | **Since:** `1.0.0`

> **Source:** [`microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/Resilience4jModule.java`](https://github.com/microsphere-projects/microsphere-resilience4j/blob/main/microsphere-resilience4j-commons/src/main/java/io/microsphere/resilience4j/common/Resilience4jModule.java)

## Overview

The Resilience4j Module enumeration

### Declaration

```java
public enum Resilience4jModule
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
import io.microsphere.resilience4j.common.Resilience4jModule;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getName` | `Retry` module |
| `getEntryClass` | Get the class of Resilience4j's entry |
| `getConfigClass` | Get the class of Resilience4j's config |
| `getEventClass` | Get the class of Resilience4j's config properties |
| `getDefaultAspectOrder` | Get the class of Resilience4j's `Registry registry` |
| `valueOf` | Search the `Resilience4jModule` by the specified type |

### Method Details

#### `getName`

```java
public String getName()
```

`Retry` module
/
RETRY(RETRY_MODULE_NAME, Retry.class, RetryConfig.class, CommonRetryConfigurationProperties.class, RetryEvent.class, RetryRegistry.class, 0),

/**
`CircuitBreaker` module
/
CIRCUIT_BREAKER(CIRCUIT_BREAKER_MODULE_NAME, CircuitBreaker.class, CircuitBreakerConfig.class, CommonCircuitBreakerConfigurationProperties.class, CircuitBreakerEvent.class, CircuitBreakerRegistry.class, 1),

/**
`RateLimiter` Module
/
RATE_LIMITER(RATE_LIMITER_MODULE_NAME, RateLimiter.class, RateLimiterConfig.class, CommonRateLimiterConfigurationProperties.class, RateLimiterEvent.class, RateLimiterRegistry.class, 2),

/**
`TimeLimiter` module
/
TIME_LIMITER(TIME_LIMITER_MODULE_NAME, TimeLimiter.class, TimeLimiterConfig.class, CommonTimeLimiterConfigurationProperties.class, TimeLimiterEvent.class, TimeLimiterRegistry.class, 3),

/**
`Bulkhead` module
/
BULKHEAD(BULKHEAD_MODULE_NAME, Bulkhead.class, BulkheadConfig.class, CommonBulkheadConfigurationProperties.class, BulkheadEvent.class, BulkheadRegistry.class, 4),

/**
`ThreadPoolBulkhead` module
/
THREAD_POOL_BULKHEAD(THREAD_POOL_BULKHEAD_MODULE_NAME, ThreadPoolBulkhead.class, ThreadPoolBulkheadConfig.class, CommonThreadPoolBulkheadConfigurationProperties.class, BulkheadEvent.class, ThreadPoolBulkheadRegistry.class, 4);

private final String name;

private final Class entryClass;

private final Class configClass;

private final Class configurationPropertiesClass;

private final Class eventClass;

private final Class registryClass;

/**

#### `getDefaultAspectOrder`

```java
public int getDefaultAspectOrder()
```

Get the class of Resilience4j's `Registry registry`

#### `valueOf`

```java
public static Resilience4jModule valueOf(Class<?> type)
```

Search the `Resilience4jModule` by the specified type

---

*This documentation was auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j).*
