---
name: wake-triage
description: Load when the current wake drain reports a signal, stale worker, check or heartbeat.
user-invocable: false
metadata:
  internal: true
---

- `bin/fm-classify-lib.sh` owns `paused:` waits versus actionable `blocked:` events and keyed open and resolved semantics.

Handle actionable wakes:

1. `signal:` read the listed events; reconcile state only where action depends on it.
2. `stale:` inspect the recorded endpoint; load `stuck-crewmate-recovery` for a stopped, looping, confused or unresponsive worker. A deep-inspection reason also needs current-state and validation-log checks.
3. `check:` act on the named poll result: merges, contribution signals, Relay events, process-to-event results, captain inbox notes. Ack a handled note with `bin/fm-inbox.sh drain --ack <id>`; publish a durable answer with `bin/fm-inbox.sh reply <id>`. `check: secondmate <id> auto-relaunched` is a finished recovery: reconcile, do not relaunch; a repeat or paused-bound wake means diagnose why it keeps exiting.
4. `heartbeat:` review the fleet from the structured view, reconcile suspicious tasks and PR state, update the backlog.

- Load `bearings` on a contributions check wake or when filing work linked to an upstream issue. On a merged-PR wake for a cloned project, refresh its clone through guarded fleet sync.
- At a Relay-linked milestone or terminal state, load `fmx-respond`; before terminal teardown use its promised-final reconciliation if a typed public commitment exists, else post the final follow-up.
