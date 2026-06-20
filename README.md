# Circuit Breaker Demo

A small teaching demo of the **circuit breaker** pattern for tool calls: fail fast after repeated upstream failures instead of hammering a failing service.

## Run

Requires Python 3.10+ (uses `X | None` type syntax).

```bash
python3 d05_circuit_breaker_learner.py
```

## What it shows

- **Scenario 1** — a healthy call succeeds; the breaker stays `closed`.
- **Scenario 2** — three `server_error`s trip the breaker to `open`.
- **Scenario 3** — a call while `open` fails fast (`circuit_open`) without hitting the upstream.
- **Scenario 4** — a non-retryable error (`invalid_input`) does *not* trip the breaker.
- **Scenario 5** — `reset()` returns the breaker to `closed`, and the next call succeeds.

## Layout

```
d05_circuit_breaker_learner.py   # the demo
shared/
  circuit_breaker.py             # CircuitBreaker state machine
  failure_simulator.py           # fetch_product + simulate_failure
  retry_utils.py                 # classify_exception, is_retryable_error
  logging_utils.py               # structured per-attempt logging
  tool_response.py               # success/error/fallback envelopes
```
