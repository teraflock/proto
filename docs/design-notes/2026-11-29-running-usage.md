# Design note: running usage on token chunks (comment only, 2026-11-29)

No field, number or type changes: `TokenChunk.usage` gains a second
permitted use, and `FINISH_REASON_LENGTH` a third cause. `buf breaking`
is clean. Consumers: flockd (sender, from the release after v0.9.8) and
the control-plane coordinator (reader).

## Why

Since the 2026-11-29 note on `max_tokens`, a request without a cap has
none, and the coordinator's whole-attempt clock
(`coordinator.generation_timeout_ms`, 9 min) is the only bound on an
answer that does not end. When that clock came while an answer was still
arriving, the request failed: the customer got a `503 timeout` after
minutes of streamed text, nothing was metered, and the node that did the
work was paid nothing. The answer should end the way a capped one does,
with `finish_reason: "length"`, and be billed for what was generated.

The obstacle was the count. A node reports `Usage` once, on the done
chunk, and a cut-off answer never reaches it. The coordinator can count
what it relayed, but it has never been told the prompt tokens.

## Semantics

**`TokenChunk.usage` on a chunk that is not done** is the count so far:
`prompt_tokens` is the whole prompt (cached tokens included), and
`completion_tokens` is what has been generated up to and including this
chunk. A node sets it when its runtime reports it per chunk
(llama-server does, with `timings_per_token`). On the done chunk it is
the final count, as before.

**The coordinator** keeps the latest running usage of the attempt that
is serving. When its whole-attempt clock (or the customer's own
`x-flock-max-latency` ceiling) comes after output has reached the
customer, it cancels the node as before and then ends the answer itself:
a final `RouteChunk` with `FINISH_REASON_LENGTH` and the latest running
usage. The request is metered and the node paid like any other. A node
never reports a time-limit cut itself; it only stops when cancelled.

**Trust.** The running usage is held to the same bounds as a final one
(`trust.CheckUsage`: completion against what was relayed, prompt against
the prompt's size), so reporting it early buys a node nothing. A request
cut by time is not canaried: a reference node generates at a different
speed and would be cut at a different point, so the two outputs differ
in length for honest nodes. Timing and usage evidence still apply.

## Checked

2026-11-29, a branch gateway and coordinator on a 3 s whole-answer limit
with a real flockd node (llamacpp-b11382-3, qwen2.5-1.5b): an essay
request ended at 3.0 s as a 200 with `finish_reason: "length"` and usage
60 + 465 (the prompt count equal to a finished request's for the same
prompt), streamed and not, and the node served the next request at once.
With a v0.9.8 daemon as the node the same request ended the same way
with usage 0 + 408.

## Compatibility

- **Old daemon, new coordinator.** No running usage arrives. A cut-off
  answer still ends with `length`; it is billed for the chunks'
  `token_count` total and no prompt tokens, which undercharges rather
  than guesses.
- **New daemon, old coordinator.** It reads `usage` only on the done
  chunk and ignores the rest.

## Rejected alternatives

- **The node stops itself shortly before `DispatchRequest.deadline` and
  sends a final chunk.** Needs a safety margin that shortens every long
  answer, depends on the node's clock agreeing with the coordinator's,
  and still needs the coordinator's fallback for old daemons.
- **Estimate the prompt tokens from the prompt's size.** The estimate
  that exists is a ceiling for the cross-check, and billing a ceiling
  overcharges.
- **A new finish reason for a time-limit cut.** OpenAI clients know
  `stop` and `length`; a third value would reach them as something to
  mishandle. The cause is in the API documentation.
