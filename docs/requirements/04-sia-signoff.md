# 04 — Security Impact Assessment and Signoff

This chapter specifies how each Change Record is assessed for security impact and how the
resulting decision is recorded so that it remains verifiable long after the fact, including
when the assessor and the Governed System were never online at the same moment.

## What an SIA is

A Security Impact Assessment (SIA) is a reasoned judgement, by an authorised Security
Assessor, of how a proposed change affects the security posture of the target Governed
Systems. It is not a checkbox. The assessment produces a classification of impact, a
record of the reasoning behind it, and the evidence the assessor relied on.

**REQ-SIA-001 (MUST).** Every Change Record MUST receive an SIA before it may leave the
SUBMITTED state. There is no path to approval that bypasses assessment, including the
emergency path, which defers the timing of governance approval but never the SIA itself.

**REQ-SIA-002 (MUST).** An SIA MUST classify the change's security impact into a defined
scale (for example: negligible, low, moderate, high) using published criteria, so that two
assessors applying the criteria to the same change would reach the same classification.

**REQ-SIA-003 (MUST).** The SIA MUST record the assessor's reasoning in enough detail that a
reviewer, months later and without access to the enclave, can understand why the
classification was chosen and what evidence supported it.

## Inputs to the assessment

**REQ-SIA-004 (MUST).** The assessor MUST base the SIA on the exact submitted change content,
identified by digest, together with the current approved baseline of each target system. The
SIA MUST reference these inputs by digest so the assessment can be re-performed against
identical inputs.

**REQ-SIA-005 (MUST).** Where the assessment depends on data that crossed the gap (for
example an observed-state snapshot), that data MUST have passed the integrity and provenance
gates of `02-air-gapped-capture.md`. An SIA built on unverified inputs is itself invalid.

**REQ-SIA-006 (SHOULD).** The Platform SHOULD surface to the assessor any open vulnerability
findings (`08-vulnerability-assessment.md`) and any outstanding drift findings
(`07-monitoring-drift.md`) against the target systems, because a change interacts with the
state those findings describe.

## The signoff

A signoff is the recorded, attributable act that concludes the assessment.

**REQ-SIA-007 (MUST).** An SIA signoff MUST be cryptographically bound to the digest of the
assessed change content, so that it cannot be silently transferred to a different version of
the change. If the content changes, the signoff is void and a fresh assessment is required
(consistent with `REQ-LC-010`).

**REQ-SIA-008 (MUST).** The signoff MUST record the assessing Actor, the Security Assessor
role in force at the time, the classification reached, and the time of signoff. All four are
mandatory; a signoff missing any of them is incomplete and MUST be rejected by the Platform.

**REQ-SIA-009 (MUST).** The signoff MUST be self-contained and verifiable from preserved
evidence alone: a reviewer with the signoff, the signing identity, and the assessed artefact
MUST be able to confirm the signoff is genuine and unaltered without querying any live
system.

**REQ-SIA-010 (MUST NOT).** The Platform MUST NOT permit an Actor to record an SIA signoff
for a change they themselves authored. Separation between authoring and assessing is a
standing control; a waiver requires explicit, recorded CAB authorisation.

## Asynchronous and cross-gap assessment

**REQ-SIA-011 (MUST).** The SIA process MUST function when the assessor works on the
connected side using artefacts that were captured inside the enclave and carried out across
the gap. The assessor never needs live access to the Governed System; the captured artefacts
are the system of record for the assessment.

**REQ-SIA-012 (MUST).** When assessment outputs must reach the enclave (for example to inform
operators), they MUST be delivered as artefacts in a Capture Bundle, or, for one-way
enclaves, pre-staged per `REQ-CAP-018`. The assessment itself never requires a live reply
from the enclave.

## Re-assessment

**REQ-SIA-013 (MUST).** If, between APPROVED and DEPLOYED, a new vulnerability finding or
drift finding materially changes the security context of a target system, the Platform MUST
flag the Change Record for re-assessment. Whether re-assessment is mandatory before
deployment depends on the impact classification and is governed by `05-cab-emergency.md`.

**REQ-SIA-014 (SHOULD).** The Platform SHOULD retain superseded SIAs as historical evidence
when a change is re-assessed, so the full assessment history of a change is reconstructable.

The SIA and its signoff are the security conscience of the lifecycle; the governance chapter
that follows decides, on top of the SIA, whether the organisation accepts the change.
