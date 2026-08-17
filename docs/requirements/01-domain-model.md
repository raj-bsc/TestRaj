# 01 - Domain Model

## 1. Entities
1.1. Change Request
1.2. Asset (System, Device, Application)
1.3. Baseline Configuration
1.4. User (Requestor, Reviewer, CAB Member, Implementer, Auditor)
1.5. SIA (Security Impact Assessment)
1.6. CAB (Change Advisory Board)
1.7. Emergency Change 
1.8. Change Log / Audit Log

## 2. Relationships
2.1. Change Requests are associated with one or more Assets.
2.2. Each Change Request references a Baseline Configuration version.
2.3. Users can create, review, approve, implement, or audit Change Requests.
2.4. Every Change Request has an SIA attached.
2.5. CAB approval is required before implementation except for emergencies (see section 05).
2.6. Emergency Changes trigger post-facto CAB review.
2.7. All actions are logged in the Audit Log.

## 3. Requirement Listing
**FR-1.1:**
The CCMS SHALL maintain records for all entities listed above, including historical versions.

**FR-1.2:**
Every Change Request record SHALL be uniquely identifiable and traceable to its originator and associated assets.

**FR-1.3:**
The CCMS SHALL enforce relationship rules (e.g., a Change Request requires references to both the Asset and a Baseline Configuration).

**FR-1.4:**
Audit Logs SHALL record all changes to entities, including who made a change, when, and the previous state.

## 4. Acceptance Criteria
- Test creation, update, and retrieval of all listed entities.
- Test linkage and traceability between Change Information, Asset, and Baseline.
- Test record immutability and logging for auditing.

## 5. Traceability Notes
- Maps to CIP-010 R1.1, R1.2.
- Supports other requirements via foundational data model.
