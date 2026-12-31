# Design note: tool calling and structured output (additive, 2026-12-31)

Status: agreed by Anderson 2026-12-31 ("Start building"). This note is
the contract; the `.proto` change is in the same pull request. Additive only: new
messages, new fields, one new enum value. Consumers: the control-plane
gateway and coordinator, and flockd from the release that reads the new
fields.

Decided by Anderson on 2026-12-31: tool calling and structured output
ship together; every `tool_choice` mode is supported from day one; the
first models certified are `qwen4-35b-a3b` and `qwen3.6-35b-a3b`, with a
repeatable certification process for the rest (see "Certification").

## Why

Customers send `tools` because agent frameworks and coding tools do.
Until control-plane#69 the gateway dropped `tools`, `tool_choice` and
`response_format` silently, so a model answered in prose and the caller's
agent loop stalled; since then they are refused with 400
`unsupported_parameter`. Nothing on the wire can carry them:
`ChatMessage` has a role, text and image parts, and `TokenChunk` has text
and reasoning.

The runtime already does the model-specific work: llama-server renders
the tool definitions through the model's chat template, parses the
model's output back into calls, and turns a JSON Schema into a grammar.

## What the runtime does today (spike, 2026-12-31)

`llamacpp-b13368-1`, `qwen4-35b-a3b` Q4_K_M, temperature 0, reasoning
off, two small function definitions, against `/v1/chat/completions`:

| Case | Result |
|---|---|
| `tool_choice` absent (auto), question needs a tool | One call, `finish_reason: "tool_calls"`, valid arguments. |
| auto, question needs no tool | Plain answer, no call. |
| auto, question needs four calls | Four calls in one answer. |
| `parallel_tool_calls: false`, same question | One call. |
| Tool result sent back (`role: "tool"`, `tool_call_id`) | Correct final answer. |
| Streaming | Well-formed deltas: `index`, `id` and `name` on the first, `arguments` in fragments, then `finish_reason: "tool_calls"` and usage. |
| `tool_choice: "required"`, question needs no tool | **Not enforced.** The model answered in prose until `max_tokens`. |
| `tool_choice` naming a function | The named function was called, **twice with the same arguments**. |
| `tool_choice: "none"` with `tools` present | **The model's raw tool markup came back as content.** |
| `response_format` `json_schema`, strict | Valid JSON matching the schema. |
| `response_format` `json_object` | Valid JSON. |
| `json_schema` with an unresolvable `$ref` | HTTP 500 with a clear message. |
| Same request twice | Same function and arguments; **the call ids differ** (random per call). |

Two definitions cost 218 prompt tokens.

A second round the same day covered reasoning on, `qwen3.6-35b-a3b`
(same build, Mac), `tools` with `response_format`, and schema features:

- **Forced choice is not enforced by the runtime**, on either model,
  with reasoning on or off. `required` on a question that needs no tool
  gives prose; with a strict schema and a request that does not fit it,
  the model argues instead of calling. A named choice calls the right
  function but twice unless `parallel_tool_calls` is false.
- **`none` leaks tool markup** with the definitions present, and also
  with them removed once the conversation holds an earlier call.
  Forbidding the template's call-opening token (`logit_bias`, token
  `<tool_call>` on both models) gives clean text in every case tried.
- **Forced choice as schema-constrained output works.** The daemon sends
  no `tools`, describes the functions in a system message, and asks for
  `{"tool_calls":[{"name","arguments"}]}` under a `json_schema` built from
  the definitions (`minItems: 1`; `maxItems: 1` for a named choice or
  `parallel = false`). 12 of 12 on `qwen4`, reasoning on and off: always
  a call, the named function only, arguments inside the schema (an
  out-of-range integer was clamped, an enum respected), byte-identical on
  repeat. On `qwen3.6` 6 of 6 with reasoning off; with reasoning on, 3 of
  6 spent a 600-token cap reasoning before the answer began.
- **`tools` with `response_format`** is refused by the runtime with 400.
- **Schemas.** Accepted and honoured: nested objects, arrays with
  bounds, `enum`, `const`, nullable types, `$defs` and local `$ref`
  (recursive too), `anyOf`, `oneOf`, `allOf`, `pattern`, `format: date`,
  integer ranges, string lengths, a top-level array. Refused with HTTP
  500 and a message starting "JSON schema error": a remote `$ref`, an
  unknown `type`. Accepted but **not enforced**: `not`,
  `patternProperties`, and an empty schema (any object).

Still untested: any lane but Mac arm64, any model but these two.

The findings shape the design: the node, not the runtime alone, keeps
the promises for `required`, a named choice and `none`; an id is not
part of what two nodes must agree on; a bad schema is the customer's
error, not the node's.

## Wire changes

### New messages (`flock.types.v1`)

```proto
// ToolDefinition is one function the model may call.
message ToolDefinition {
  string name = 1;        // ^[A-Za-z0-9_-]{1,64}$, unique in the request
  string description = 2;
  // The parameters as JSON Schema, canonical JSON (keys sorted, no
  // insignificant whitespace), written by the gateway. "" = no parameters.
  string parameters_json = 3;
  bool strict = 4;        // OpenAI's `strict`: arguments must match the schema
}

enum ToolChoiceMode {
  TOOL_CHOICE_MODE_UNSPECIFIED = 0; // no tools in the request
  TOOL_CHOICE_MODE_AUTO = 1;        // the model decides
  TOOL_CHOICE_MODE_NONE = 2;        // definitions are context only: no call
  TOOL_CHOICE_MODE_REQUIRED = 3;    // at least one call
  TOOL_CHOICE_MODE_NAMED = 4;       // exactly the function in `name`
}

// ChatTools is everything a chat request says about tools.
message ChatTools {
  repeated ToolDefinition definitions = 1;
  ToolChoiceMode choice = 2;
  string name = 3;               // with TOOL_CHOICE_MODE_NAMED
  // False = at most one call per answer. The gateway resolves the
  // customer's `parallel_tool_calls` (default true) before routing.
  bool parallel = 4;
}

// ToolCall is one call the model made, whole: in an assistant message of
// the conversation the customer sends back.
message ToolCall {
  string id = 1;
  string name = 2;
  string arguments_json = 3;     // as the model wrote it; may be invalid JSON
}

// ToolCallDelta is a piece of a call in a streamed answer. The first
// delta for an index carries id and name; arguments arrive in fragments.
message ToolCallDelta {
  uint32 index = 1;
  string id = 2;
  string name = 3;
  string arguments_delta = 4;
}

enum ResponseFormatKind {
  RESPONSE_FORMAT_KIND_UNSPECIFIED = 0; // text
  RESPONSE_FORMAT_KIND_JSON_OBJECT = 1;
  RESPONSE_FORMAT_KIND_JSON_SCHEMA = 2;
}

message ResponseFormat {
  ResponseFormatKind kind = 1;
  string name = 2;               // json_schema.name
  string schema_json = 3;        // canonical JSON, with JSON_SCHEMA
  bool strict = 4;
}
```

### New fields

| Message | Field | Why |
|---|---|---|
| `types.ChatMessage` | `repeated ToolCall tool_calls = 4` | An assistant message that called tools, sent back by the customer. |
| `types.ChatMessage` | `string tool_call_id = 5` | A `role: "tool"` message: which call this is the result of. |
| `tunnel.DispatchRequest` | `types.ChatTools tools = 14` | The request's tools. kind=CHAT only. |
| `tunnel.DispatchRequest` | `types.ResponseFormat response_format = 15` | Structured output. kind=CHAT only. |
| `control.RouteRequest` | `tools = 10`, `response_format = 11` | Gateway to coordinator. |
| `tunnel.TokenChunk` | `repeated types.ToolCallDelta tool_calls = 9` | Calls in the answer. |
| `control.RouteChunk` | `repeated types.ToolCallDelta tool_calls = 9` | Coordinator to gateway. |
| `types.ModelState` | `bool tools = 7` | The node serves tools and structured output for this loaded model. |
| `tunnel.TokenChunk` | `bool invalid_request = 10` | The runtime refused a schema: the customer's error, not the node's. |
| `types.FinishReason` | `FINISH_REASON_TOOL_CALLS = 5` | The answer ended in calls. |

The dispatch signature covers every field but itself, so the new fields
are signed with no change to the scheme. A request without tools and
without a response format has the same bytes as today.

## Semantics

**Who is sent it.** As with `image_input`: a node reports
`ModelState.tools` for a loaded model it can serve tools and structured
output on, and the coordinator sends a request that sets either field
only to such a node, and only for a model with the catalog capability
(below). No candidate node means the customer gets 400
`unsupported_parameter` naming the model, not a timeout.

**What the node guarantees.** The modes are promises about the answer,
and the node keeps them whatever the runtime does by itself:

| Mode | The answer |
|---|---|
| AUTO | Text, calls, or both. |
| NONE | No calls and no tool markup in the text. The node does not hand the definitions to the runtime as callable; how the earlier calls in the conversation are rendered is the runtime's business. |
| REQUIRED | At least one well-formed call. |
| NAMED | Exactly one call, to `name`. |
| `parallel = false` | At most one call. |
| `strict` | `arguments_json` parses and matches the schema. |

A node that cannot keep the promise for a request ends it with
`FINISH_REASON_ERROR` and an error the gateway maps to 502; it never
returns an answer that breaks the mode.

How flockd keeps them on llama.cpp (from the spike; not on the wire):

- REQUIRED, NAMED, and any request with a `strict` definition under a
  forced choice: schema-constrained output as described above, converted
  to `ToolCallDelta`s. Reasoning is unconstrained and can use up a token
  cap before the call starts, as it can before any answer; that ends
  with `FINISH_REASON_LENGTH`, which is what other providers return.
  A forced choice whose request names no `reasoning_effort` runs with
  reasoning off (decided 2026-12-31, flockd v0.12.1); a request that
  names one gets what it asked for.
- NONE: definitions stay in the prompt and the call-opening token of the
  model's template family is forbidden. The token comes from a small
  table per family, checked by the certification suite.
- AUTO with `parallel = false`: the runtime's own `parallel_tool_calls`.

The aim is that a client written for another OpenAI-compatible provider
behaves the same here (Anderson, 2026-12-31): a forced choice always
yields a call, even where the model would rather answer in prose.

**Ids.** A node passes on the id the runtime made. Ids are opaque and
differ between nodes and between runs. Nothing compares them: canary and
fingerprint comparison, when they cover tool requests, compare `index`,
`name` and the concatenated arguments. The gateway returns the node's id
to the customer unchanged and accepts any id string coming back in
`tool_call_id`.

**Finish.** An answer with one or more calls ends with
`FINISH_REASON_TOOL_CALLS`. An answer cut off mid-call ends with
`FINISH_REASON_LENGTH`; the gateway relays the partial call as OpenAI
does.

**Usage.** Definitions and schemas are prompt tokens, counted by the
runtime as now. Calls are completion tokens. The control plane's bound on
the prompt tokens a node may report grows by the size of the definitions
and the response schema.

**The customer's mistakes are the customer's.** The gateway validates
shape and size (below). A schema that passes the gateway and that the
runtime still cannot compile comes back from the node with
`FINISH_REASON_ERROR`, `invalid_request = true` and the runtime's
message in `error` (the pattern of design note
2026-11-21-embedding-invalid-input): the customer gets 400, the request
is not retried on another node and the node is not penalised. The
coordinator honours the flag only on a request that carried a schema, so
a node cannot use it to turn ordinary requests into free failures.

**Structured output.** `JSON_OBJECT`: the answer's text is one JSON
value. `JSON_SCHEMA`: it matches the schema. Both constrain `delta`
only; reasoning is unconstrained. `tools` together with a response
format is refused by the gateway with 400 for now: the runtime refuses
it, and forced choice already uses the schema. It can be lifted for AUTO
later without a wire change.

## Gateway rules (not on the wire, recorded here so both sides agree)

- `tools[].type` must be `"function"`. At most 128 definitions; names
  unique; definitions plus response schema at most 256 KiB, inside the
  existing request size cap.
- `tool_choice`: `"auto"`, `"none"`, `"required"`, or
  `{"type":"function","function":{"name":…}}` naming a defined function.
  Absent means AUTO when tools are present.
- A `role: "tool"` message needs a `tool_call_id` that an earlier
  assistant message in the request issued; an assistant message may carry
  `tool_calls` with null content.
- Schemas are re-serialised as canonical JSON, so two gateways sign the
  same bytes.
- Schemas (tool parameters and response schemas) may use what the spike
  showed is enforced. `not`, `patternProperties` and a remote `$ref` are
  refused with 400 naming the keyword, since the runtime would accept
  the first two and ignore them. A node's "JSON schema error" for
  anything that slips through is returned as 400.
- The legacy `functions` and `function_call` parameters stay refused.
- Batch lines follow the same rules. `/v1/completions`, embeddings,
  `/v1/systemone` and the media kinds are unaffected.
- The node's local API (`/v1/chat/completions` on 127.0.0.1) accepts the
  same parameters with the same meaning.

## Catalog capability

A model's catalog entry says what it is certified for, per quant, because
quantisation changes how reliably a model writes a call:

```yaml
capabilities:
  tools: true              # AUTO, NONE, parallel
  tool_choice_forced: true # REQUIRED and NAMED
  structured_output: true  # json_object and json_schema
```

Absent means false. The flat catalog nodes read and `/v1/models` carry
them. The gateway refuses a request for a capability the model does not
have with 400 naming the model and the parameter.

## Certification

A capability flag is set by a test run, never by hand.

- **The suite** lives beside the catalog validator (public, like the
  fingerprint prompts): scripted conversations with checks on structure,
  not wording. Calls when one is needed; no call when none is; every
  `tool_choice` mode; parallel and `parallel: false`; a round trip with a
  tool result; streaming well-formedness; arguments validated against
  their schema, including nested objects, enums, arrays and non-ASCII
  strings; 32 definitions at once; reasoning on and off; `json_object`;
  `json_schema` across the schema features we accept.
- **The run** is one command against a llama-server holding the model:
  each case at temperature 0, and the sampled cases repeated across
  seeds at the catalog's default temperature. It writes a report keyed by
  `(model sha, quant, runtime build id)`, the key fingerprints use.
- **Setting the flag.** A flag is true only when every case in its group
  passes on every lane the runtime build ships. The models validator
  rejects a flag with no matching report.
- **Keeping it true.** A new runtime build resets certification, as it
  resets fingerprint coverage: promoting a runtime to stable requires a
  passing report for every certified model on the new build. A new model
  or quant enters the catalog with no flags and gains them by a run.
- **On demand.** The admin console can start a run for one or more
  models (Anderson, docs#54): it queues the same job the schedule runs
  and shows the report.
- **Streamlining after the first two.** The run is scheduled on the
  self-hosted runners for every chat model in the catalog and opens a
  pull request that sets or clears flags from its reports, so certifying
  the rest of the catalog is review, not hand testing. Models are queued
  by traffic.

## As built (2026-12-31)

What the implementations and the first end-to-end run settled, where it
differs from or adds to the text above:

- **No candidate.** 400 `unsupported_parameter` is returned when nodes
  have the model ready and none reports `ModelState.tools`. When no node
  has the model ready at all it is the ordinary 503 `model_cold`: the
  warm-up may bring a tools node.
- **Tool history is gated too.** A conversation that holds tool calls or
  tool results needs the `tools` capability and a tools node even when
  the request defines no tools, because an older daemon would drop them.
- **Earlier calls must carry a JSON object.** In an assistant message's
  `tool_calls`, `function.arguments` must be a string holding one JSON
  object (empty or missing reads as `{}`); the runtime refuses anything
  else. So a call that was cut off by the token cap cannot be sent back
  as received. `ToolCall.arguments_json` "may be invalid JSON" holds for
  answers only.
- **`parallel = false` is the node's promise.** Some templates ignore the
  runtime's switch; the node drops calls after the first.
- **`strict` is guaranteed under a forced choice only.** Under AUTO the
  arguments are whatever the model writes.
- **Forced calls arrive whole.** Under REQUIRED and NAMED each call is one
  delta (id, name, complete arguments), sent when its JSON closes. Under
  AUTO the runtime's fragments are relayed.
- **Usage bound.** The answer text of a request with a response format,
  like tool-call arguments, is bounded by bytes rather than by one token
  per relayed chunk: the runtime sends fewer chunks than tokens there.
- **Error codes** (gateway and local API agree): `invalid_tools`,
  `too_many_tools`, `tools_too_large`, `invalid_tool_choice`,
  `invalid_response_format`, `invalid_json_schema`,
  `unsupported_json_schema`, `invalid_tool_message`,
  `unsupported_parameter`.
- **The runtime's refusal** of a schema is HTTP 500 on some templates and
  400 on others; the node normalises both to `invalid_request`.
- **Which models report `ModelState.tools`.** A llama.cpp chat model whose
  template renders tool calls and whose call-opening marker is a single
  token the daemon knows (`<tool_call>`, `[TOOL_CALLS]`). Others are
  served on the local API on a best-effort basis and never on the mesh.
- **NONE, second version (flockd PR 84).** Forbidding the opener alone
  left small models answering with nothing or with a bare JSON call and
  a stray closing tag, and `qwen4` with reasoning off sometimes produced
  a junk sentence. The node now keeps the definitions out of the
  runtime's `tools` altogether: they are system text saying they cannot
  be called in this reply, earlier calls are still rendered by the
  template, the family's opener and closer are forbidden when they are
  single tokens, and a marker the model spells out is stripped from the
  text. Measured: 63 of 64 clean on a 1.5B model (was 31), 32 of 32 on
  `qwen4` with reasoning off (was 23). The paragraph under "How flockd
  keeps them" above describes the first version.
- **Checked with two real nodes:** a refused schema is not retried and
  costs neither node anything; an ordinary failure on a tools request is
  retried on the other node; the sampled canary replays a tool request
  on the reference and matches with different ids; a v0.11.0 daemon
  beside a new one never receives a tools request and still serves chat.
- **Certified so far** (darwin-arm64-metal, llamacpp-b13368-1, suite
  version 3, 85 cases): `qwen4-35b-a3b` Q4_K_M for all three flags;
  `qwen3.6-35b-a3b` Q4_K_M for `tools` only.
- **Forced choice defaults to reasoning off** (Anderson, 2026-12-31;
  flockd v0.12.1): REQUIRED or NAMED with no `reasoning_effort` in the
  request runs with reasoning off, since a call the request already
  demands gains little from deliberation and can lose the whole token
  cap to it. An explicit `reasoning_effort` is honoured. Suite version 3
  tests both. On `qwen3.6` every default-effort forced case now passes;
  the two that still fail ask for `reasoning_effort: low` on a prompt
  that wants no tool and reason past a 4000-token cap before the call.
  Open question: whether explicit-reasoning cases should gate
  `tool_choice_forced`.
- **Live** (2026-12-31): catalog v2026.12.4 carries the flags, the
  control plane is deployed, and a tools request through the production
  gateway was confirmed from the console playground.
- **Reasoning effort** (found on the way, not part of the wire): a daemon
  sends only the levels a model's template lists, and maps "none" to the
  template's off switch; `qwen4` refused "none" and "medium" before.

## Compatibility

| Old side | New side | Behaviour |
|---|---|---|
| Old daemon | New control plane | Never reports `ModelState.tools`, so it is never sent the new fields. |
| New daemon | Old control plane | Never receives them; unchanged. |
| Old gateway | New coordinator | Never sets them; unchanged. |
| Request without tools or format | any | Byte-identical to today. |

## Not in this change

Server-side tool execution (the customer runs the tools), built-in tools
(web search, code execution), the Responses API, `functions` /
`function_call`, and tool calling on `/v1/completions`.
