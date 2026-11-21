# Design note: `EmbeddingResult.invalid_input` (additive, 2026-11-21)

Additive only; `buf breaking` against the previous tag is clean. Consumers:
flockd from v0.9.3 (sets it) and the control-plane coordinator and gateway
(read it). Older daemons and older coordinators keep working unchanged;
see "Compatibility".

## Why

On 2026-11-21 the coordinator banned the mesh's only node and forfeited
its operator's escrow because a customer sent embedding inputs that were
too long for the model. Every refusal came back as
`EmbeddingResult.error`, the coordinator has one meaning for that field —
the node failed — and 48 of them at 0.02 reputation each crossed the ban
floor in eight minutes. The mesh served nothing for more than fifteen hours.

Two bugs met. flockd started embedding models with llama-server's default
batch of 512 tokens, so inputs the model could take were refused (fixed
in flockd v0.9.2). The second is in the wire: an embedding input that
really is too long for the model fails the same way on every node, and
the node has no way to say so. `DecisionResult` has carried exactly this
distinction since decision models shipped (`invalid_input = 5`,
2026-10-03-decision-models.md); `EmbeddingResult` did not.

| Message | Field | Why |
|---|---|---|
| `tunnel.EmbeddingResult` | `invalid_input = 6` (bool) | The runtime rejected the input itself: one of the inputs is longer than the model's context. `error` still carries the runtime's reason, which the gateway relays to the customer. |

## Semantics

Same contract as `DecisionResult.invalid_input`:

- **Node.** Set only when the runtime refused the request because of its
  content (llama-server's 400 `exceed_context_size_error`, or its
  over-batch 500 when the daemon sized the batch to the slot's context).
  Never for a failure of the node: a crashed runtime, a model that is not
  loaded, a timeout. Those stay a bare `error`.
- **Coordinator.** `RouteEmbedding` ends with gRPC `InvalidArgument` and
  the runtime's reason. No retry on another candidate (it would refuse the
  same input), no reputation penalty, no escrow effect.
- **Gateway.** `POST /v1/embeddings` answers `400 invalid_request_error`,
  the status OpenAI clients already handle for an over-length input.
  Nothing is metered: no embedding was produced.

No change to `control.proto`: like `RouteDecision`, the coordinator
reports the outcome as a gRPC status, not a response field.

## Compatibility

- **Old daemon, new coordinator.** The field is never set; a refused
  input is an ordinary dispatch error, as before. Operators on a daemon
  older than v0.9.3 keep the old exposure until they update.
- **New daemon, old coordinator.** The field is ignored; `error` is still
  set, so the old coordinator behaves as before.
- No version gate is needed in either direction.

## Trust

The flag is the node's own claim, as it is for decisions: a node could
set it to dodge the penalty for a failure that was its own. What it buys
is small — the customer is not billed, the node is not paid, and the
request is not retried elsewhere, so a node that lies this way only
turns its own failures into customer-visible 400s. If that ever shows up
in practice the place to catch it is the coordinator (the rate of
invalid-input answers per node, as the reject-rate guard does for
declined dispatches), not the wire.
