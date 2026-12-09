# Air-Gapped Change Management & Configuration Compliance Platform — Requirements Index

> **Document set status:** Baselined for review · **Classification:** Internal — Controlled
> **Owning function:** Secure Infrastructure Engineering · **Review cadence:** Quarterly

This index is the authoritative entry point for the requirements corpus governing the
Air-Gapped Change Management & Configuration Compliance Platform (hereafter "the
Platform"). The Platform exists to capture, review, approve, deploy, and continuously
verify configuration changes across systems that have **no routine network path** to the
enterprise management plane. Because those systems operate inside a physically and
logically isolated enclave, every assumption that holds in a connected environment —
synchronous approvals, live telemetry, on-demand package fetches, just-in-time secret
retrieval — must be re-examined. These documents record the decisions we made, the
constraints that forced them, and the acceptance criteria that tell us when the Platform
is behaving correctly.

## How to read this corpus

The documents are ordered to be read front to back on a first pass, then used as
reference material thereafter. Earlier documents establish vocabulary and the shared
domain model; later documents assume that vocabulary without re-defining it. If you are
joining the programme, read `00-overview.md` and `01-domain-model.md` in full before
anything else. If you are implementing a specific capability, jump to the numbered chapter
that owns it, but expect to be referred back to the domain model for precise term
definitions.

Each requirement in the corpus carries a stable identifier of the form `REQ-<area>-<n>`,
for example `REQ-CAP-014` for the fourteenth capture requirement. Identifiers are never
reused: if a requirement is retired, its number is retired with it and the row is marked
`WITHDRAWN` in the traceability appendix. This discipline lets downstream artefacts —
test cases, design notes, audit evidence — reference a requirement without fear that its
meaning silently changed underneath them.

## The documents

### `00-overview.md` — Programme overview and guiding principles
Explains why the Platform exists, who its stakeholders are, the regulatory and operational
drivers behind it, and the handful of guiding principles that every other decision defers
to. It also sets out what is explicitly **out of scope**, which is often more valuable than
the scope statement itself. Read this to understand the shape of the problem before diving
into mechanics.

### `01-domain-model.md` — Domain model and ubiquitous language
Defines every noun and verb the rest of the corpus relies on: Change Record, Configuration
Item, Baseline, Enclave, Capture Bundle, Signoff, and so on. Where two teams historically
used the same word for different things, this document picks one meaning and records the
others as deprecated. Treat it as the dictionary for the entire programme.

### `02-air-gapped-capture.md` — Air-gapped capture and transfer
The heart of the Platform. Describes how a change is captured on the isolated side, sealed
into a tamper-evident bundle, carried across the air gap by approved physical media, and
ingested on the connected side without ever opening a network path. Covers integrity,
provenance, chain-of-custody, and the one-way data diode assumptions.

### `03-change-lifecycle.md` — Change lifecycle states and transitions
The state machine every change moves through, from `DRAFT` to `CLOSED`, including the
guard conditions on each transition and who is permitted to trigger them.

### `04-sia-signoff.md` — Security Impact Assessment and signoff
How each change is assessed for security impact (SIA), what evidence an assessor must
produce, and how signoffs are recorded so they remain verifiable after the fact — even
when the approver and the approved system were never online at the same moment.

### `05-cab-emergency.md` — Change Advisory Board and emergency changes
The governance body, its standard cadence, quorum rules, and the deliberately narrow
emergency path that allows a change to proceed ahead of a full board review while
preserving after-the-fact accountability.

### `06-deployment-verification.md` — Deployment and post-deployment verification
How an approved change is applied inside the enclave and how the Platform proves, with
evidence that survives the air gap, that the change landed exactly as approved.

### `07-monitoring-drift.md` — Monitoring and configuration drift
How the Platform detects when an enclave system has drifted away from its approved
baseline, given that it cannot be polled continuously from outside.

### `08-vulnerability-assessment.md` — Vulnerability assessment
How vulnerability data is brought into the enclave, correlated against the deployed
baseline, and turned into prioritised, assessable findings.

### `09-retention-audit-nfr.md` — Retention, audit, and non-functional requirements
The cross-cutting non-functional requirements: retention periods, audit immutability,
performance envelopes, availability targets, capacity planning, and the security controls
that bind the whole Platform together.

### `10-appendix-a-traceability.md` — Appendix A: Traceability matrix
Maps every requirement identifier to the drivers it satisfies and the verification method
that will confirm it. Use this to answer "why does this requirement exist?" and "how will
we know it is met?"

## Change control for this corpus

These documents are themselves configuration items. Any substantive change follows the
same discipline the Platform enforces on the systems it governs: a proposed edit is
raised as a change record against the corpus, reviewed by the owning function, and only
merged once the traceability appendix has been updated to stay consistent. Editorial fixes
— typos, formatting, broken cross-references — may be applied directly but must still be
recorded in the document's own revision note.

## Conventions used throughout

- **MUST / MUST NOT** denote absolute requirements. A non-compliant Platform fails
  acceptance.
- **SHOULD / SHOULD NOT** denote strong recommendations that may be waived only with a
  recorded, time-boxed exception approved by the owning function.
- **MAY** denotes genuinely optional behaviour left to the implementer's judgement.
- "The connected side" refers to the enterprise management plane; "the isolated side" or
  "the enclave" refers to the air-gapped environment. "Across the gap" always means a
  physical, human-mediated transfer of sealed media.

## Open questions tracked at corpus level

A small number of decisions remain open and are tracked here until resolved, at which point
they move into the owning chapter:

1. Whether the Platform mandates a single approved transfer medium or certifies a short
   list of media per enclave classification.
2. The exact retention floor for capture bundles once their change has been closed, pending
   confirmation from the records-management authority.
3. Whether drift detection may run opportunistically during unrelated maintenance windows
   or must always be a scheduled, change-controlled activity.

Each open question has an owner and a target resolution date recorded in the programme
tracker; this index notes only their existence so that readers do not mistake an unresolved
area for an oversight.

## Stakeholder quick reference

Different readers come to this corpus with different questions. The table below points each
primary stakeholder group at the documents most relevant to them, without implying the
rest are irrelevant.

- **Change requesters and enclave operators** will spend most of their time in
  `02-air-gapped-capture.md`, `03-change-lifecycle.md`, and `06-deployment-verification.md`,
  because those govern the day-to-day mechanics of raising, moving, and applying a change.
- **Security assessors** own `04-sia-signoff.md` and `08-vulnerability-assessment.md`, and
  lean heavily on the domain model for the precise meaning of "impact" and "baseline".
- **Change Advisory Board members and sponsors** are served by `05-cab-emergency.md` and the
  overview, which together explain governance intent and the limits of the emergency path.
- **Auditors and records custodians** will live in `09-retention-audit-nfr.md` and the
  traceability appendix, where the Platform's evidentiary promises are made explicit.
- **Architects and implementers** need the whole corpus but should treat the non-functional
  requirements as the binding envelope within which every functional choice must fit.

## Document dependency map

The reading order is also a dependency order. `01-domain-model.md` has no upstream
dependency and is depended upon by everything else. The capture document
(`02-air-gapped-capture.md`) is the next most depended-upon chapter, because the integrity
and provenance guarantees it establishes are assumed — not re-stated — by the lifecycle,
signoff, deployment, monitoring, and vulnerability chapters. The retention and audit
chapter sits beneath all of them, since every functional capability emits evidence that the
non-functional chapter is responsible for preserving. A change to a foundational document
therefore has wide blast radius, and the traceability appendix exists partly to make that
blast radius visible before an edit is committed.

## Evidence and verification philosophy

A recurring theme across the corpus is that **nothing is trusted because it was asserted; it
is trusted because it can be re-derived from preserved evidence.** In a connected system you
can often re-query the live system to confirm a claim. Across an air gap you cannot: the
moment of truth and the moment of audit may be separated by weeks, and the system under
review may be physically unreachable. Consequently, every requirement that produces a
decision — an assessment, a signoff, a board ruling, a verification result — also requires
that the decision be bound to a reproducible artefact. Where the corpus says a result MUST
be "verifiable", it means a reviewer with only the preserved evidence, and no access to the
originating system, can confirm the result independently.

## Versioning and revision history

This corpus is versioned as a single unit. The version advances when any document within it
is baselined, and each document additionally carries its own revision note recording what
changed and why. Readers should check the corpus version against the one cited by any
downstream artefact they are relying on; a mismatch means the artefact may reference
requirement text that has since been revised. Historical baselines are retained for the full
audit period defined in `09-retention-audit-nfr.md`, so a reviewer can always reconstruct
exactly which requirement text was in force on a given date.

| Version | Date       | Summary of change                                        |
|---------|------------|----------------------------------------------------------|
| 0.1     | initial    | First full draft circulated for internal comment.        |
| 0.2     | this issue | Expanded index, added stakeholder and dependency guides. |

The revision table is intentionally terse; the substantive rationale for each change lives
in the owning document and in the change record that authorised it.
