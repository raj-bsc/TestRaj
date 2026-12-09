# 10 — Appendix A: Traceability Matrix

This appendix maps each requirement identifier to the driver it satisfies (from the overview)
and the method by which it will be verified. It answers two questions for every requirement:
*why does this exist?* and *how will we know it is met?* The matrix is maintained in step with
the requirements; an edit to any requirement that is not reflected here is a defect.

## Drivers (from `00-overview.md`)

- **D1 Accountability** — every change attributable and justified.
- **D2 Integrity across the gap** — tampering in transit is detectable.
- **D3 Continuity of knowledge** — correct action possible without tribal memory.
- **D4 Timely security response** — affected systems identifiable despite isolation.
- **D5 Auditability under delay** — evidence verifiable long after the fact.

## Verification methods

- **V-INSP** Inspection of design and evidence artefacts.
- **V-TEST** Functional test against acceptance criteria.
- **V-DEMO** Demonstration of the capability end to end.
- **V-ANAL** Analysis (for example of cryptographic construction or capacity models).

## Matrix

| Requirement        | Driver(s) | Verification |
|--------------------|-----------|--------------|
| REQ-CAP-001..005   | D2, D5    | V-TEST, V-INSP |
| REQ-CAP-006..008   | D2        | V-TEST       |
| REQ-CAP-009..012   | D2, D5    | V-TEST       |
| REQ-CAP-013..015   | D1, D2    | V-INSP, V-TEST |
| REQ-CAP-016..018   | D2, D3    | V-ANAL, V-DEMO |
| REQ-CAP-019..021   | D1, D5    | V-TEST       |
| REQ-CAP-022..024   | D3        | V-DEMO       |
| REQ-LC-001..008    | D1        | V-TEST       |
| REQ-LC-009..010    | D1, D5    | V-TEST       |
| REQ-LC-011..013    | D1, D3    | V-INSP, V-DEMO |
| REQ-SIA-001..006   | D1, D4    | V-TEST, V-INSP |
| REQ-SIA-007..010   | D1, D5    | V-ANAL, V-TEST |
| REQ-SIA-011..014   | D5        | V-DEMO       |
| REQ-CAB-001..007   | D1        | V-TEST, V-INSP |
| REQ-CAB-008..013   | D1, D4    | V-TEST       |
| REQ-CAB-014..016   | D1, D2    | V-INSP, V-DEMO |
| REQ-DEP-001..006   | D1, D2    | V-TEST       |
| REQ-DEP-007..010   | D1, D5    | V-TEST, V-DEMO |
| REQ-DEP-011..013   | D3, D5    | V-DEMO       |
| REQ-MON-001..008   | D3, D4    | V-TEST, V-INSP |
| REQ-VUL-001..010   | D4        | V-TEST, V-ANAL |
| REQ-NFR-001..004   | D5        | V-INSP       |
| REQ-NFR-005..008   | D1, D5    | V-ANAL, V-INSP |
| REQ-NFR-009..012   | D3        | V-TEST, V-DEMO |
| REQ-NFR-013..016   | D4        | V-TEST, V-ANAL |
| REQ-NFR-017..020   | D1, D2    | V-INSP, V-TEST |
| REQ-NFR-021..022   | D5        | V-ANAL, V-INSP |
| REQ-NFR-023..024   | D3, D5    | V-ANAL       |
| REQ-NFR-025..026   | D1, D3    | V-INSP, V-TEST |
| REQ-NFR-027..028   | D3        | V-DEMO       |
| REQ-NFR-029..030   | D1, D3    | V-INSP       |

## Coverage notes

Every driver is satisfied by at least one requirement, and every requirement traces to at
least one driver; a requirement that traced to none would be gold-plating and should be
challenged, while a driver with no requirements would be an unmet need. The matrix is
deliberately banded by requirement range for readability; the authoritative, row-per-
requirement mapping is maintained in the programme tracker and reconciled against this
appendix at each baseline.

## Withdrawn identifiers

None at this baseline. When a requirement is withdrawn, its identifier is retired here with a
note and is never reused, consistent with the identifier policy in `index.md`.
