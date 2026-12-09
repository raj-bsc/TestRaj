# 00 — Programme Overview and Guiding Principles

## Purpose of this document

This document frames the whole programme. It states why the Air-Gapped Change Management &
Configuration Compliance Platform is being built, who depends on it, what pressures shaped
it, and the small set of principles that take precedence whenever two requirements appear
to conflict. Nothing here is a detailed requirement in its own right; detailed requirements
live in the numbered chapters. Instead this is the context a reader needs so that the rest
of the corpus is interpreted the way its authors intended rather than the way an isolated
sentence might be read.

## The problem we are solving

The organisation operates a number of isolated enclaves: collections of systems that, for
safety, security, or regulatory reasons, are kept off the enterprise network. These are not
merely firewalled segments. There is no routed path, no VPN, no jump host that bridges the
gap during normal operation. Data moves in and out only by physical media carried by
authorised personnel, and in some enclaves only in one direction, enforced by hardware.

Managing change in such an environment is genuinely hard. In a connected estate, a
configuration-management system can push a change, read back the result, raise an alert on
drift, and pull the latest vulnerability feed, all within seconds and all automatically. In
an enclave, every one of those round-trips becomes a scheduled, human-mediated, evidence-
producing event. The temptation — and the historical failure mode — is to let the enclave
become a black box: changes are made directly on the systems, nobody records exactly what
was done, baselines drift, and when an auditor or incident responder finally asks "what is
the actual configuration of this system and who approved it?", there is no trustworthy
answer. The Platform exists to make that question answerable at all times, for every
governed system, with evidence strong enough to withstand scrutiny long after the fact.

## Vision

Every configuration change to a governed enclave system is proposed, assessed, approved,
applied, and verified through a single disciplined pipeline that works **despite** the air
gap rather than pretending it is not there. At any moment, for any governed system, the
Platform can state the approved baseline, the complete history of approved changes that
produced it, who approved each one and on what basis, and whether the system as last
observed still matches that baseline. Where it cannot state these things, it says so
explicitly rather than implying a confidence it does not have.

## Stakeholders

- **Enclave operators** physically work inside the isolated environment. They capture
  changes, carry media across the gap, and apply approved changes. They need the Platform
  to be usable without network connectivity and forgiving of the realities of working in a
  restricted space.
- **Change requesters** propose changes. They may sit on either side of the gap and need a
  clear, predictable path from idea to approved change.
- **Security assessors** judge the security impact of each proposed change and perform
  vulnerability assessment against deployed baselines. They need complete, trustworthy
  inputs and a durable way to record their reasoning.
- **The Change Advisory Board (CAB)** provides governance oversight, balancing risk against
  operational need. They need concise, comparable change packages and a disciplined
  emergency path for the rare cases that cannot wait.
- **Auditors and records custodians** verify, often years later, that the organisation did
  what it said it did. They need immutable, self-contained evidence.
- **System and platform owners** are accountable for the enclave systems themselves and
  consume the Platform's assurance that those systems remain in a known, approved state.

## Drivers

The programme is driven by a combination of regulatory obligation and hard operational
lessons:

1. **Accountability.** Regulators and internal policy require that every change to a
   controlled system be attributable to a named, authorised individual and justified by a
   recorded assessment. Verbal approvals and undocumented tweaks are unacceptable.
2. **Integrity across the gap.** Because data physically leaves and re-enters the
   organisation's trust boundary on removable media, there is a real risk of tampering,
   substitution, or corruption in transit. The Platform must make any such interference
   detectable.
3. **Continuity of knowledge.** Enclave staff rotate; institutional memory is fragile. The
   Platform must encode what connected environments encode in tooling and tribal knowledge,
   so that a new operator can act correctly from day one.
4. **Timely security response.** Even isolated systems are vulnerable. When a serious
   vulnerability is disclosed, the organisation must be able to determine quickly whether
   any enclave system is affected, despite not being able to scan them live.
5. **Auditability under delay.** Assessments and approvals frequently occur asynchronously
   relative to the systems they govern. Evidence must remain verifiable even though the
   approver and the system were never online together.

## Guiding principles

These principles are the tie-breakers for the entire corpus. When a detailed requirement
seems to pull two ways, resolve the tension in favour of the earlier principle.

1. **Evidence over assertion.** A claim the Platform cannot later substantiate from
   preserved artefacts is treated as unproven. Prefer designs that produce durable,
   self-verifying evidence even at the cost of convenience.
2. **Fail visible, not silent.** When the Platform cannot complete an action or cannot
   confirm a state, it must surface that clearly. A gap in knowledge is itself information
   and must never be papered over with an optimistic default.
3. **The gap is a feature, not a bug to route around.** No requirement may be satisfied by
   quietly opening a network path, however temporary. Solutions must work within the
   physical transfer model.
4. **Least privilege, least data.** Media crossing the gap carries only what the receiving
   side needs, and actors hold only the authority their role demands. This limits blast
   radius in both directions.
5. **Reproducibility.** Any derived result — a hash, a diff, an assessment conclusion, a
   verification outcome — must be reproducible by an independent party from the same
   inputs. Non-deterministic processes are avoided or bounded.
6. **Human accountability is never automated away.** Automation prepares, checks, and
   records, but the decisions that carry risk — to approve, to deploy, to accept a
   vulnerability — remain attributable to a named person.

## Scope

In scope: the capture, transfer, assessment, approval, deployment, verification, drift
detection, and vulnerability assessment of configuration changes for systems inside
governed enclaves, together with the retention and audit of all associated evidence. The
Platform governs configuration state — files, packages, settings, policies — and the
changes that alter it.

## Explicitly out of scope

- **Real-time operational monitoring** of enclave systems (uptime, performance, live
  intrusion detection). The Platform is concerned with configuration state and its change
  history, not with second-by-second operations.
- **The physical security of the enclave and its transfer media.** The Platform assumes a
  functioning physical-security regime and consumes its outputs (for example, custody
  logs); it does not implement badge readers or safes.
- **General-purpose data transfer across the gap.** The Platform moves change and
  verification artefacts only. It is not a courier for arbitrary enclave data.
- **Provisioning of brand-new systems** from bare metal. The Platform governs change to
  systems already enrolled under a baseline; initial enrolment is a separate process whose
  output (an initial baseline) the Platform consumes.
- **Identity lifecycle management.** The Platform relies on an external authority for who
  people are and what roles they hold; it records decisions against those identities but
  does not create or revoke them.

## Assumptions and constraints

The Platform is designed against a set of standing assumptions. Each is load-bearing, and a
change to any of them is itself a change requiring re-assessment:

- A trustworthy, enclave-local time source exists, even though it is not synchronised live
  with the connected side.
- An approved, inventoried set of physical transfer media exists, and its chain of custody
  is logged by the physical-security regime.
- Each governed system has an initial approved baseline established at enrolment.
- Cryptographic signing material is provisioned to actors through an out-of-band process
  that the Platform trusts but does not itself operate.
- Enclave operators are trained, authorised, and act in good faith; the Platform defends
  against error and external tampering, not against a fully trusted insider deliberately
  subverting every control simultaneously.

## Success criteria at a glance

The programme succeeds when, for any governed system chosen at random on any day, the
organisation can produce within minutes: its current approved baseline, the signed history
of changes that led to it, the assessment and approval behind each change, the most recent
drift-check result, and the outstanding vulnerability findings against it — all from
preserved evidence, none of it requiring live access to the enclave. The remaining
chapters turn that sentence into testable requirements.
