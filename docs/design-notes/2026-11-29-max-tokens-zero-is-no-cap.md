# Design note: `GenerationParams.max_tokens = 0` means no cap (comment only, 2026-11-29)

No field, number or type changes: this note records what a value already
on the wire means, and a change in who sends it. `buf breaking` is clean.
Consumers: the control-plane gateway (sender) and flockd (reader).

## Why

The gateway gave every request without `max_tokens` a cap of 512 tokens,
and flockd's local API gave its own 256. A thinking model's reasoning
counts toward the cap, so a request that set none could spend all of it
reasoning and come back with no answer; a customer comparing the mesh
with any other OpenAI-compatible API saw replies cut short for no reason
they had given. Decided 2026-11-29: a request without a cap has none.

## Semantics

`max_tokens = 0` is no cap. The node's runtime generates until the model
stops (`FINISH_REASON_STOP`) or its context is full
(`FINISH_REASON_LENGTH`, the same reason a reached cap reports). A
non-zero value is a cap, as before.

This is what every flockd since v0.1.0 has done with a zero: the
llama.cpp adapter leaves `max_tokens` out of the runtime request when it
is 0, and llama-server then runs to the end of the slot's context. So no
daemon release is needed for the mesh side; the gateway simply stops
replacing 0 with 512. Checked 2026-11-29 with a real llama.cpp node
behind a gateway and coordinator: a request with no cap ran to the
model's own stop (1,066 tokens), and on a node with a small context it
ended at the context with `length` and normal usage.

## What bounds a request now

- The model's context on the node that serves it (prompt plus completion).
- The coordinator's whole-attempt clock (`generation_timeout_ms`, 9 min).
- The customer's balance: tokens generated are tokens billed. Nothing in
  admission, metering or the usage bounds read `max_tokens`; the
  completion bound is derived from what was relayed.

## Compatibility

- **Old daemon, new gateway.** Treats 0 as no cap already.
- **New daemon, old gateway.** Still receives 512 for an unset cap.
- **Simulated nodes** (control-plane `nodesim`) have no end-of-text and
  generate 16 tokens for a zero, as before.

## Rejected alternatives

- **Send the catalog's context length as the cap.** Explicit, but the
  context a node actually runs can be smaller or larger than the
  catalog's, and the simulated model would generate that many tokens.
- **A larger default (4096).** Still a limit the customer did not ask
  for, and still short of what a long thinking answer can need.
