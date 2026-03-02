# Circuit Breaker Utility

A resilience pattern implementation for Node.js services.

This package provides a lightweight, self-contained `CircuitBreaker` class that helps you build resilient API clients and microservices by preventing cascading failures and giving downstream systems time to recover.

---

## Installation

```bash
npm install circuit-breaker-util
```

---

## Key Concepts

### Circuit states (`CircuitState`)
The circuit breaker has three possible states:

- `CLOSED` — normal operation; calls are executed.
- `OPEN` — calls are short-circuited and will throw immediately.
- `HALF_OPEN` — the circuit has timed out and is testing if the downstream system has recovered.

---

## API Reference

The implementation lives in `circuitBreaker.ts` and exports the following public APIs:

### `CircuitBreakerOptions`
Configuration options for the circuit breaker.

| Option | Type | Description |
|--------|------|-------------|
| `failureThreshold` | `number` | Number of consecutive failures required to open the circuit. |
| `recoveryTimeMs` | `number` | Time in milliseconds to wait while the circuit is `OPEN` before moving to `HALF_OPEN`. |
| `successThreshold` | `number` | Number of consecutive successes during `HALF_OPEN` required to close the circuit again. |

### `CircuitBreaker`
A class that wraps a function call and tracks success/failure state.

#### `new CircuitBreaker(options: CircuitBreakerOptions)`
Creates a new circuit breaker instance.

#### `call<T>(fn: () => T): T`
Executes the provided function through the circuit breaker.

- If the circuit is `CLOSED`, the function runs normally.
- If the circuit is `OPEN` and the `recoveryTimeMs` has not elapsed, this method throws an error.
- If the circuit is `OPEN` and the `recoveryTimeMs` has elapsed, the circuit transitions to `HALF_OPEN` and the function is attempted again.

Throws the original error from `fn` on failure.

#### `reset(): void`
Resets the circuit breaker to its initial `CLOSED` state and resets all internal counters.

---

## Example Usage

```ts
import { CircuitBreaker, CircuitBreakerOptions } from "./circuitBreaker";

const options: CircuitBreakerOptions = {
  failureThreshold: 3,
  recoveryTimeMs: 5000,
  successThreshold: 2,
};

const breaker = new CircuitBreaker(options);

// Wrap a potentially unreliable operation
function callExternalService() {
  // ...whatever might throw
}

try {
  const result = breaker.call(() => callExternalService());
  console.log("Success", result);
} catch (err) {
  console.error("Circuit breaker prevented execution or operation failed", err);
}

// Manually reset if you want to clear the breaker state early
breaker.reset();
```

---

## Notes

- The implementation is synchronous and designed for synchronous functions. If you need async support, wrap async calls so they throw synchronously (e.g., `await` before passing into `call`).
- This package is intentionally minimal and does not include metrics, logging, or distributed tracing.

