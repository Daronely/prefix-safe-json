# Stream diagnostics reference (first slice)

When a streamed tool call is rejected, the diagnostic codes explain what the
library observed and what to check next. This page documents the first four
coordinator-level codes. The source of truth is
[`src/coordinator/diagnostic-codes.ts`](../src/coordinator/diagnostic-codes.ts)
and the checks under [`src/coordinator/`](../src/coordinator/); the effect on
the execution decision is defined by [`src/gate/decide.ts`](../src/gate/decide.ts).

## The four codes

| Code | Triggered by (event sequence) | Effect on the execution decision |
| --- | --- | --- |
| `E_ARGUMENT_DELTA_AFTER_END` | A normalized `tool_call_arguments_delta` arrives for a call whose argument stream is already closed: after the call's own `tool_call_end`, or once the call has left `"collecting"` status. Raised by `handleArgumentsDelta()` in `src/coordinator/coordinator.ts`. | The diagnostic carries the call's `internalId` and is a member of `AUTHORITY_PROTOCOL_VIOLATION_CODES`, so `decideExecution()` rejects that call with `reason: "protocol_violation"` — it never reaches the positive `execute` branch. |
| `E_NAME_DELTA_AFTER_END` | A normalized `tool_call_name_delta` arrives after the call's name is closed: after its `tool_call_end` (which sets `nameComplete`), or once the call has left `"collecting"` status. Raised by `handleNameDelta()` in `src/coordinator/coordinator.ts`. | Same as above: per-call `internalId`, authority-disqualified, `decideExecution()` rejects the call with `reason: "protocol_violation"`. |
| `E_DUPLICATE_MESSAGE_TERMINAL` | An Anthropic stream emits a second `message_delta` that carries a `stop_reason` after a terminal reason was already recorded (and the stream has not finished). Raised by the Anthropic adapter in `src/providers/anthropic.ts`. | The diagnostic is emitted without a `callRef`, so the coordinator records it stream-wide: every call in the stream is rejected with `reason: "protocol_violation"`. |
| `E_DUPLICATE_TOOL_CALL_START` | The coordinator observes a second `tool_call_start` for the same source identity (the same `sourceKey`). Raised by `handleStart()` in `src/coordinator/coordinator.ts`; the duplicate start does not create a new call. | The diagnostic carries the existing call's `internalId`, so that call is rejected with `reason: "protocol_violation"`. |

## Why the decision is `protocol_violation`

All four codes are members of `AUTHORITY_PROTOCOL_VIOLATION_CODES` in
`src/coordinator/diagnostic-codes.ts` — the set of "diagnostics that
permanently disqualify their affected authority scope". In
`src/gate/decide.ts`, `decideExecution()` checks that set before the
status-specific handling: if either the call's own coordinator diagnostics
or the stream-wide (global) diagnostics contain one of these codes, the
call fails closed as a `NonExecutableDecision` with
`reason: "protocol_violation"`. A protocol violation is never retried or
repaired; a later, well-formed continuation of the same stream cannot
re-qualify the affected call.

## Follow-up

Later pull requests will cover the remaining coordinator and provider
codes (including the stream-scoped post-terminal codes and the SDK
execution-observed pair), and add a completeness check once this reference
covers the full registry.
