# 03 — Change Lifecycle States and Transitions

This chapter defines the state machine that every Change Record moves through, the guard
conditions on each transition, and who may trigger them. The lifecycle is deliberately
strict: in an air-gapped setting you cannot rely on catching mistakes with a quick live
fix, so the states and their guards are the primary mechanism for preventing a change from
advancing before it is ready.

## States

A Change Record occupies exactly one state at any time. The defined states are:

- **DRAFT** — the record is being authored. Content may change freely. It is not yet visible
  to assessors or the board.
- **SUBMITTED** — the requester has declared the record complete and submitted it for
  assessment. Content is now frozen except through explicit rework.
- **ASSESSED** — a Security Impact Assessment signoff has been recorded (see `04-sia-signoff.md`).
- **APPROVED** — a governance approval has been recorded (standard CAB approval, or an
  emergency authorisation per `05-cab-emergency.md`).
- **DEPLOYED** — the change has been applied inside the enclave and deployment evidence has
  been captured.
- **VERIFIED** — post-deployment verification has confirmed the change landed as approved
  (see `06-deployment-verification.md`).
- **CLOSED** — the record is complete; its baseline is now the current approved baseline and
  all evidence is retained.
- **REJECTED** — the record was declined at assessment or approval and will not proceed.
- **WITHDRAWN** — the requester or owner withdrew the record before approval.

## Transitions and guards

**REQ-LC-001 (MUST).** A Change Record MUST begin in DRAFT and MUST reach CLOSED, REJECTED,
or WITHDRAWN as a terminal state. No other states are terminal.

**REQ-LC-002 (MUST).** DRAFT → SUBMITTED is permitted only when the record contains all
mandatory content: affected CIs, prior approved state, proposed new state, rationale, and
target Governed Systems. The Platform MUST reject submission of an incomplete record and
state precisely what is missing.

**REQ-LC-003 (MUST).** SUBMITTED → ASSESSED requires a valid SIA signoff bound to the exact
submitted content. If the content changes after assessment, the assessment is invalidated
and the record returns to SUBMITTED.

**REQ-LC-004 (MUST).** ASSESSED → APPROVED requires a governance approval appropriate to the
change's risk classification. A change assessed as high-impact MUST NOT be approved by the
emergency path except under the explicit conditions in `05-cab-emergency.md`.

**REQ-LC-005 (MUST).** APPROVED → DEPLOYED requires that the approved change content has
crossed the gap in a verified Capture Bundle and that the deploying Actor holds the Enclave
Operator role. A change MUST NOT be deployed from unverified artefacts.

**REQ-LC-006 (MUST).** DEPLOYED → VERIFIED requires post-deployment verification evidence
that has itself crossed the gap and been integrity-checked. A record MUST NOT be marked
VERIFIED on the strength of an operator's unverified assertion alone.

**REQ-LC-007 (MUST).** VERIFIED → CLOSED is permitted only when the new baseline has been
recorded in the system's baseline lineage and all evidence has been committed to retention.

**REQ-LC-008 (MUST).** A record MAY move to REJECTED from SUBMITTED, ASSESSED, or APPROVED
by the appropriate authority, and the rejection MUST carry an attributable reason. A record
MAY move to WITHDRAWN from DRAFT, SUBMITTED, or ASSESSED by the requester or owner.

## Rework

**REQ-LC-009 (MUST).** When a record is returned for rework, the Platform MUST preserve the
prior assessment and approval artefacts as historical evidence rather than deleting them;
they are marked superseded, not erased. The reworked record re-enters the lifecycle at
SUBMITTED and MUST obtain fresh signoffs.

**REQ-LC-010 (MUST NOT).** The Platform MUST NOT allow a signoff captured against one version
of the content to satisfy a transition for a different version. Signoffs are bound to content
digests and do not carry forward across edits.

## Attribution and timing

**REQ-LC-011 (MUST).** Every transition MUST be recorded as an auditable event carrying the
triggering Actor and Role, the enclave-local or connected-side time as appropriate, the from-
and to-states, and a reference to the artefact that justified the transition.

**REQ-LC-012 (MUST).** Because deployment and verification occur inside the enclave while
assessment and approval may occur on the connected side, the lifecycle MUST tolerate
arbitrary delay between APPROVED and DEPLOYED. An approval does not expire merely because
time has passed, but see `05-cab-emergency.md` for risk-reassessment triggers.

## Visibility

**REQ-LC-013 (SHOULD).** The Platform SHOULD present, for any Governed System, the set of
Change Records currently in flight and their states, so that an operator planning an enclave
visit knows exactly which approved changes are awaiting deployment and which deployed changes
await verification evidence to be carried back out.

The lifecycle is the backbone the remaining functional chapters attach to: assessment at
SUBMITTED → ASSESSED, governance at ASSESSED → APPROVED, deployment and verification at
APPROVED → DEPLOYED → VERIFIED, and retention at CLOSED.
