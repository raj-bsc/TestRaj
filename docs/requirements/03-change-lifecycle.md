# 03 - Change Lifecycle

## 1. Workflow States
- Submission
- Review (including SIA)
- CAB Approval
- Implementation
- Verification
- Close/Reject

## 2. Requirements
**FR-3.1:**
All Change Requests SHALL follow a state machine representing the above workflow.

**FR-3.2:**
Transitions between states SHALL be restricted to authorized users (e.g., only CAB can approve, only Requestors can submit).

**FR-3.3:**
All state transitions SHALL be logged, including timestamp, user, previous and next state.

**FR-3.4:**
The system SHALL enforce that a completed SIA is attached before CAB approval.

**FR-3.5:**
Change Requests SHALL be blocked from implementation until CAB approval is recorded (except for emergencies).

**FR-3.6:**
The system SHALL support and record rejections with reason.

## 3. Acceptance Criteria
- Create and process a change through all possible states, including rejection and emergency branches.
- Check audits for state changes and role access control.

## 4. Traceability Notes
- Maps to CIP-010 R1.1, R1.2, R1.3, R1.6.
