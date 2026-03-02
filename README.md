# Circuit Breaker Utility

A small, dependency-free Node.js utility implementing the **Circuit Breaker** resilience pattern.

---

## ✅ What this library provides

This package exports a single class, **`CircuitBreaker`**, that wraps synchronous operations and protects your service from repeated failures by:

- Automatically **opening the circuit** when a configurable number of failures occur.
- **Blocking calls** while the circuit is open.
- Periodically moving to **half-open** to allow a limited number of test calls.
- **Closing the circuit again** when a sequence of calls succeeds.

This is especially useful for protecting resources such as HTTP clients, database connections, or remote APIs.

---

## 📦 Install

```bash
npm install circuit-breaker-util
```

---

## 🔌 Core API (from `circuitBreaker.ts`)

### `CircuitBreaker` (class)

The primary class you instantiate to protect a synchronous operation.

```ts
import { CircuitBreaker } from "circuit-breaker-util";
```

### `CircuitState` (type)

Represents the current state of the circuit:

- `CLOSED` – calls are allowed.
- `OPEN` – calls are rejected until the recovery window expires.
- `HALF_OPEN` – a limited number of test calls are allowed to determine if the downstream service has recovered.

### `CircuitBreakerOptions` (interface)

Configure the behavior of the circuit breaker.

```ts
export interface CircuitBreakerOptions {
  failureThreshold: number; // Consecutive failures needed to OPEN the circuit
  recoveryTimeMs: number;   // Time (ms) the circuit remains OPEN before transitioning to HALF_OPEN
  successThreshold: number; // Consecutive successes needed in HALF_OPEN to CLOSE the circuit
}
```

#### Option details

- **`failureThreshold`**
  - The number of consecutive errors (throws) required to open the circuit.
  - Example: `failureThreshold: 3` means the 3rd consecutive failure opens the circuit.

- **`recoveryTimeMs`**
  - How many milliseconds to wait while the circuit is **OPEN** before allowing a trial call in **HALF_OPEN**.
  - Example: `recoveryTimeMs: 5000` means the circuit stays open for 5 seconds.

- **`successThreshold`**
  - The number of consecutive successful calls while in **HALF_OPEN** required to close the circuit.
  - Example: `successThreshold: 2` means 2 successful calls will move the circuit back to **CLOSED**.

---

## 🚀 Usage example

```ts
import { CircuitBreaker } from "circuit-breaker-util";

const breaker = new CircuitBreaker({
  failureThreshold: 3,
  recoveryTimeMs: 5000,
  successThreshold: 2,
});

function callRemoteService() {
  // Replace this with any synchronous work that might throw.
  if (Math.random() < 0.6) {
    throw new Error("Service down");
  }
  return "OK";
}

try {
  const result = breaker.call(() => callRemoteService());
  console.log("Result:", result);
} catch (err) {
  console.error("Call blocked or failed:", (err as Error).message);
}

// Manually reset the circuit (e.g., after recovering or for testing)
breaker.reset();
```

---

## 🧠 Public methods

### `call<T>(fn: () => T): T`

Executes the provided synchronous function through the circuit breaker.

- If the circuit is **CLOSED**, it runs `fn()`.
- If `fn()` throws, the error is re-thrown and the failure counter increments.
- When failures reach `failureThreshold`, the circuit transitions to **OPEN**.
- If the circuit is **OPEN**, it throws `Error("Circuit is OPEN")` unless the recovery window has elapsed.
- When the circuit is **HALF_OPEN**, successful calls count toward `successThreshold`.

### `reset(): void`

Resets the circuit breaker state to **CLOSED** and clears all counters.

---

## 📌 Source file

This implementation lives in `circuitBreaker.ts`.
