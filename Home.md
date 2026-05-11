# Microsphere Resilience4j - API Documentation

Welcome to the **Microsphere Resilience4j** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.2-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j)

## Modules

### microsphere-resilience4j-commons

**`io.microsphere.resilience4j.bulkhead`**

- 📦 [BulkheadTemplate](io-microsphere-resilience4j-bulkhead-BulkheadTemplate) - Class - Since 1.0.0
- 📦 [ThreadPoolBulkheadTemplate](io-microsphere-resilience4j-bulkhead-ThreadPoolBulkheadTemplate) - Class - Since 1.0.0

**`io.microsphere.resilience4j.circuitbreaker`**

- 📦 [CircuitBreakerTemplate](io-microsphere-resilience4j-circuitbreaker-CircuitBreakerTemplate) - Class - Since 1.0.0

**`io.microsphere.resilience4j.common`**

- 🔌 [AdvancedResilience4jOperations](io-microsphere-resilience4j-common-AdvancedResilience4jOperations) - Interface - Since 1.0.0
- 📦 [CallbackChain](io-microsphere-resilience4j-common-CallbackChain) - Class - Since 1.0.0
- 📦 [ChainableResilience4jFacade](io-microsphere-resilience4j-common-ChainableResilience4jFacade) - Class - Since 1.0.0
- 🔌 [Resilience4jConstants](io-microsphere-resilience4j-common-Resilience4jConstants) - Interface - Since 1.0.0
- 📦 [Resilience4jContext](io-microsphere-resilience4j-common-Resilience4jContext) - Class - Since 1.0.0
- 🔌 [Resilience4jFacade](io-microsphere-resilience4j-common-Resilience4jFacade) - Interface - Since 1.0.0
- 🔢 [Resilience4jModule](io-microsphere-resilience4j-common-Resilience4jModule) - Enum - Since 1.0.0
- 🔌 [Resilience4jOperations](io-microsphere-resilience4j-common-Resilience4jOperations) - Interface - Since 1.0.0
- 📦 [Resilience4jTemplate](io-microsphere-resilience4j-common-Resilience4jTemplate) - Class - Since 1.0.0

**`io.microsphere.resilience4j.ratelimiter`**

- 📦 [RateLimiterTemplate](io-microsphere-resilience4j-ratelimiter-RateLimiterTemplate) - Class - Since 1.0.0

**`io.microsphere.resilience4j.retry`**

- 📦 [RetryTemplate](io-microsphere-resilience4j-retry-RetryTemplate) - Class - Since 1.0.0

**`io.microsphere.resilience4j.timelimiter`**

- 📦 [TimeLimiterTemplate](io-microsphere-resilience4j-timelimiter-TimeLimiterTemplate) - Class - Since 1.0.0

**`io.microsphere.resilience4j.util`**

- 📦 [Resilience4jUtils](io-microsphere-resilience4j-util-Resilience4jUtils) - Class - Since 1.0.0

### microsphere-resilience4j-spring

**`io.microsphere.resilience4j.spring`**

- 📦 [LazyResilience4jFacade](io-microsphere-resilience4j-spring-LazyResilience4jFacade) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.bulkhead.annotation`**

- 🏷️ [EnableBulkhead](io-microsphere-resilience4j-spring-bulkhead-annotation-EnableBulkhead) - Annotation
- 📦 [EnableBulkheadRegistrar](io-microsphere-resilience4j-spring-bulkhead-annotation-EnableBulkheadRegistrar) - Class - Since 1.0.0
- 🏷️ [EnableThreadPoolBulkhead](io-microsphere-resilience4j-spring-bulkhead-annotation-EnableThreadPoolBulkhead) - Annotation
- 📦 [EnableThreadPoolBulkheadRegistrar](io-microsphere-resilience4j-spring-bulkhead-annotation-EnableThreadPoolBulkheadRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.bulkhead.event`**

- 📦 [BulkheadApplicationEventPublisher](io-microsphere-resilience4j-spring-bulkhead-event-BulkheadApplicationEventPublisher) - Class - Since 1.0.0
- 📦 [BulkheadEventConsumerBeanRegistrar](io-microsphere-resilience4j-spring-bulkhead-event-BulkheadEventConsumerBeanRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.circuitbreaker.annotation`**

- 🏷️ [EnableCircuitBreaker](io-microsphere-resilience4j-spring-circuitbreaker-annotation-EnableCircuitBreaker) - Annotation - Since 1.0.0
- 📦 [EnableCircuitBreakerRegistrar](io-microsphere-resilience4j-spring-circuitbreaker-annotation-EnableCircuitBreakerRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.circuitbreaker.event`**

- 📦 [CircuitBreakerApplicationEventPublisher](io-microsphere-resilience4j-spring-circuitbreaker-event-CircuitBreakerApplicationEventPublisher) - Class - Since 1.0.0
- 📦 [CircuitBreakerEventConsumerBeanRegistrar](io-microsphere-resilience4j-spring-circuitbreaker-event-CircuitBreakerEventConsumerBeanRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.common`**

- 🔌 [Resilience4jPlugin](io-microsphere-resilience4j-spring-common-Resilience4jPlugin) - Interface - Since 1.0.0

**`io.microsphere.resilience4j.spring.common.annotation`**

- 🏷️ [EnableResilience4jExtension](io-microsphere-resilience4j-spring-common-annotation-EnableResilience4jExtension) - Annotation - Since 1.0.0
- 📦 [EnableResilience4jRegistrar](io-microsphere-resilience4j-spring-common-annotation-EnableResilience4jRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.common.event`**

- 📦 [EventConsumerMethodFilter](io-microsphere-resilience4j-spring-common-event-EventConsumerMethodFilter) - Class - Since 1.0.0
- 📦 [Resilience4jEventApplicationEventPublisher](io-microsphere-resilience4j-spring-common-event-Resilience4jEventApplicationEventPublisher) - Class - Since 1.0.0
- 📦 [Resilience4jEventConsumerBeanRegistrar](io-microsphere-resilience4j-spring-common-event-Resilience4jEventConsumerBeanRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.ratelimiter.annotation`**

- 🏷️ [EnableRateLimiter](io-microsphere-resilience4j-spring-ratelimiter-annotation-EnableRateLimiter) - Annotation - Since 1.0.0
- 📦 [EnableRateLimiterRegistrar](io-microsphere-resilience4j-spring-ratelimiter-annotation-EnableRateLimiterRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.ratelimiter.event`**

- 📦 [RateLimiterApplicationEventPublisher](io-microsphere-resilience4j-spring-ratelimiter-event-RateLimiterApplicationEventPublisher) - Class - Since 1.0.0
- 📦 [RateLimiterEventConsumerBeanRegistrar](io-microsphere-resilience4j-spring-ratelimiter-event-RateLimiterEventConsumerBeanRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.retry.annotation`**

- 🏷️ [EnableRetry](io-microsphere-resilience4j-spring-retry-annotation-EnableRetry) - Annotation - Since 1.0.0
- 📦 [EnableRetryRegistrar](io-microsphere-resilience4j-spring-retry-annotation-EnableRetryRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.retry.event`**

- 📦 [RetryApplicationEventPublisher](io-microsphere-resilience4j-spring-retry-event-RetryApplicationEventPublisher) - Class - Since 1.0.0
- 📦 [RetryEventConsumerBeanRegistrar](io-microsphere-resilience4j-spring-retry-event-RetryEventConsumerBeanRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.timelimiter.annotation`**

- 🏷️ [EnableTimeLimiter](io-microsphere-resilience4j-spring-timelimiter-annotation-EnableTimeLimiter) - Annotation - Since 1.0.0
- 📦 [EnableTimeLimiterRegistrar](io-microsphere-resilience4j-spring-timelimiter-annotation-EnableTimeLimiterRegistrar) - Class - Since 1.0.0

**`io.microsphere.resilience4j.spring.timelimiter.event`**

- 📦 [TimeLimiterApplicationEventPublisher](io-microsphere-resilience4j-spring-timelimiter-event-TimeLimiterApplicationEventPublisher) - Class - Since 1.0.0
- 📦 [TimeLimiterEventConsumerBeanRegistrar](io-microsphere-resilience4j-spring-timelimiter-event-TimeLimiterEventConsumerBeanRegistrar) - Class - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-resilience4j#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-resilience4j#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-resilience4j#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-resilience4j](https://github.com/microsphere-projects/microsphere-resilience4j). To update, trigger the `wiki-publish` workflow.*
