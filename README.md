# Circuit Breaker Utility

A resilience pattern implementation for Node.js services.

## Install

```bash
npm install circuit-breaker-util
```

## Overview

The `CircuitBreaker` class provides a simple in-process implementation
of the circuit breaker pattern. It tracks failures and temporarily stops
calling a wrapped function when the failure threshold is reached, then
allows probes after a recovery interval.

_Source code_: `circuitBreaker.ts`

## API

### Types

#### `CircuitState`
A union type representing the three possible states of a circuit:
- `"CLOSED"` – requests are allowed.
- `"OPEN"` – all calls are blocked until a recovery timeout elapses.
- `"HALF_OPEN"` – a limited number of trial requests are permitted to
  verify if the downstream service has recovered.

### Interfaces

#### `CircuitBreakerOptions`
Configuration options for a `CircuitBreaker` instance:

- `failureThreshold: number` – consecutive failure count required to trip
the circuit to OPEN.
- `recoveryTimeMs: number` – time in milliseconds the circuit stays OPEN
  before transitioning to HALF_OPEN and allowing a retry.
- `successThreshold: number` – number of consecutive successful calls in
  HALF_OPEN state required to close the circuit again.

### Class: `CircuitBreaker`

#### constructor
```ts
new CircuitBreaker(options: CircuitBreakerOptions)
```
Creates a new circuit breaker with the supplied configuration.

#### `getState(): CircuitState`
Returns the current state of the circuit breaker.

#### `call<T>(fn: () => T): T`
Executes the provided function through the circuit breaker. If the
breaker is OPEN and the recovery interval has not yet passed, this method
throws an `Error` with message `"Circuit is OPEN"`. Successful executions
reset failure counts; failures increment them and may trip the circuit.

#### `reset(): void`
Manually resets the circuit back to the CLOSED state with all internal
counters cleared. Useful for testing or administrative overrides.

## Usage Example

```ts
import { CircuitBreaker, CircuitBreakerOptions } from "circuit-breaker-util";

// configure a breaker with a 3-failure threshold, 5‑second recovery time,
// and requiring 2 successful trial calls before closing.
const options: CircuitBreakerOptions = {
  failureThreshold: 3,
  recoveryTimeMs: 5000,
  successThreshold: 2,
};

const breaker = new CircuitBreaker(options);

try {
  const result = breaker.call(() => {
    // call a remote service or perform an operation
    return doWork();
  });
  console.log("operation succeeded", result);
} catch (err) {
  console.error("operation failed or circuit open", err);
}

// manually reset if needed
breaker.reset();
```

## License

MIT
