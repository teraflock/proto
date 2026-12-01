# Design note: media output, speech and image generation end to end (additive, 2026-11-30)

Additive only; `buf breaking` against `main` and the latest tag is clean.
Asked for by Anderson 2026-11-30 ("we need to be able to support all
these types"). This note is the contract for every repo that implements
the two epics (teraflock/docs#45 speech, teraflock/docs#46 image
generation); where a repo's code and this note disagree, fix one of them
in the same PR.

Two things still wait on a decision of Anderson's: the rates
(teraflock/docs#48) and the content policy for images
(teraflock/docs#49). Nothing on the wire depends on them. The runtimes
were settled by hands-on spikes on 2026-11-30 (see "Runtimes" below).

## What this is

Until now every result on the mesh was text, floats or typed answers,
every model ran under llama.cpp, and every price was per token. Speech
(text in, audio out) and image generation (text in, image out) break all
three:

- the result is a file of megabytes;
- neither kind of model runs under llama.cpp, so a node runs more than
  one runtime family;
- a token count means nothing for them.

One wire change covers both, so the wire changes once: two request
kinds, a chunked binary result, usage units that are not tokens, and a
model description that says what a model is for, which runtime serves it
and which extra files it needs.

## Public contract

Both endpoints are OpenAI's, on the mesh gateway and on the daemon's
local API, with the same validation on both.

### `POST /v1/audio/speech`

```json
{"model": "flock/kokoro-82m", "input": "Hello from the mesh.", "voice": "af_heart",
 "response_format": "wav", "speed": 1.0}
```

- `model` (required): a catalog id or `flock/<id>` alias of a model of
  kind speech. Any other model is `404 model_not_found`, naming the
  endpoint that serves it.
- `input` (required): 1 to 4096 Unicode code points. Longer is
  `400 input_too_long`.
- `voice` (required): one of the voices the model's catalog entry lists;
  otherwise `400 invalid_voice` with the list.
- `response_format`: one of the formats the model's catalog entry lists
  (from `wav`, `pcm`, `mp3`, `opus`, `flac`); otherwise
  `400 unsupported_format`. Default: `mp3` when the model serves it,
  else `wav`. The first model serves `wav` (16-bit mono, 24 kHz, real
  header sizes) and `pcm` (the same samples, no header); OpenAI clients
  that rely on the `mp3` default must ask for `wav`.
- Text the model cannot speak at all (no pronounceable content) is
  `422 invalid_input`. The first model speaks English only, and its
  catalog entry lists English voices only; text in another language is
  not detected and comes back as garbled speech.
- `speed`: 0.25 to 4.0, default 1.0; outside that is `400 invalid_speed`.
- There is no language parameter in this version: the voice settles the
  language (`SpeechInput.language` is sent empty).
- The response body is the audio file itself, with its `Content-Type`,
  written as the pieces arrive. `X-Flock-Node`, `X-Flock-Tier` and
  `X-Flock-Request-Id` as on chat.
- Unknown fields are ignored, as on the chat endpoints.

### `POST /v1/images/generations`

```json
{"model": "flock/flux.1-schnell", "prompt": "a lighthouse at dusk, oil painting",
 "size": "1024x1024", "seed": 7}
```

- `model` (required): a model of kind image.
- `prompt` (required): 1 to 4000 code points; longer is
  `400 prompt_too_long`. The same bound and code apply to
  `negative_prompt`.
- `size`: `"<width>x<height>"`, one of the sizes the model's catalog
  entry allows; default the entry's default. Otherwise
  `400 unsupported_size` with the list.
- `n`: 1. Anything else is `400 unsupported_n`.
- `response_format`: `b64_json` (the default here). `url` is
  `400 unsupported_response_format`: nothing on the mesh hosts files.
- `seed` (extension): the generation seed, 1 to 2^53 - 1 (it has to
  survive JSON); larger is `400 invalid_seed`. Omitted or 0, the gateway
  picks one in that range. Either way the response says which was used.
- `negative_prompt` (extension), `output_format`: `png` (default) or
  `jpeg`.
- Steps and guidance are the model's catalog values and cannot be set:
  the price assumes them.
- Response: `{"created": …, "data": [{"b64_json": "…"}], "seed": 7,
  "usage": {"images": 1, "megapixels": 1.048576}}` (megapixels are exact:
  width × height / 1e6).

### Errors both share

A missing required field (`model`, `input`, `voice`, `prompt`) is a plain
`400` naming it in `param`; a missing `voice` is `400 invalid_voice` with
the list, like an unknown one. The default format is the first of `mp3`,
`wav` (speech) or `png` (image) that the model lists, else the first
format it lists.

`503 no_capacity` / `model_warming` with `Retry-After` exactly as chat;
`422 invalid_input` when the runtime itself refuses the input (text it
cannot speak, a size it cannot produce): the request is not retried on
another node and the node is not penalised.

## Wire

### Kinds and inputs (`flock/types/v1`)

- `RequestKind`: `REQUEST_KIND_SPEECH = 5`, `REQUEST_KIND_IMAGE = 6`.
- `SpeechInput { text, voice, format, speed, language }` and
  `ImageInput { prompt, negative_prompt, width, height, steps, guidance,
  distilled_guidance, seed, format }`.
- **The gateway resolves every default before routing.** A node is told
  exactly what to produce (speed never 0, seed never 0, steps and
  guidance always the catalog's), so two nodes given the same request are
  given the same work.
- `DispatchRequest.speech = 12`, `.image = 13`. The dispatch signature
  covers them like every other field.

### Result: `MediaChunk` (`flock/tunnel/v1`), `NodeMessage.media_chunk = 11`

A file, in order, in pieces of at most 256 KiB. No message holds a whole
file, so the gRPC message limits (64 MiB into a node, the 4 MiB default
back out of one) never bound a result and need no change.

A dispatch is answered by one or more chunks:

| Shape | Fields | Meaning |
|---|---|---|
| data | `data`, and on the first one `mime` and `info` | the next piece of the file |
| progress | no `data`, `done = false`, `progress_permille` | working, nothing to send yet |
| done | `done = true`, `usage`; `data` may be empty | the last message |
| error | `error`, optionally `invalid_input` | failed |

A node sends a progress chunk at least every 10 seconds while it has
sent no data. That is what tells the coordinator a node generating an
image for a minute from a dead one.

### Control (`flock/control/v1`)

`rpc RouteMedia(RouteMediaRequest) returns (stream RouteMediaChunk)`. The
request carries the input in a `oneof` (which says the kind); the chunks
mirror `MediaChunk`; every data chunk and the last chunk name the node
(`served_by_node_id`), and the last adds `latency_ms`. A runtime refusal
of the input ends the stream with `InvalidArgument`.

The response's `Content-Type` is the one of the format the customer
asked for, never whatever a node put in `mime`. A failure on the mesh
side after audio has started to go out aborts the connection, so the
customer never takes a short file for a whole one; such a request is
not billed.

A customer who stops reading is the customer's doing, not the mesh's:

- The gateway gives each write to the customer a deadline. A customer
  who does not take the bytes is dropped, the request is cancelled at
  the node, and the node is not blamed. Time the coordinator spends
  waiting to hand a piece on is never counted as the node's silence.
- A customer who leaves, or is dropped, after audio has started is
  billed for the request in full: the price was fixed by what was asked
  for, and the node did the work. Before any audio, nothing is billed.

Bounds on what a node may send, enforced by the coordinator and the
gateway: a piece over 256 KiB fails the dispatch; a speech file is
capped at 64 MiB and an image at what its pixel count can need.

The gateway relays speech pieces to the customer as they arrive, and
collects an image to build its JSON. Once a data piece has been relayed
a failure ends the response; the request is not silently retried on
another node (the same rule as chat after the first token).

### Clocks

A media attempt uses the three clocks chat does, with progress counting
as life:

- first sign of life (dispatch accepted, then a data or progress chunk):
  `first_token_timeout_ms`;
- silence between chunks, data or progress: `dispatch_timeout_ms`;
- the whole answer: `generation_timeout_ms`. A request that reaches it
  with no data relayed (progress only) ends there: it is not retried on
  another node with a fresh clock, and it counts as a failed dispatch
  for the node, since progress without a result for that long is a
  runtime that hung.

## Models and runtimes

`ModelSpec` gains:

- `kind` (`ModelKind`: chat, embedding, decision, speech, image).
  Unspecified means "as the `embeddings` / `decision` booleans say",
  which stay for daemons that predate the field.
- `runtime`: the runtime family that serves the model; `""` is
  `llamacpp`. Speech models are served by `llamacpp` itself; image
  models by `sdcpp` (see "Runtimes").
- `files` (`ArtifactFile { role, url, sha256, size_bytes }`): the further
  files an image model needs. Roles are the image runtime's own slot
  names: `vae`, `llm`, `clip_l`, `clip_g`, `t5xxl` (the VAE and whichever
  text encoders the model uses). A speech model has none: its second file
  is its `mmproj`. Verified like every other file, stored
  beside the main artifact under their upstream names, not counted in
  `size_bytes` (as `mmproj` is not).
- For speech and image models `min_vram_mb` / `min_ram_mb` are the loaded
  footprint the catalog declares, at its peak (an image model's includes
  the VAE decode at its largest size). Placement budgets the larger of
  the two against a node's memory. Nothing is derived from `params_b` or
  `context_length`: those models have no KV cache.

`CapabilityProfile.runtimes` (`RuntimeBuild { runtime, build_id }`) lists
every runtime family a node can run on its lane. `runtime_build_id`
stays the llama.cpp build, so the fingerprint tuple and everything keyed
on it are unchanged.

A model is placed on a node, and a request routed to it, only when the
node lists the model's `runtime` and runs a daemon that knows the kind.

## Catalog (teraflock/models)

A media model's manifest says what the gateway needs to validate a
request and what a node needs to load the model. New top-level fields:

```yaml
kind: speech            # chat (the default) | embedding | decision | speech | image
runtime: <family>       # the runtime family that serves it; default llamacpp
speech:                 # required when kind is speech, forbidden otherwise
  voices: [af_heart, af_bella, am_adam]
  formats: [wav, pcm]   # what the runtime encodes for this model
  sample_rate: 24000
  price_per_mchar: 0    # USD per million input characters (SPEC §7), like the token prices
image:                  # required when kind is image, forbidden otherwise
  sizes: ["512x512", "768x768", "1024x1024"]
  default_size: "1024x1024"
  steps: 4
  guidance: 1.0           # the classifier-free scale
  distilled_guidance: 3.5 # optional; only for models that take it
  formats: [png, jpeg]
  price_per_megapixel: 0  # USD per output megapixel (SPEC §7)
```

and on an image quant, next to `artifact_url`:

```yaml
files:
  - {role: vae, url: …, sha256: …, size_bytes: …}
  - {role: llm, url: …, sha256: …, size_bytes: …}
```

A speech quant is a GGUF with its `mmproj` (the decoder and voices) and
no `files`. In the flat catalog a daemon downloads, media models are
listed under their own top-level key, `media_models`, which daemons from
before media output do not read; so they never mistake one for a chat
model.

Rules the validator enforces:

- `kind` agrees with the `embeddings` / `decision` booleans (which stay);
  `speech` and `image` models set neither.
- A `speech` or `image` model has `price_in_per_mtok` and
  `price_out_per_mtok` of 0 and the unit price of its kind; the unit
  price equals the SPEC §7 row for that model.
- Its main artifact and `files` need not be GGUF (`.gguf`,
  `.safetensors`, `.onnx`, `.bin`); every file is pinned by sha256 all
  the same.
- `min_vram_mb` and `min_ram_mb` are the loaded footprint, measured.
- `fingerprint_set_id` and `tok_s_estimates` are not required (no
  fingerprints, no tok/s for these kinds); `context_length` is 0.

`GET /v1/models` (gateway and daemon) reports `kind` and, for these
models, `voices` / `formats` or `sizes` / `default_size`, so a client can
build a valid request from the list alone.

## Runtimes

Settled by hands-on spikes on an Apple M3 Max, 2026-11-30 (write-ups on
teraflock/docs#45 and #46).

**Speech: llama.cpp, no second runtime.** `llama-server` serves
Kokoro-82M from tag b12494 on (`POST /v1/audio/speech`; tested at
b12887). A speech model is a `kind: speech` manifest with `runtime`
left as `llamacpp`: its main artifact is the model GGUF and its
`mmproj` is the second GGUF, which holds the decoder and every voice
(no `files` entry, no voices file). The node:

- starts `llama-server` with `-m`, `--mmproj`, one slot, and no context
  or batch flags (they change where long text is split, and so the
  audio); refuses the model on a build older than b12494;
- splits the text at sentence ends into short requests itself, in one
  fixed way, and joins the audio. `llama-server` neither streams
  Kokoro's audio nor stops when the caller leaves, so this is what makes
  progress and cancellation work; a request is at most 4096 characters;
- always sends the same fixed seed (the model's vocoder noise is
  otherwise random), so the same request gives the same audio on the
  same build and lane;
- asks for raw samples and writes the container itself.

A Rust server on ONNX Runtime (Kokoros) was tried first and rejected:
it links GPL-3 espeak-ng, holds 1.3 to 3.4 GB for an 82M-parameter
model, answers 200 with noise on bad input, and has no Windows build.

**Image: stable-diffusion.cpp, family `sdcpp`.** Its server at tag
`master-1163-0915ceb`, driven through its native job API (submit, poll
with per-step progress, cancel), never its OpenAI-style route (which
ignores the seed, cannot be cancelled and returns local file paths).
The node starts it bound to 127.0.0.1 with a per-child API key, checks
health on a route that needs the key, pins `--flash-attn on` (the
default probes timing at startup and makes output differ between
restarts), sends steps and both guidance values with every request,
and runs one job at a time. A model is a diffusion GGUF plus `files`
by the server's own slot names (`vae`, `llm`, `clip_l`, `clip_g`,
`t5xxl`).

## Usage and billing

`Usage` gains `input_characters`, `output_audio_ms` (speech) and
`output_images`, `output_pixels` (image); zero for every other kind.

**The control plane computes what it bills from the request, never from
the node's report.** It has the text (characters) and the size (pixels)
before it routes. A node's `Usage` is a cross-check and a record. So
there is nothing to over-report: the inflated-token cheat has no
counterpart here.

- Speech: per million input characters (Unicode code points of `input`).
- Image: per image, by output megapixels (`width × height / 1e6`).
- The node's share is the payout share of the model's `payout_class`
  row, with the reputation multiplier, exactly as for tokens.

A request is admitted only when the balance (and the budget) covers its
price, which is known before routing; a balance that is positive but
short is answered as an empty one is (`429 insufficient_quota`, as on
chat). An image the customer leaves before it arrives is not billed:
nothing of it was delivered. Catalog unit prices are USD and may
be fractional; the control plane converts them to credits when it loads
the catalog.

The rates, and whether the batch and surge multipliers apply, are
teraflock/docs#48 and land in SPEC §7 before any catalog entry carries a
price.

## Trust

Media kinds are exempt from canary duplication, fingerprint challenges
and the tok/s timing envelope for now (epic decision 5): there is no
`Challenge` variant for them, and the coordinator does not queue a trust
job. Every node is first-party today. How outside nodes are verified
(seeded references on the same runtime build and lane, a perceptual or
embedding comparison) is designed before outside nodes serve these
kinds, and will be its own note.

What still applies: dispatch failures and the rejection guard. The
synthetic health canary skips speech and image models in this change; a
tiny request per model that passes when a well-formed file comes back is
the natural next step and needs nothing new on the wire.

## Compatibility

| Old side | What happens |
|---|---|
| Daemon without the kinds | Never sent one: placement and routing gate on the daemon version and on `runtimes`. (It would treat an unknown kind as chat.) |
| Daemon without `ModelSpec.kind` | Unaffected: `embeddings` / `decision` are still set. It is never assigned a speech or image model. |
| Coordinator without `RouteMedia` | The gateway gets `Unimplemented` and answers `503`. Deploy coordinator and gateway together, as always. |
| Coordinator without `MediaChunk` | Never dispatches a media kind, so never receives one. |

## Not in this change

Speech to text, voice cloning, image editing (`/v1/images/edits`),
image-to-image, more than one image per request, video, result files
behind URLs, a `Challenge` for media kinds, batch support for the two
endpoints.
