# Design note: the testbed tier (2026-12-31)

Additive changes to `flock/types/v1/types.proto` and
`flock/control/v1/control.proto`: one enum value, two fields, one RPC and
its two messages. No field is renumbered or removed, and nothing changes
in `flock/tunnel/v1`.

## Why

We load test the mesh with real nodes. A heavy run fills the nodes it
uses, and must not slow down or displace customers' requests, or run on
machines whose operators have not agreed to it. Until now a tier was only a
property of a request: the coordinator worked out from a node's standing
whether it may serve `verified` or `private`, and every node served `open`.
There was no way to set a node aside.

## What changes

- **`Tier.TIER_TESTBED`.** The tier of a load test's requests. It is not a
  privacy level and does not rank above or below the others.
- **`NodeSummary.tiers`.** The tiers a node belongs to, stored with the
  node.

  | List | Serves |
  |---|---|
  | `OPEN` (the default) | customers, as before |
  | `OPEN`, `TESTBED` | customers and load tests |
  | `TESTBED` | load tests only |

  `VERIFIED` and `PRIVATE` are never in the list. Whether a node may serve
  those is still worked out from its standing, and it needs `OPEN` as well.
- **`SetNodeTiers`.** Replaces a node's list. Ops tooling only. The call
  takes the whole list rather than adding or removing one tier, so a
  repeated call is harmless and the result does not depend on what was
  there before.
- **`FleetStatusRequest.tier`.** Demand and capacity for one tier, so a
  load test does not show up in the figures customers see.

## Why a list and not a flag

A flag would be enough for load tests. The list costs the same on the wire
and leaves room for another reserved fleet later, without a second field
that has to be combined with the first.

## What it does not change

- **Trust.** A node in `TESTBED` is checked and judged as before. Being our
  own hardware (first-party) is a separate property.
- **Nodes.** A dispatch does not say which tier it is for, and the daemon
  is not told which tiers its node belongs to. flockd needs no change.

## Compatibility

- **Old coordinator, new gateway.** The coordinator does not know
  `TIER_TESTBED` and does not refuse it, so **the coordinator must be
  deployed before any gateway that sends it**. From this version on the
  coordinator refuses a tier it does not know with `InvalidArgument`, so
  a later tier will not depend on the order.
- **New coordinator, old gateway.** Nothing sends the new tier. A node set
  to `TESTBED` alone gets no work.
- **Old coordinator, new admin tool.** `SetNodeTiers` answers
  `Unimplemented`, and `NodeSummary.tiers` is empty, which reads as `OPEN`.
- `buf breaking` is clean.

## Where it lands

- proto: this note, `types.proto`, `control.proto`, `gen/`.
- control-plane: the stored list, routing, placement and demand, the
  gateway's check of who may use the tier, and an admin command.
- flockd, desktop, app: nothing.
