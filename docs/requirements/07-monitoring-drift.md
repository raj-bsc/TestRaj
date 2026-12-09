# 07 — Monitoring and Configuration Drift

This chapter specifies how the Platform detects when a Governed System has drifted away from
its approved baseline. In a connected estate you poll continuously; across an air gap you
cannot. Drift detection here is therefore a scheduled, capture-based activity: an observed-
state snapshot is taken inside the enclave, carried out, and compared against the approved
baseline on the connected side.

## What drift is

Drift is any divergence between a Governed System's current Observed State and its current
approved Baseline for any governed CI. Drift is not inherently malicious — it may be an
accidental local edit, a failed deployment, or unauthorised tampering — but it is always a
loss of the known-good guarantee and must be surfaced.

**REQ-MON-001 (MUST).** The Platform MUST produce a drift finding for every CI whose Observed
State diverges from the approved Baseline at the time of a drift check. Each finding MUST
identify the CI, the expected state, the observed state, and the enclave-local time of the
snapshot.

**REQ-MON-002 (MUST).** Drift checks MUST operate on observed-state snapshots that have
passed the integrity and provenance gates of `02-air-gapped-capture.md`. A drift finding
derived from unverified input is itself unreliable and MUST NOT be raised as authoritative.

## Scheduling under the gap

**REQ-MON-003 (MUST).** Because systems cannot be polled live, drift detection MUST be driven
by scheduled observed-state captures. The Platform MUST track, per Governed System, when the
last drift-relevant snapshot was taken and MUST flag systems whose last snapshot is older
than the policy interval for their classification.

**REQ-MON-004 (SHOULD).** The Platform SHOULD distinguish "no drift detected as of the last
snapshot" from "drift status unknown because no recent snapshot exists." Conflating the two
would let a stale clean result masquerade as current assurance, violating the fail-visible
principle.

## Dispositioning findings

**REQ-MON-005 (MUST).** Every drift finding MUST be dispositioned by an accountable Actor as
one of: expected (explained by an in-flight or recently deployed change), unauthorised (to be
investigated and remediated), or accepted (a recorded, justified decision to tolerate it).
The disposition MUST be attributable and retained as evidence.

**REQ-MON-006 (MUST).** A drift finding attributed to an unauthorised change MUST trigger a
remediation path: either a new Change Record to restore the baseline, or a change to reconcile
the baseline to the observed state through normal governance. Drift MUST NOT be silently
absorbed by editing the baseline without an approved change.

**REQ-MON-007 (SHOULD).** The Platform SHOULD correlate drift findings against recently
deployed Change Records so that expected post-deployment differences are not repeatedly
re-raised as if they were unexplained.

## Reporting

**REQ-MON-008 (SHOULD).** The Platform SHOULD provide a per-enclave drift summary showing,
for each Governed System, its last snapshot time, open drift findings by severity, and
outstanding dispositions, so that governance can see at a glance where known-good assurance
has lapsed.

Drift findings feed back into assessment: an open drift finding is part of the security
context a later SIA must consider (`REQ-SIA-006`). Drift detection answers "is the system
still what we approved?"; the next chapter answers "is what we approved still safe?"
