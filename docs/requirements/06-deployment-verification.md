# 06 — Deployment and Post-Deployment Verification

This chapter specifies how an approved change is applied inside the enclave and, crucially,
how the Platform proves — with evidence that survives the air gap — that the change landed
exactly as approved. In a connected estate you deploy and then read back the result in the
same breath. Across the gap, deployment happens inside the enclave and the proof must be
captured, sealed, and carried back out before anyone on the connected side can confirm
success.

## Pre-deployment checks

**REQ-DEP-001 (MUST).** Before applying a change, the deploying Actor (an Enclave Operator)
MUST confirm that the change content in hand came from a verified Capture Bundle
(`02-air-gapped-capture.md`) and carries a valid governance approval (`05-cab-emergency.md`).
Deployment from unverified or unapproved content is forbidden.

**REQ-DEP-002 (MUST).** The Platform MUST support a pre-deployment comparison of the target
system's current Observed State against the baseline that the SIA and approval assumed. If
they diverge, any approval condition attached under `REQ-CAB-015` MUST be evaluated, and the
operator MUST be stopped if a condition is not satisfied.

**REQ-DEP-003 (SHOULD).** The Platform SHOULD allow a dry-run that reports exactly which CIs
would change, without altering the system, so the operator can confirm the change matches
expectations before committing it.

## Applying the change

**REQ-DEP-004 (MUST).** Deployment MUST apply only the CIs described in the approved change
content. The Platform MUST NOT apply any change not present in the approved content, and if
it cannot apply the full set it MUST stop and record a partial-deployment state rather than
proceeding opportunistically.

**REQ-DEP-005 (MUST).** The deployment operation MUST record, in enclave-local evidence, the
Actor, role, time, the Change Record and approved-content digest, and the outcome for each
CI (applied, skipped, failed). This record is the raw material for verification.

**REQ-DEP-006 (MUST).** If deployment fails partway, the Platform MUST leave the system in a
describable state and record precisely which CIs were applied and which were not. A failed
deployment MUST NOT silently roll the record forward to VERIFIED.

## Post-deployment verification

Verification is the act of proving the system now matches the approved target.

**REQ-DEP-007 (MUST).** After deployment, the Platform MUST capture a fresh Observed State of
the affected CIs and compare it against the approved target baseline. The comparison result —
match or the specific divergences — is the verification evidence.

**REQ-DEP-008 (MUST).** Verification evidence MUST be sealed into a Capture Bundle and
carried back across the gap, where it passes the integrity and provenance gates before the
Change Record may transition DEPLOYED → VERIFIED. An operator's verbal or unverified
assertion of success MUST NOT be sufficient (consistent with `REQ-LC-006`).

**REQ-DEP-009 (MUST).** A Change Record MUST reach VERIFIED only if the post-deployment
Observed State matches the approved target baseline for every affected CI. Any residual
divergence MUST be recorded as a drift finding (`07-monitoring-drift.md`) and MUST block
closure until dispositioned.

**REQ-DEP-010 (MUST).** On successful verification, the Platform MUST record the new approved
baseline in the Governed System's baseline lineage, superseding the prior baseline without
erasing it, so the full lineage remains reconstructable.

## One-way enclaves

**REQ-DEP-011 (MUST).** For one-way (diode) enclaves, verification evidence travels outbound
like any other artefact; the constraint is that the approval authorising the deployment must
have been pre-staged, since nothing flows inbound. The verification flow itself is
unaffected because it is outbound.

## Timing and delay

**REQ-DEP-012 (MUST).** The Platform MUST tolerate arbitrary delay between deployment inside
the enclave and verification on the connected side, since the two are separated by a physical
transfer. Until verification evidence is received and checked, the Change Record remains in
DEPLOYED and MUST be visibly flagged as awaiting verification.

**REQ-DEP-013 (SHOULD).** The Platform SHOULD age-track records stuck in DEPLOYED and surface
any whose verification evidence has not arrived within an expected window, because a missing
verification is indistinguishable, from the connected side, from an unverified or failed
change and demands investigation.

Verification closes the loop opened at capture: a change proposed, assessed, approved,
deployed, and now proven — all from evidence that crossed the gap and can be re-checked by an
independent party. What verification cannot do is guarantee the system stays in that state;
that is the job of the monitoring and drift chapter that follows.
