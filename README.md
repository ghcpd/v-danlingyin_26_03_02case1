# Circuit Breaker Utility

A resilience pattern implementation for Node.js services.

## Install

```bash
npm install circuit-breaker-util
```

## Overview

The Circuit Breaker is a design pattern used to prevent cascading failures in distributed systems. It monitors function calls and manages three distinct states:

- **CLOSED**: Normal operation — requests pass through
- **OPEN**: Failure detected — requests are rejected immediately
- **HALF_OPEN**: Recovery test — requests are allowed to test if the service recovered

## API Reference

### Type: `CircuitState`

```typescript
type CircuitState = "CLOSED" | "OPEN" | "HALF_OPEN";
```

Represents the current operational state of the circuit breaker. The circuit transitions between these states based on failure and success patterns.

### Interface: `CircuitBreakerOptions`

Configuration object passed to the CircuitBreaker constructor.

```typescript
interface CircuitBreakerOptions {
  failureThreshold: number;      // Number of consecutive failures before opening the circuit
  recoveryTimeMs: number;        // Time in milliseconds to wait before attempting recovery
  successThreshold: number;      // Number of consecutive successes needed to close circuit during HALF_OPEN
}
```

**Properties:**

- **`failureThreshold`** — The number of consecutive failures required to transition from CLOSED to OPEN state. Example: `5` means the circuit opens after 5 failed calls.

- **`recoveryTimeMs`** — The duration in milliseconds the circuit remains in the OPEN state before transitioning to HALF_OPEN. Example: `30000` means wait 30 seconds before testing recovery.

- **`successThreshold`** — The number of consecutive successful calls required during HALF_OPEN state to return to CLOSED. Example: `2` means 2 successful calls restore normal operation.

### Class: `CircuitBreaker`

Main implementation of the circuit breaker pattern.

```typescript
class CircuitBreaker {
  constructor(options: CircuitBreakerOptions)
}
```

**Constructor Parameters:**

- **`options`** — A `CircuitBreakerOptions` object defining the behavior thresholds and recovery timing.

#### Method: `getState()`

```typescript
getState(): CircuitState
```

Returns the current state of the circuit breaker (CLOSED, OPEN, or HALF_OPEN). Use this to monitor circuit status.

**Returns:** The current `CircuitState`.

#### Method: `call<T>()`

```typescript
call<T>(fn: () => T): T
```

Executes the provided function through the circuit breaker. Monitors success/failure and manages state transitions.

**Type Parameters:**

- **`T`** — The return type of the function being executed.

**Parameters:**

- **`fn`** — A function to execute. If it throws an error, the circuit records a failure.

**Returns:** The result of executing `fn()`.

**Throws:** 
- `Error("Circuit is OPEN")` if the circuit is in OPEN state and recovery time has not elapsed.
- Any error thrown by the function `fn()` (after recording the failure).

**Example:**

```typescript
const breaker = new CircuitBreaker({
  failureThreshold: 5,
  recoveryTimeMs: 30000,
  successThreshold: 2
});

try {
  const result = breaker.call(() => {
    return fetchDataFromAPI();
  });
  console.log("Success:", result);
} catch (error) {
  console.error("Call failed:", error.message);
}
```

#### Method: `reset()`

```typescript
reset(): void
```

Manually resets the circuit breaker to its initial CLOSED state. Clears all failure/success counters and the last failure timestamp. Useful for testing or emergency recovery scenarios.

**Example:**

```typescript
breaker.reset();
console.log(breaker.getState()); // "CLOSED"
```

## Usage Example

```typescript
import { CircuitBreaker, CircuitBreakerOptions } from './circuitBreaker';

// Configure the circuit breaker
const options: CircuitBreakerOptions = {
  failureThreshold: 3,     // Open after 3 failures
  recoveryTimeMs: 5000,    // Try recovery after 5 seconds
  successThreshold: 2      // Need 2 successes to close
};

const breaker = new CircuitBreaker(options);

// Simulate an unreliable service
function unstableService(): string {
  if (Math.random() > 0.7) {
    throw new Error("Service degraded");
  }
  return "Success";
}

// Use the circuit breaker
for (let i = 0; i < 10; i++) {
  try {
    const result = breaker.call(() => unstableService());
    console.log(`[${i}] ${result}`);
  } catch (error) {
    console.log(`[${i}] Failed: ${error.message}`);
  }
  console.log(`State: ${breaker.getState()}`);
}

// Manual reset if needed
breaker.reset();
```

## Implementation Details

The circuit breaker in `circuitBreaker.ts` implements the following behavior:

1. **CLOSED → OPEN**: When failures accumulate to the `failureThreshold`, the circuit opens.
2. **OPEN → HALF_OPEN**: After `recoveryTimeMs` has elapsed, the circuit transitions to test recovery.
3. **HALF_OPEN → CLOSED**: If `successThreshold` consecutive successes occur, the circuit closes.
4. **HALF_OPEN → OPEN**: Any failure during recovery returns the circuit to OPEN.

---

**Source:** [circuitBreaker.ts](./circuitBreaker.ts)
