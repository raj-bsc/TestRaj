# 02 — Air-Gapped Capture and Transfer

This chapter specifies the single most distinctive capability of the Platform: moving change
and verification data across a physical air gap in a way that preserves integrity,
provenance, and chain of custody. Everything else in the corpus assumes the guarantees
established here. If capture and transfer are unsound, no downstream assessment, approval,
or verification can be trusted, because every one of them consumes data that crossed the
gap.

## The transfer model we are designing against

An enclave has no routine network path to the connected side. Data crosses only on approved
physical media, carried by an authorised person, under a chain of custody maintained by the
physical-security regime. Some enclaves permit bidirectional transfer; others are strictly
one-way outbound, enforced in hardware by a data diode, so that nothing can ever flow into
the enclave by media at all. The Platform must function under both regimes, and a
requirement that only works with bidirectional transfer is a defect unless its chapter
explicitly scopes itself to bidirectional enclaves.

Three hard facts shape everything below. First, transfer is **discrete and latent**: it
happens at scheduled moments, not continuously, and a round trip can take days. Second,
transfer is **adversary-exposed**: media physically leaves the trust boundary, so tampering,
substitution, and corruption are realistic threats, not theoretical ones. Third, transfer is
**irreversible in the moment**: once a bundle is sealed and handed off, you cannot reach
back to amend it. These facts drive the requirements for sealing, integrity, and provenance.

## The Capture Bundle

The Capture Bundle is the only sanctioned vehicle for crossing the gap. It is a sealed,
tamper-evident container aggregating one or more artefacts together with a signed Manifest
that describes them.

**REQ-CAP-001 (MUST).** All data crossing the air gap in either direction MUST be
encapsulated in a Capture Bundle. No artefact may cross the gap loose, outside a bundle,
regardless of urgency.

**REQ-CAP-002 (MUST).** Every Capture Bundle MUST contain exactly one Manifest, and the
Manifest MUST enumerate every artefact in the bundle together with that artefact's
cryptographic digest computed with an approved algorithm.

**REQ-CAP-003 (MUST).** The Manifest MUST record the bundle's origin (the enclave or the
connected side), the responsible Actor and Role, the enclave-local time of sealing, and a
monotonically increasing sequence number scoped to the origin, so that a missing or
reordered bundle is detectable on receipt.

**REQ-CAP-004 (MUST).** The Manifest MUST be cryptographically signed by the sealing Actor
using signing material provisioned out of band. The signature MUST cover the entire Manifest
including every artefact digest, so that neither the artefact list nor any digest can be
altered without invalidating the signature.

**REQ-CAP-005 (MUST NOT).** A Capture Bundle MUST NOT contain any artefact not listed in its
Manifest. On receipt, the presence of an unlisted artefact MUST cause the entire bundle to
be rejected and quarantined, because it indicates either corruption or tampering.

## Sealing

Sealing is the act of finalising a bundle: computing all digests, assembling the Manifest,
signing it, and rendering the bundle immutable.

**REQ-CAP-006 (MUST).** Sealing MUST be atomic from the Platform's perspective: either a
fully sealed, fully signed bundle is produced, or no bundle is produced at all. A partially
sealed bundle MUST never be emitted to media.

**REQ-CAP-007 (MUST).** Once sealed, a bundle MUST be treated as immutable. Any requirement
to change its contents MUST be met by producing a new bundle with a new sequence number, not
by editing the sealed one.

**REQ-CAP-008 (SHOULD).** The sealing process SHOULD record, in the originating side's local
audit log, the Manifest digest of every bundle it emits, so that a receiver's claim about
what it received can later be checked against what the sender recorded it sent.

## Integrity verification on receipt

Receiving a bundle is not merely copying files off media; it is a verification gate.

**REQ-CAP-009 (MUST).** On receipt, the receiving side MUST recompute the digest of every
artefact and confirm it matches the Manifest, and MUST verify the Manifest signature against
the expected signing identity, before any artefact is exposed to any downstream process.

**REQ-CAP-010 (MUST).** If any digest mismatches, the signature fails to verify, the signing
identity is not an authorised origin, or an unlisted artefact is present, the bundle MUST be
rejected in its entirety. Partial acceptance of a bundle is forbidden: a bundle is valid as
a whole or not at all.

**REQ-CAP-011 (MUST).** A rejected bundle MUST be quarantined, not discarded, and the
rejection MUST be recorded as an auditable event with the reason, the Manifest digest (if
readable), and the receiving Actor. Quarantined bundles are themselves evidence and are
retained per `09-retention-audit-nfr.md`.

**REQ-CAP-012 (MUST).** The receiving side MUST detect a gap or reordering in the sequence
numbers for a given origin and MUST surface it as a visible condition. A missing bundle in
the sequence means either a lost transfer or a withheld one; both demand investigation
before subsequent bundles are trusted as a complete record.

## Provenance and chain of custody

Integrity proves a bundle was not altered; provenance proves where it came from and who is
accountable for it; chain of custody proves it was handled only by authorised people between
sealing and receipt.

**REQ-CAP-013 (MUST).** Every bundle MUST carry provenance sufficient to attribute it to a
named Actor, a Role, an origin, and an enclave-local sealing time, all bound under the
Manifest signature.

**REQ-CAP-014 (MUST).** The Platform MUST associate each received bundle with the external
custody record for the media that carried it, so that the people who physically handled the
media between sealing and receipt can be enumerated. The Platform consumes custody records;
it does not create them, but it MUST refuse to treat a bundle as fully trusted if no custody
record can be associated with it.

**REQ-CAP-015 (SHOULD).** Where an enclave's classification permits, the Platform SHOULD
support sealing multiple Change Records' artefacts into one bundle to reduce the number of
physical transfers, provided each artefact remains independently digest-verifiable and
attributable within the Manifest.

## One-way (diode) enclaves

Some enclaves permit only outbound transfer, enforced by a hardware data diode. Nothing — no
approval, no acknowledgement, no corrected bundle — can flow back in.

**REQ-CAP-016 (MUST).** For one-way enclaves, the Platform MUST NOT depend on any inbound
confirmation to complete an outbound operation. Any protocol that requires an
acknowledgement to return across the gap is invalid for diode enclaves.

**REQ-CAP-017 (MUST).** Because retransmission is impossible for a diode enclave, outbound
bundles MUST include sufficient internal redundancy (for example, forward error correction
or duplicate sealing on independent media) that a single media defect does not render a
bundle unrecoverable. The required level of redundancy is set per enclave classification.

**REQ-CAP-018 (MUST).** Any workflow that inherently requires inbound data to a diode
enclave — for example, delivering an approval decision back to operators — MUST be redesigned
so that the decision is pre-staged or carried by an authorised person under separate
physical-security controls, never by expecting the diode to pass it. Chapters that rely on
such workflows MUST state their handling for diode enclaves explicitly.

## Capture of change and observed-state content

The artefacts that go into bundles originate from capture operations inside the enclave.

**REQ-CAP-019 (MUST).** A capture operation that records Observed State MUST timestamp the
snapshot with enclave-local time, attribute it to the capturing Actor and Role, and record
the Governed System and the baseline believed to be in force at capture time, so that a
later comparison is unambiguous about what was compared against what.

**REQ-CAP-020 (MUST).** Capture of change content MUST preserve enough context to reconstruct
the intended transition precisely: the CIs affected, their prior approved state, and their
proposed new state. A capture that records only the new state, with no reference to what it
replaces, is insufficient because it cannot be verified against the baseline lineage.

**REQ-CAP-021 (SHOULD).** Capture operations SHOULD be reproducible: running the same capture
against the same system state SHOULD produce artefacts whose meaningful content is identical,
even if incidental metadata (such as capture time) differs. Reproducibility lets an
independent party confirm that a captured artefact faithfully represents the system.

## Failure handling and operator experience

**REQ-CAP-022 (MUST).** Every capture, seal, transfer, and receipt operation MUST be usable
by an operator with no network connectivity on the enclave side, because by definition there
is none. Any step that silently assumes connectivity is a defect.

**REQ-CAP-023 (MUST).** When any step fails, the Platform MUST present the operator with an
unambiguous statement of what failed and what state the data is now in (not sealed, sealed
but not written, written but not verified, and so on), so that the operator never has to
guess whether it is safe to retry.

**REQ-CAP-024 (SHOULD).** The Platform SHOULD allow an interrupted capture to be resumed or
cleanly restarted without leaving orphaned partial artefacts that could later be mistaken
for a valid capture.

## Threats this chapter defends against

The requirements above are deliberately framed to counter a specific threat set: silent
alteration of artefacts in transit (countered by per-artefact digests under a signed
Manifest), substitution of a whole bundle (countered by signed provenance and sequence
numbers), replay or reordering of bundles (countered by monotonic sequence numbers and gap
detection), and loss masquerading as completeness (countered by rejecting on any missing
sequence number). What this chapter does **not** defend against is a fully trusted insider
who controls sealing material, media, and custody records simultaneously; that residual risk
is accepted in `00-overview.md` and managed by the separation-of-duties controls in the
governance and non-functional chapters.

## Interfaces to other chapters

The outputs of this chapter — verified artefacts with intact provenance — are the inputs to
the lifecycle (`03`), assessment and signoff (`04`), deployment verification (`06`),
monitoring and drift (`07`), and vulnerability assessment (`08`). Each of those chapters is
entitled to assume that any artefact it receives has already passed the integrity and
provenance gates defined here, and is forbidden from re-admitting an artefact that has not.
