# 09 - Retention, Audit, and Non-Functional Requirements

## 1. Retention
**FR-9.1:**
The CCMS SHALL retain all Change, SIA, Approval, and Verification records in accordance with regulatory timelines (7+ years for high-impact BES assets).

**FR-9.2:**
All data SHALL be tamper-evident (e.g., cryptographic hashes), and immutable post-finalization.

## 2. Audit
**FR-9.3:**
The system SHALL provide search, export, and reporting features covering any record or event in the change management workflow.

**FR-9.4:**
Audit events SHALL be timestamped, include user/context, and map to the originating change/object.

## 3. Non-Functional Requirements (NFR)
**FR-9.5:**
System SHALL be accessible only to authorized users, with role-based access controls.

**FR-9.6:**
System SHALL be available ≥99.5% (excluding planned/outage windows).

**FR-9.7:**
System SHALL provide tamper-evident logs for all critical actions.

**FR-9.8:**
System SHALL support secure backup and restore of all retained records.

## 4. Acceptance Criteria
- Confirm 7-year record retention, immutability, and tamper-evidence.
- Demonstrate access controls, auditing, and reporting for any historical record.

## 5. Traceability Notes
- CIP-010 R1.6, R3.2.
