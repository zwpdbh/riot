# Fork of `riot` (octopus vendor)

This is a vendored copy of `riot.0.0.5` with a performance patch applied.

## Why this fork exists

Riot's scheduler threads busy-wait with a 10-nanosecond `ppoll` timeout,
causing `octopus-cli tui` to burn 300%+ CPU when idle.

## Patch applied

**File:** `riot/runtime/net/io.ml`  
**Line 25:** Changed `ppoll` timeout from `10` nanoseconds → `16_000_000` nanoseconds (16 ms)

```diff
- poll_timeout = Poll.Nanoseconds 10L;
+ poll_timeout = Poll.Nanoseconds 16_000_000L;
```

16 ms is imperceptible for a TUI event loop and reduces idle CPU from 300%+ to <5%.

## Upstream

- Original: https://github.com/leostera/riot
- Version: 0.0.5

## When to remove this fork

Once upstream Riot releases a version with a reasonable default I/O poll timeout
(e.g., 1–16 ms instead of 10 ns), this vendored copy can be deleted and the
external opam dependency restored.
