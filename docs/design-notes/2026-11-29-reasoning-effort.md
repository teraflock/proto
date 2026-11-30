# Design note: `GenerationParams.reasoning_effort` (additive, 2026-11-29)

Additive only; `buf breaking` against main is clean. Consumers: the
control-plane gateway (sets it) and coordinator (decides who is sent
it), and flockd from v0.9.10 (reads it).

## Why

A reasoning model spends several times its visible answer on
chain-of-thought. A customer extracting text from a form with
`qwen3.6-35b-a3b` saw 3 to 10 times the answer's tokens in
`reasoning_content`: slower, dearer, and enough to use up a token cap
before the answer began. They asked for it to be off both ways the
OpenAI-compatible world spells it, `reasoning_effort: "none"` and
`chat_template_kwargs: {"enable_thinking": false}`, and both were
ignored: the gateway dropped the fields, and nothing on the wire could
carry them.

The runtime can do it. Checked 2026-11-29 on llamacpp-b11382-3 and
llamacpp-b9892-6 with `qwen3-8b`: a request with
`chat_template_kwargs: {"enable_thinking": false}` answered in 4 tokens
where the default spent 600 on reasoning. With `gpt-oss-20b`, whose
template takes a level and has no off switch,
`chat_template_kwargs: {"reasoning_effort": "low"}` cut the reasoning to
an eighth.

| Message | Field | Why |
|---|---|---|
| `types.GenerationParams` | `reasoning_effort = 8` (string) | The customer's request for less or no reasoning, carried to the node. |

## Semantics

Values: `""` (the model's default, and what every request before this
note carried), `"none"`, `"low"`, `"medium"`, `"high"`. The gateway
normalizes what customers send to these (see "Gateway") and rejects
anything else, so a node never sees another value.

**Node.** A daemon passes it to the runtime as chat-template arguments:

| `reasoning_effort` | Sent to llama-server as `chat_template_kwargs` |
|---|---|
| `""` | nothing |
| `"none"` | `{"enable_thinking": false, "reasoning_effort": "low"}` |
| `"low"` / `"medium"` / `"high"` | `{"reasoning_effort": <value>}` |

A template uses the arguments it knows and ignores the others. So
`"none"` turns reasoning off for the Qwen family (`enable_thinking`) and
asks for the least a level-only template offers (gpt-oss: `low`); a
level changes gpt-oss and leaves Qwen at its default; a model with no
reasoning is unaffected by any of them. It is a request, not a
guarantee: the reply's `reasoning_content` and token counts say what
happened. Completions (`kind=COMPLETION`) have no template and ignore it.

**Gateway.** Accepts, on `/v1/chat/completions`, batch chat lines and
the MCP chat tool:

- `reasoning_effort`: `"none"`, `"minimal"` (sent as `"none"`: as little
  as the model can do), `"low"`, `"medium"`, `"high"`; anything else is
  a 400.
- `reasoning: {"effort": ...}`, the same values.
- `chat_template_kwargs: {"enable_thinking": false}` and a top-level
  `enable_thinking: false`: `"none"`. `true` is the default.

`reasoning_effort` wins when several are present.

**Coordinator (who is sent it).** A daemon before v0.9.10 does not know
the field, and its dispatch signature check was never run against a
message that carries it. So it is never sent it: for such a node the
coordinator dispatches the same request with `reasoning_effort` cleared,
and the node answers as it always has. Among the nodes that can serve a
request that sets it, those that read the field are tried first. The
alternative, refusing the request until a capable node is free, would
turn a slower answer into no answer while the fleet updates.

**Trust.** A canary replays what the node was actually sent. If the
serving node was sent `reasoning_effort`, the reference must be a daemon
that reads it too, or its output would differ for an honest node; with
no such reference the request is not canaried (usage and timing evidence
only), as when no reference runs the node's runtime build. If the field
was cleared for the serving node, the reference is sent it cleared.

**Billing.** Unchanged: reasoning tokens are completion tokens, so less
reasoning is a smaller bill.

## Checked

2026-11-29, on the branches:

- flockd's local API with `qwen3.6-35b-a3b` (llamacpp-b11382-3): the
  default spent 310 completion tokens (795 characters of reasoning) on a
  question it answered in 4 tokens and 0.1 s with `reasoning_effort:
  "none"`, and the same with each of the other three spellings.
- A branch gateway and coordinator with a real flockd node (`qwen3-8b`):
  416 tokens and 15.5 s by default, 69 tokens and 1.7 s with reasoning
  off, streamed and not, with no trust flags.

## Compatibility

- **Old daemon, new coordinator.** Never sent the field (above).
- **New daemon, old coordinator.** The field is never set.
- **Old gateway, new coordinator.** The field is never set.

The gate is `daemon_version`, as for decision models: what matters is
whether the binary reads the field, which a version states exactly.
(Image input is reported per loaded instance instead, because there the
answer depends on a file being present.)

## Rejected alternatives

- **A bool `disable_reasoning`.** Cannot say "less", which is all a
  level-only template (gpt-oss) can do.
- **Carry `chat_template_kwargs` as an open map.** Lets a customer set
  any template variable on someone else's machine, tools and system
  text included; the trust comparison would also have to treat every
  key as output-changing. Two named behaviours are enough.
- **Refuse a request that sets it when no capable node is free.** See
  "Coordinator".
- **Strip reasoning at the gateway.** The tokens are still generated,
  which is the cost the customer is trying to avoid.
