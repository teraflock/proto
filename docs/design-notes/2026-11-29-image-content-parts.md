# Design note: image input — `ChatMessage.parts`, `ImagePart`, `ModelState.image_input` (additive, 2026-11-29)

Additive only; `buf breaking --against '.git#tag=v0.2.0'` is clean.
Consumers: the control-plane gateway and coordinator, and flockd from the
first release that reports `image_input` (planned v0.10.0). Older daemons
and older coordinators keep working unchanged and never see an image; see
"Compatibility". Tracks https://github.com/teraflock/docs/issues/33, with
the decisions recorded there and in
https://github.com/teraflock/docs/issues/39.

## Why

Two catalogued model lines (`qwen3.8-27b`, `qwen3.6-35b-a3b`) are
vision-language releases served text only. The sidecar plumbing for
their projector file exists end to end (`ModelSpec.mmproj`, 2026-09-08
note; flockd downloads it and passes `--mmproj`), but a message on the
mesh is `{role, content string}`: there is nowhere to put an image.

Until 2026-11-29 the gateway also rejected every message whose content
was the OpenAI list of parts, text-only lists included, as "invalid
request body". That is fixed (control-plane 782a3f8): text parts are
joined, and an image part is a 400 that says no model takes images. This
note is the wire change that lets the 400 become an answer.

| Message | Field | Why |
|---|---|---|
| `types.ChatMessage` | `parts = 3` (repeated `ContentPart`) | The message's content when it is more than text, in order. Empty for a text-only message, which keeps using `content` alone. |
| `types.ContentPart` (new) | `oneof part { text = 1; image = 2 }` | One piece of content. A oneof, so a later modality is a new case and not a new field on `ChatMessage`. |
| `types.ImagePart` (new) | `data`, `mime`, `width`, `height` | The image by value: the file's bytes as the customer sent them, its type, and its pixel size as the gateway read it from the file header. |
| `types.ModelState` | `image_input = 6` (bool) | The node's statement that the loaded instance takes images. Routing for a request that carries one keys on it. |

No change to `tunnel.proto` or `control.proto`: `DispatchRequest` and
`RouteRequest` already carry `repeated ChatMessage`, and the dispatch
signature covers "every field except `signature`", parts included.

## Semantics

**Text-only traffic does not change.** A message with no image leaves
`parts` empty, whether the customer sent a string or a list of text
parts. Its bytes on the wire and under the signature are what they were.

**A message with an image** sets `parts` to its whole content in order
(text and image parts interleaved as sent) and also sets `content` to
the text parts joined with `"\n"`. `content` is then a convenience for
readers that only want the text (the prompt-size estimate, a log line);
a reader that understands `parts` and finds them non-empty uses `parts`
and ignores `content`.

**Images travel by value.** Decided 2026-09-12: the gateway accepts
`data:` URLs only. Neither it nor a node ever fetches a customer URL
(SPEC §2.1: no outbound fetch on a customer's say-so, and no SSRF
surface). An `https:` image URL is a 400.

**Gateway (admission).**
- At most 4 images per request, 10 MiB per decoded image and 36
  megapixels per image; PNG and JPEG. Each is a config knob with these
  defaults. The pixel limit is there for the node: a small file can
  decompress to a very large picture, and it is a node that decodes it.
- It reads the file header: the type must match the bytes, and `width`
  and `height` go into the part. A file whose header does not parse is a
  400; nothing is routed.
- A model without a projector in the catalog (`ModelSpec.mmproj` unset)
  answers the 400 it answers today, `unsupported_content_type`.
  `/v1/models` lists `input_modalities: ["text","image"]` for a model
  that has one.
- Images are accepted on `/v1/chat/completions` only. Batch lines and
  the MCP chat tool stay text only at first: a batch file would store
  the base64 at rest, which nothing else on the mesh does with customer
  content.
- Image bytes are never written to disk or to the request log.

**Coordinator (routing).** A request with an image is eligible only on
nodes whose `ModelState` for the model is `ready` with `image_input`
set. With none, the request ends as a cold or warming model does today.
Everything else about `Route` is unchanged, the three attempt clocks
included.

**Node.** A daemon sets `image_input` when the loaded instance was
started with the projector. On a dispatch whose messages have `parts` it
passes them to the runtime as OpenAI content parts (text, and
`image_url` with a `data:` URL it builds from `data` and `mime`). If it
is sent an image for an instance without a projector (a race with an
unload and reload), it declines with the routing reason
`model-not-ready`, which costs nothing the first time.

**Billing.** Decided in docs#39: image tokens are prompt tokens. The
runtime reports them in `Usage.prompt_tokens` and they are charged at
the model's class input rate; there is no image term in the ledger.
Payout needs no change either: `ledger.NodePayout` has been a share of
the whole charge, prompt tokens included, since the pricing
reconciliation.

## Trust

**Usage bound.** The control plane bounds the prompt tokens a node may
report from the size of the prompt (`trust.PromptBound`). An image adds
prompt tokens that its text does not account for, so the bound grows
per image by

    max(2048, ceil(width * height / 196)) tokens

196 is a 14 x 14 pixel patch, the usual vision-tower patch before any
merging, so a real count is at or below it; 2048 covers models that
resize every image up to a fixed grid. It is a ceiling for the cross-check, not a price: billing is
what the node reports, clamped to the bound. `width` and `height` come
from the gateway, which the node cannot influence.

**Canaries.** Decided 2026-09-12: a canaried request is re-run on a
reference node with its images, so vision is not an unverified path.
Fingerprint challenges stay text only. Two consequences for the
coordinator's implementation, stated here because they follow from the
size of the field:

- A served request's messages are held for the trust job. With images
  that can be 40 MB per request, so the image bytes are kept only for a
  request that was sampled for a canary, and dropped at once otherwise.
- The reference node must itself report `image_input` for the model.

## Message size

gRPC refuses a message over 4 MiB by default. A request may now carry
up to 40 MB of image bytes, so three limits rise together, to 64 MiB:

- the coordinator's `ControlService` server (receives `RouteRequest`),
- flockd's tunnel client (receives `DispatchRequest`),
- the gateway's ingress body size (base64 inflates 40 MB to about 54 MB).

A daemon that predates this note keeps the 4 MiB limit, which is one
more reason it must never be sent an image; `image_input` guarantees it.

## Compatibility

- **Old daemon, new coordinator.** It never sets `image_input`, so it is
  never sent a message with `parts`. Text requests are byte-identical.
- **New daemon, old coordinator.** `image_input` is ignored; no request
  carries `parts`.
- **Old gateway, new coordinator** (mid-deploy): no request carries
  `parts`.
- **Catalog.** Adding an `mmproj` entry to a model that nodes already
  hold as a single file does not reach them by itself: a daemon before
  the release that reports `image_input` sees the file it has as a cache
  hit and never fetches the projector, so the model stays text only
  there (and, reporting no `image_input`, is never sent an image). The
  release that reports `image_input` fetches just the projector and moves
  the weights it already verified into the multi-file layout, without
  downloading them again (flockd `models.Manager.extend`). Promote the
  catalog after that release is on the nodes. (An earlier version of
  this note said nodes would download the model again; they would not.)

No version gate is needed: the capability is reported, not inferred from
`daemon_version`.

## Addendum, 2026-11-29: transparent images

`ImagePart.data` is still the file's bytes as the customer sent them.
What a node hands its runtime differs in one case, from flockd v0.9.10:
a PNG with transparency (an alpha channel or a `tRNS` chunk, with at
least one pixel that is not opaque) is drawn onto white and passed on as
an opaque PNG of the same size.

Why: llama-server decodes to three channels and drops the fourth, so a
transparent pixel becomes the colour stored under it, usually black.
Dark text on a transparent background reached the model as black on
black; `qwen3.6-35b-a3b` called such an image "completely black" and
read the same picture correctly once flattened (checked 2026-11-29).
White is the background such images are made for and the one viewers
give them.

It is done on the node, not the gateway: flattening means decoding the
image, and the note above keeps decoding (and a decompression bomb's
memory) off the gateway.

**Trust.** For such an image a daemon before v0.9.10 and one after give
their runtimes different pixels, so two honest nodes can answer
differently. A canary for a request that carries a possibly transparent
PNG therefore uses a reference on the judged node's side of v0.9.10, and
is skipped when there is none (control-plane `comparableDaemons`). The
coordinator decides "possibly transparent" from the PNG header and chunk
list, without decoding.

## Rejected alternatives

- **Replace `content` with a oneof.** Not additive; every existing
  reader and every signed text dispatch would change.
- **`repeated bytes images` on `ChatMessage`, text stays in `content`.**
  Loses where in the text each image goes, which the models use.
- **Carry a URL and let the node fetch it.** A node learns a customer
  URL and makes requests on the customer's say-so; ruled out by SPEC
  §2.1 and by the 2026-09-12 decision.
- **A blob store with a reference on the wire.** Avoids large messages,
  but puts customer images at rest in the control plane and adds a fetch
  path from every node. Reconsider only if 64 MiB messages prove to be a
  problem in practice.
- **Gate on `daemon_version`** (as decision models do). A version says
  what the binary can do, not whether this instance was loaded with its
  projector; the node knows, so it says.
