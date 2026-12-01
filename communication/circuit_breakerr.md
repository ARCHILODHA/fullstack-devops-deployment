# Circuit Breaker Pattern

## 1. Introduction

The Circuit Breaker Pattern is a design pattern used in distributed systems and microservices architecture to prevent repeated failures when communicating with an unavailable service.

It temporarily stops requests to a failing service and allows the system to recover.

It helps prevent cascading failures across multiple services.

## 2. Why Circuit Breaker Is Needed

Consider an e-commerce application containing:

- User Service
- Order Service
- Payment Service

Suppose the Payment Service becomes unavailable.

If the Order Service continues sending requests repeatedly, it may consume resources while waiting for responses.

This can cause:

- Increased response time.
- Resource exhaustion.
- Thread blocking.
- Cascading failures.

The Circuit Breaker Pattern helps prevent these problems.

## 3. Three States of Circuit Breaker

### A. Closed State

- Requests are allowed to pass through.
- The system monitors failures.
- If failures exceed a configured threshold, the circuit opens.

### B. Open State

- Requests are blocked immediately.
- The failing service is not called.
- A fallback response may be returned.
- After a configured waiting period, the circuit moves to the half-open state.

### C. Half-Open State

- A limited number of test requests are allowed.
- If requests succeed, the circuit closes.
- If requests fail, the circuit opens again.

## 4. Working Process

1. A client sends a request to a service.
2. The circuit breaker monitors the request.
3. If requests succeed, the circuit remains closed.
4. If failures exceed the configured threshold, the circuit opens.
5. Further requests are rejected or handled through fallback logic.
6. After a waiting period, the circuit enters half-open state.
7. Test requests determine whether the service has recovered.

## 5. Benefits

- Prevents cascading failures.
- Improves system stability.
- Reduces unnecessary network requests.
- Allows failing services time to recover.
- Improves fault tolerance.
- Supports fallback mechanisms.

## 6. Disadvantages

- Requires proper threshold configuration.
- Adds implementation complexity.
- Incorrect configuration may block healthy services.
- Monitoring is necessary.

## 7. Popular Tools and Libraries

- Resilience4j
- Netflix Hystrix (legacy)
- Spring Cloud Circuit Breaker
- Polly (.NET)

## 8. Real-World Example

Suppose a payment service normally responds within 200 milliseconds.

Suddenly, it starts failing repeatedly.

The circuit breaker detects the failures and opens the circuit.

Instead of continuously calling the payment service, the application returns a message such as:

"Payment service is temporarily unavailable. Please try again later."

After some time, the circuit breaker allows test requests.

If the payment service recovers, normal communication resumes.

## 9. Best Practices

- Configure appropriate failure thresholds.
- Set reasonable timeout values.
- Implement fallback mechanisms.
- Monitor circuit breaker states.
- Avoid retrying requests indefinitely.
- Combine circuit breakers with timeouts and retry policies.

## 10. Conclusion

The Circuit Breaker Pattern is an important fault-tolerance technique in distributed systems.

It prevents repeated calls to failing services, reduces cascading failures, and improves overall system reliability.
