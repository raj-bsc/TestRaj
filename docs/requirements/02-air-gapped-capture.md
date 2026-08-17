# 02 - Air-Gapped Capture

## 1. Background
A portion of the environment may be air-gapped (offline, with no direct network access). CCMS must support capturing, verifying, and later uploading changes from air-gapped environments.

## 2. Requirements
**FR-2.1:**
The CCMS SHALL support offline workflows for change operations in air-gapped environments (e.g., USB transfer, QR code exports).

**FR-2.2:**
Offline-captured data SHALL be cryptographically signed for authenticity/integrity before upload.

**FR-2.3:**
The CCMS SHALL validate the integrity and provenance of uploaded data before accepting it into the configuration audit trail.

**FR-2.4:**
The system SHALL log both the presence of air-gapped steps and their eventual reconciliation/upload.

## 3. Acceptance Criteria
- Demonstrate an end-to-end workflow where a change is executed offline, captured, signed, and uploaded to the CCMS.
- Confirm cryptographic signatures and reconciliation logs.

## 4. Traceability Notes
- CIP-010 R1.1, R1.6 (must capture all changes regardless of environment).
