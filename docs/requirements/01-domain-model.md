# 01 — Domain Model and Ubiquitous Language

This document is the dictionary for the entire corpus. Every other chapter uses the terms
defined here with exactly the meaning given here. Where the organisation historically used a
word loosely, this chapter fixes a single meaning and flags the discarded senses so they do
not creep back in. If you find a term used in a later chapter that is not defined here, that
is a defect in this document and should be raised as such.

## Why a ubiquitous language matters here

In a connected environment, ambiguity in terminology is usually self-correcting: people see
the live system, point at the same screen, and converge. Across an air gap there is no
shared screen. An assessor on the connected side and an operator in the enclave may be
discussing the same change weeks apart, through the medium of a sealed bundle and a written
record. If "baseline" means the approved target to one and the last-observed state to the
other, the mismatch may not surface until an audit years later. The language therefore has
to be precise and shared, and it has to be written down.

## Core entities

### Configuration Item (CI)
A Configuration Item is any discrete element of a governed system whose state the Platform
tracks and controls: a file, a package, a service definition, a kernel parameter, an access
policy. A CI has an identity that is stable across changes (so its history can be followed)
and a state that changes over time. Not everything on a system is a CI; only elements
brought under governance are. The set of CIs for a system is itself defined by that system's
baseline.

### Governed System
A Governed System is a single host or logical system inside an enclave that has been
enrolled under the Platform. Enrolment establishes its initial baseline and its membership
of an enclave. A system that has not been enrolled is outside the Platform's remit, and the
Platform makes no claims about it.

### Enclave
An Enclave is an isolated environment with no routine network path to the connected side.
All data exchange with an enclave happens by physical transfer of approved media. An enclave
has a classification that governs which transfer media are permitted and whether transfer is
bidirectional or one-way. Every Governed System belongs to exactly one Enclave.

### Baseline
A Baseline is the **approved** target state for the complete set of CIs on a Governed
System at a point in its history. It is the answer to "what should this system look like?",
not "what does it look like right now?". A baseline is immutable once approved: applying a
change does not edit the old baseline, it produces a new baseline that supersedes it. The
ordered sequence of baselines for a system is its baseline lineage. The distinction between
the approved baseline and the observed state is fundamental; conflating them is the single
most common and most dangerous terminology error, and the word "baseline" MUST NOT be used
for observed state anywhere in the corpus.

### Observed State
The Observed State is the actual configuration of a Governed System's CIs as captured at a
specific moment by a capture operation inside the enclave. It is a snapshot, timestamped and
attributable, and it may or may not match the system's current approved baseline. The
comparison of Observed State against approved Baseline is what produces drift findings
(see `07-monitoring-drift.md`).

### Change Record
A Change Record is the central unit of work in the Platform. It represents a single proposed
transition from one approved baseline to the next for one or more Governed Systems. It
carries the proposed change content, the rationale, the security impact assessment, the
approvals, and ultimately the verification evidence. A Change Record moves through the
lifecycle defined in `03-change-lifecycle.md`. Every artefact in the Platform ultimately
hangs off a Change Record.

### Capture Bundle
A Capture Bundle is the sealed, tamper-evident container in which change or verification
data crosses the air gap. It aggregates one or more artefacts (change content, observed-
state snapshots, assessment inputs, verification evidence), binds them to a manifest, and
seals the whole with integrity and provenance information. The Capture Bundle is the only
sanctioned vehicle for crossing the gap, and its structure is specified in
`02-air-gapped-capture.md`.

### Manifest
A Manifest is the signed inventory inside a Capture Bundle. It lists every artefact in the
bundle, each artefact's cryptographic digest, the bundle's origin, the responsible actor,
and the enclave-local time of sealing. Verifying a bundle means, at minimum, confirming that
every artefact matches its manifest digest and that the manifest's signature is valid.

### Signoff
A Signoff is a recorded, attributable act of approval or assessment by a named Actor in a
named Role, bound cryptographically to the exact artefact it concerns. A signoff is not a
flag in a database; it is a self-contained, verifiable assertion that survives independently
of the system that produced it. Signoffs are the atoms of accountability throughout the
Platform.

### Actor and Role
An Actor is a named individual known to the external identity authority. A Role is a named
bundle of authority (for example, Change Requester, Security Assessor, CAB Member, Enclave
Operator). An Actor holds one or more Roles. The Platform records decisions against the
(Actor, Role) pair in force at the moment of the decision, so that later role changes do not
rewrite history.

### Finding
A Finding is a discrete, assessable observation produced by the Platform: a drift finding
(observed state diverges from baseline) or a vulnerability finding (a known vulnerability
potentially affects a deployed baseline). A Finding has a severity, a status, and a required
disposition by an accountable Actor.

## Key relationships

- A **Governed System** belongs to exactly one **Enclave** and has exactly one current
  approved **Baseline**, plus an ordered lineage of superseded baselines.
- A **Change Record** targets one or more **Governed Systems** and, when deployed, produces
  a new **Baseline** for each.
- A **Change Record** accumulates one or more **Signoffs** (at minimum an SIA signoff and a
  governance approval) before it may be deployed.
- A **Capture Bundle** carries artefacts belonging to one or more **Change Records** across
  the gap and is described by exactly one **Manifest**.
- A **Finding** references exactly one **Governed System** and the **Baseline** against
  which it was raised.

## Deprecated and forbidden usages

The following usages have caused real confusion and are now forbidden in the corpus and in
derived artefacts:

- "Baseline" to mean observed or current live state. Use **Observed State**.
- "Approval" used as a mass noun for the overall go/no-go. Use **Signoff** for the
  individual act and name the specific signoff (SIA signoff, CAB approval).
- "Package" to mean the Capture Bundle. A package is a kind of CI; the transfer container is
  a **Capture Bundle**.
- "Scan" to mean either drift detection or vulnerability assessment interchangeably. These
  are distinct activities producing distinct Findings; name the one you mean.
- "The system" without qualification when both the Platform and a Governed System are in
  play. Say **the Platform** or name the Governed System.

## Identity, time, and attribution

Because actions are frequently reconstructed long after they occurred, three attributes are
attached to essentially every recorded act: **who** (the Actor and Role), **when** (the
enclave-local time, which the corpus always qualifies as enclave-local because it is not
live-synchronised with the connected side), and **against what** (the exact artefact
digest). Any recorded act missing one of these three is incomplete and cannot be relied upon
as evidence. This three-part attribution is assumed by every later chapter and is not
restated each time.

## Using this model

When reading any later chapter, substitute these precise definitions wherever the terms
appear. If a requirement seems ambiguous, the ambiguity is almost always resolved by
returning to the exact definition here. If it is not, the requirement is defective and the
defect should be raised against the owning chapter with a reference back to this model.
