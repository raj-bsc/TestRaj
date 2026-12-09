# 05 — Change Advisory Board and Emergency Changes

This chapter defines the governance body that approves changes — the Change Advisory Board
(CAB) — its standard operation, and the deliberately narrow emergency path that lets a
change proceed ahead of a full board review while preserving after-the-fact accountability.
Governance sits on top of the SIA: the assessment judges security impact; the board judges
whether the organisation accepts the change given that impact and the operational need.

## The Change Advisory Board

The CAB is a standing body of authorised members who collectively hold the authority to
approve changes to Governed Systems. Membership, quorum, and voting rules are defined by
policy and consumed by the Platform; the Platform records who exercised authority, not who is
notionally entitled to.

**REQ-CAB-001 (MUST).** A Change Record MUST reach APPROVED only through a recorded CAB
approval or a recorded emergency authorisation. There is no third path, and in particular no
implicit or default approval exists: silence never approves a change.

**REQ-CAB-002 (MUST).** A standard CAB approval MUST satisfy the quorum rule in force at the
time of the decision. The Platform MUST record which members participated, the role in which
they participated, their individual dispositions, and the enclave-local or connected-side
time of the decision.

**REQ-CAB-003 (MUST).** Each CAB approval MUST be bound to the digest of the assessed change
content and to the SIA signoff it relied on, so the approval cannot later be attached to a
different change or a different assessment.

**REQ-CAB-004 (MUST).** The CAB decision MUST be self-contained evidence: it MUST be
verifiable from preserved artefacts alone, consistent with the evidence philosophy of the
corpus, without reference to any live system.

**REQ-CAB-005 (SHOULD).** The Platform SHOULD present each change to the board as a concise,
comparable package — content summary, SIA classification and reasoning, affected systems,
related open findings — so that decisions are made on consistent information rather than on
whatever a presenter happens to recall.

## Standard cadence

**REQ-CAB-006 (SHOULD).** The CAB SHOULD meet on a published cadence, and the Platform SHOULD
maintain, for each scheduled session, the set of Change Records queued for decision so that
no submitted-and-assessed change is lost between sessions.

**REQ-CAB-007 (MUST).** A change that is not decided in a session MUST remain in ASSESSED and
MUST carry forward to the next session with its SIA intact, unless the content has changed,
in which case `REQ-LC-003` forces re-assessment.

## The emergency path

The emergency path exists for the rare change that genuinely cannot wait for the next
scheduled board — typically a change required to contain an active security exposure. It
changes the **timing and composition** of governance approval, never the existence of an
SIA and never the after-the-fact accountability.

**REQ-CAB-008 (MUST).** An emergency authorisation MUST still be preceded by an SIA
(`REQ-SIA-001`). The emergency path compresses governance, not assessment. A change with no
SIA cannot be emergency-authorised.

**REQ-CAB-009 (MUST).** An emergency authorisation MUST be granted by a defined emergency
authority (for example, a designated senior member or a reduced emergency quorum) specified
by policy. The Platform MUST record who authorised it, in what role, at what time, and the
explicit justification for using the emergency path rather than the standard cadence.

**REQ-CAB-010 (MUST).** The emergency path MUST NOT be available for changes classified
high-impact by their SIA unless the emergency authority explicitly accepts that elevated
risk and records that acceptance. The system must make the operator and authority
consciously acknowledge that they are fast-tracking a high-impact change.

**REQ-CAB-011 (MUST).** Every emergency authorisation MUST be subject to mandatory
retrospective review by the full CAB at its next scheduled session. The Platform MUST place
the change on the next session's agenda automatically and MUST record the board's
retrospective finding (endorse, endorse-with-conditions, or censure) against the change.

**REQ-CAB-012 (MUST).** The retrospective review MUST be recorded even if it merely endorses
the emergency decision. An emergency authorisation whose retrospective review is never
recorded is an open accountability gap and MUST be surfaced as an outstanding condition
against the Governed System and the authorising Actor.

**REQ-CAB-013 (SHOULD).** The Platform SHOULD track the rate of emergency authorisations and
surface it to governance, because a rising emergency rate usually signals that the standard
cadence is too slow or that the emergency path is being misused, both of which are
governance problems rather than technical ones.

## Interaction with the air gap

**REQ-CAB-014 (MUST).** Where an approval or emergency authorisation must reach operators
inside the enclave to permit deployment, it MUST travel as an artefact in a verified Capture
Bundle, or be pre-staged for one-way enclaves per `REQ-CAP-018`. The governance decision
itself is made from captured artefacts and never requires a live connection into the enclave.

**REQ-CAB-015 (MUST).** Because deployment may lag approval by days, the Platform MUST allow
the CAB to attach conditions to an approval that the deploying operator MUST acknowledge at
deployment time — for example, "deploy only if the pre-deployment observed state still
matches the assessed baseline." Such conditions are evidence and are retained with the
approval.

## Separation of duties

**REQ-CAB-016 (MUST NOT).** An Actor MUST NOT provide the governance approval for a change
for which they authored the content or recorded the SIA signoff, except under a recorded,
time-boxed waiver. Separation between authoring, assessing, and approving is a core control
of the Platform, and the emergency path narrows who approves but never collapses these three
roles into one person.

The board's decision, recorded as durable evidence, is what authorises deployment; the next
chapter specifies how that deployment is carried out and proven.
