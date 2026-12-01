# Design note: `ControlService.UnlinkNode` (2026-11-30)

Additive change to `flock/control/v1/control.proto`: one RPC and two
messages, no field renumbered or removed.

A node is linked to an operator when it enrolls with a claim code, and
until now nothing undid that: an operator who sold or retired a machine,
or an admin cleaning up, had no way to take a node off an operator's
account. `tera unenroll` only deletes the daemon's local credentials; the
control plane kept the node under its operator.

`UnlinkNode` is the server side of that:

- The durable `nodes.status` becomes `unlinked`. The row and its
  `operator_id` are kept, because requests, earnings and the self-dealing
  share are attributed to an operator through `nodes.operator_id`.
  Clearing it would rewrite who served what.
- The node leaves the live registry and its session is closed. Its Hellos
  and cert rotations are refused while it is unlinked; the daemon keeps
  redialing with its usual backoff and is refused each time.
- A fresh claim code (`tera login --claim-code <code>`) enrolls the same
  machine key again, for this operator or another, into probation.
  Enrollment now writes the new operator onto the existing row.
- A banned node is refused: unlinking it and claiming it again would
  launder the ban, which `Enroll` already refuses to do.
- `operator_id` on the request scopes the call to one operator. The
  operator console sets it to the signed-in operator; a node that is not
  theirs is reported as not found, the same answer an unknown id gets, so
  the call cannot be used to discover other operators' nodes. The admin
  console leaves it empty.
- Unlinking an already unlinked node succeeds and changes nothing, so a
  retried click is harmless.

The coordinator stays the only writer of node status; the gateway (operator
console) and the admin server both go through this RPC.
