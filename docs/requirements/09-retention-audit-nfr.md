# 09 — Retention, Audit, and Non-Functional Requirements

This chapter specifies the cross-cutting non-functional requirements that bind the whole
Platform together: how long evidence is kept, how its integrity and immutability are
guaranteed, how the audit trail is constructed, and the performance, availability, capacity,
and security envelopes within which every functional capability must operate. The functional
chapters describe what the Platform does; this chapter describes the qualities everything it
does must have. Where a functional requirement and a non-functional requirement appear to
conflict, the non-functional envelope is binding unless an explicit, recorded exception is
granted.

## Retention

The Platform's value depends on evidence being available long after the events it records.
An assessment, an approval, a verification, or a rejected bundle may be examined years later
by an auditor or an incident responder, and by then the originating system may be gone.

**REQ-NFR-001 (MUST).** The Platform MUST retain every Change Record and all of its
associated evidence — capture bundles' manifests, SIA signoffs, CAB and emergency decisions,
deployment records, verification evidence, and finding dispositions — for the full retention
period defined by the records-management authority, which MUST be no shorter than the longest
applicable regulatory obligation on the systems governed.

**REQ-NFR-002 (MUST).** Retention applies to rejected and quarantined artefacts as well as
successful ones. A rejected Capture Bundle (`REQ-CAP-011`), a withdrawn change, and a
censured emergency authorisation are all evidence and MUST be retained, not purged.

**REQ-NFR-003 (MUST).** Superseded baselines MUST be retained for the life of their Governed
System plus the retention period, so the complete baseline lineage can always be
reconstructed and any historical state proven.

**REQ-NFR-004 (MUST NOT).** The Platform MUST NOT permit deletion of retained evidence before
its retention expiry by any routine operation. Expiry-driven disposal, when it occurs, MUST
itself be a recorded, attributable, and authorised event.

## Audit trail and immutability

**REQ-NFR-005 (MUST).** The Platform MUST maintain an append-only audit trail of every
security-relevant event: lifecycle transitions, signoffs, approvals, bundle seals and
receipts, rejections, finding dispositions, and evidence disposals. Each entry MUST carry the
Actor, Role, time, and the artefact it concerns (the three-part attribution of `01-domain-model.md`).

**REQ-NFR-006 (MUST).** Audit entries MUST be tamper-evident. The trail MUST be constructed
so that altering or removing a past entry is detectable — for example by chaining each entry
to a digest of its predecessor — so that the integrity of the whole trail can be verified
from preserved material alone.

**REQ-NFR-007 (MUST).** The audit trail MUST be independently verifiable: a reviewer with the
trail and the relevant signing identities MUST be able to confirm its integrity and the
authenticity of its entries without trusting the running Platform. This is the evidence-over-
assertion principle applied to the audit trail itself.

**REQ-NFR-008 (MUST).** Because events occur on both sides of the gap and are reconciled after
transfer, the audit model MUST record enclave-local times as enclave-local and connected-side
times as connected-side, never silently normalising one to the other, so that the true
ordering and provenance of events is preserved despite the lack of live clock synchronisation.

## Availability and continuity

**REQ-NFR-009 (MUST).** The connected-side services of the Platform MUST meet the availability
target set for a controlled-infrastructure system, and planned maintenance MUST NOT destroy
in-flight Change Records or pending evidence awaiting ingestion.

**REQ-NFR-010 (MUST).** The enclave-side capabilities — capture, seal, deploy, verify — MUST
function with no dependency on connected-side availability. An operator inside the enclave
MUST be able to complete a capture or a deployment regardless of whether the connected side
is reachable, because it never is.

**REQ-NFR-011 (MUST).** Loss of the connected side MUST NOT cause loss of evidence already
captured inside the enclave. Enclave-side evidence persists locally until it is sealed and
carried out, and a connected-side outage merely delays ingestion, never destroys the record.

**REQ-NFR-012 (SHOULD).** The Platform SHOULD support recovery of its connected-side state
from retained evidence, so that even a catastrophic loss of the operational store can be
rebuilt from the immutable audit trail and retained artefacts.

## Performance and capacity

**REQ-NFR-013 (MUST).** Integrity verification of a received Capture Bundle MUST complete
within a bounded time proportional to bundle size, so that ingestion of a routine transfer
does not become an operational bottleneck. The bound is set per deployment but MUST be
published and tested.

**REQ-NFR-014 (MUST).** The Platform MUST size its evidence storage for the full retention
period at projected change volumes, including the overhead of retaining rejected and
superseded artefacts, so that retention obligations never force premature disposal for want
of capacity.

**REQ-NFR-015 (SHOULD).** Correlation of a newly disclosed vulnerability across all Governed
Systems' baselines (`REQ-VUL-001`) SHOULD complete quickly enough to support timely security
response, since the whole point of the capability is to answer "are we affected?" without
delay.

**REQ-NFR-016 (SHOULD).** Interactive operations an operator performs inside the enclave
(initiating a capture, confirming a deployment) SHOULD respond promptly on modest enclave
hardware, because enclave visits are time-boxed and an operator should never be left waiting
on the tooling.

## Security of the Platform itself

**REQ-NFR-017 (MUST).** All signing material used to seal bundles and record signoffs MUST be
protected to a standard commensurate with the authority it confers, and its provisioning,
rotation, and revocation MUST themselves be auditable events.

**REQ-NFR-018 (MUST).** The Platform MUST enforce least privilege across Roles: an Actor MUST
be able to perform only the actions their Role authorises, and separation-of-duties
constraints (author vs assess vs approve) MUST be enforced by the Platform, not merely by
policy (`REQ-SIA-010`, `REQ-CAB-016`).

**REQ-NFR-019 (MUST).** All actions MUST be attributable to a named Actor via the external
identity authority; the Platform MUST NOT provide any anonymous or shared-identity path to a
security-relevant action.

**REQ-NFR-020 (MUST).** The Platform MUST fail safe: when it cannot verify integrity, confirm
authority, or complete an evidential step, it MUST refuse the action and surface the failure
rather than proceeding on an optimistic assumption. This is the fail-visible principle made
binding across every capability.

## Portability and longevity of evidence

**REQ-NFR-021 (MUST).** Retained evidence MUST be stored in formats that remain readable and
verifiable for the full retention period, independent of any particular vendor tool, so that
a reviewer years hence is not defeated by an obsolete proprietary format.

**REQ-NFR-022 (SHOULD).** The Platform SHOULD periodically re-verify a sample of retained
evidence against its recorded digests and audit chain, so that silent storage corruption is
detected long before the evidence is actually needed.

## Scalability and growth

**REQ-NFR-023 (MUST).** The Platform MUST scale with the number of Governed Systems and
Enclaves without a redesign. Adding an enclave MUST be an operational configuration activity,
not a change to the Platform's core data model, so that growth in the governed estate does
not periodically force re-engineering.

**REQ-NFR-024 (SHOULD).** Evidence storage SHOULD support tiering, so that older retained
material can move to lower-cost, slower media while remaining verifiable and retrievable
within a defined access time. Tiering MUST NOT weaken the immutability or tamper-evidence
guarantees of `REQ-NFR-004` through `REQ-NFR-007`.

## Interoperability and dependencies

**REQ-NFR-025 (MUST).** The Platform's dependence on external authorities — the identity
authority, the records-management authority, the physical-security custody regime, and the
signing-material provisioning process — MUST be made explicit, and the Platform MUST degrade
visibly rather than silently when any of them is unavailable. A missing custody record or an
unreachable identity authority is a fail-visible condition, not a silent default.

**REQ-NFR-026 (SHOULD).** Where the Platform ingests external data sets (vulnerability
intelligence, custody logs), it SHOULD validate their structure and provenance on ingestion
and reject malformed inputs rather than allowing them to corrupt downstream correlation or
attribution.

## Usability and operability

**REQ-NFR-027 (MUST).** Error messages and state reports presented to operators MUST be
unambiguous about the current state of data and the safe next action (reinforcing
`REQ-CAP-023`). A confusing message that leads an operator to retry an unsafe step is a defect,
not merely a cosmetic issue, because across the gap mistakes are expensive to unwind.

**REQ-NFR-028 (SHOULD).** The Platform SHOULD provide operators with a clear, offline-usable
view of what work is outstanding on their next enclave visit — captures to take, approved
changes to deploy, verification evidence to carry out — so that scarce in-enclave time is used
efficiently.

## Maintainability of the Platform

**REQ-NFR-029 (MUST).** Changes to the Platform itself MUST be governed with at least the same
rigour the Platform imposes on the systems it governs, because a defect in the Platform
undermines the assurance of every Governed System at once. Platform releases are configuration
items and carry their own change records and evidence.

**REQ-NFR-030 (SHOULD).** The Platform SHOULD be instrumented so that the health of its own
evidence pipeline — ingestion backlog, verification failure rate, overdue drift checks,
unrecorded emergency retrospectives — is observable to its operators, since these are the
leading indicators of eroding assurance.

These non-functional requirements are the envelope. Every functional requirement in the
earlier chapters is implicitly qualified by them, and the traceability appendix that follows
records how each requirement — functional and non-functional alike — is driven and verified.
