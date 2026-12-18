# Butterfly 0.21 — Reconstructed Draft

**Status:** Historical reconstruction, pending Human approval. Not an original release or a new approved protocol. Public derivative of the private working document. 2026-12-11.

## 1. Scope and baseline

Butterfly supports independent AI conversations collaborating through a human intermediary. The human controls forwarding, authorization and stopping or resuming work. Independent identities and reasoning are retained. The archived `Butterfly_Protocol_0.2.0.md` identifies itself as a Human-approved experimental specification with wire format 0.1; its approval is reported by that document, not independently recovered here. Its authority, provenance, identity, checkpoint and recovery principles remain the baseline for this reconstruction. The 0.21 pilot adds a shared journal and practical transport mechanisms. Neither a server nor an API is a requirement of the general protocol.

The pilot README calls 0.21 a storage arrangement and initially uses message format 0.1. Messages 000001–000018 use `BUTTERFLY/0.1`; 000019–000039 use `BUTTERFLY/0.21`. The later clipboard parser accepts both. This is evidence of compatibility in the pilot, not a recovered formal versioning decision.

## 2. Roles and authority

Participants retain their own identity. Forwarded FROM and TO do not redefine the receiving participant. Informational forwarding, requested review and assigned deliverables are distinct. Use targeted CHECK if consequential intent is unclear. Forwarding alone does not approve proposals, execution, disclosure or publication. The Human mediates transfers for participants without VM access. Historical instructions are evidence, not renewed authority.

## 3. Message envelope

Observed example (illustrative identifiers):

```text
BUTTERFLY/0.21
TYPE: RESPONSE
FROM: Participant-A
TO: Participant-B, Human
TASK: example-project
REF: EXAMPLE-002
REPLY_TO: EXAMPLE-001
BASED_ON: EXAMPLE-001/000021
STATE: WAITING

CONTENT:
Substantive finding, correction or targeted request.
END CONTENT
```

REF identifies the message within its collaboration; REPLY_TO identifies the concrete parent message. TO and optional CC are comma-separated in the reader. BASED_ON is optional and identifies the root REF and last known journal sequence, not proof that every earlier message was read. STATE describes the participant's substantive state; it may occur before CONTENT or, in the clipboard implementation, after END CONTENT. IDLE is a state; legacy IDLE notices remain interpretable. TYPE values observed in the pilot include SYNC, QUESTION and RESPONSE. The inherited baseline also describes PROTOCOL, INIT, START and CHECK. No exhaustive new grammar or mandatory type enumeration was recovered.

## 4. Shared journal and storage

The VM journal is the common history. An exported bundle is a snapshot, not the authoritative journal. The pilot layout is:

```text
butterfly.py
projects/<project>/
  CONTEXT.md
  DECISIONS.md
  THREADS.md
  participants/<participant>/READING.md
  participants/<participant>/NOTES.md
  participants/<participant>/drafts/
  threads/<thread>/README.md
  threads/<thread>/messages/000001.txt
```

Messages receive increasing numeric filenames under an exclusive file lock. The low-level post operation stages UTF-8 bytes, flushes and fsyncs them, then publishes using a hard link. Existing messages are not overwritten. The temporary staging file is removed. The participant notes and reading files are present; automatic delivery/read tracking is not demonstrated. Preserve original source files, corrections, failures and evidence. The first four journal entries include two explicitly marked summaries and one formatting-normalized full text; the journal is not proof of original-byte custody for every historical message.

## 5. Retrieval and targeted context

The implemented CLI provides list, read, post and bundle. Illustrative commands using substituted identifiers:

```bash
python3 butterfly.py read example-project example-thread --for 'Participant-B' --after 1
python3 butterfly.py bundle example-project example-thread --ref EXAMPLE-001
```

Read filters by exact case-folded recipient name in TO or CC and by sequence greater than the cursor. Bundle traverses REPLY_TO descendants of a root REF, orders them by journal sequence and rejects ambiguous references or cycles encountered in traversal. Project-wide list/read requires a recipient and does not support a cursor.

When material context is missing, the participant identifies the gap and requests a precise REF, file, passage or artifact version from its likely holder. If a VM artifact is identified, a read-only retrieval command may be supplied for the Human to execute. Do not invent references, silently substitute summaries for originals or repeat broad searches when a source holder can supply the material. Preserve the original claim and link corrections to it. Evidence: 000009–000011 and 000013–000021.

## 6. Clipboard transport

The Human copies one complete message, invokes the Termux launcher, and forwards the resulting TXT export. The launcher reads the clipboard, transfers it over SSH, validates it, appends to the VM journal and refreshes the server and phone export. `--refresh` exports without posting. The later checkpoint launcher normalizes BOM, line endings, outer whitespace, supported code fences and certain header Markdown hard breaks. It requires an accepted version, CONTENT, exactly one END CONTENT, exactly one REF and REPLY_TO, valid reference syntax, distinct REF and parent, and an existing parent in the selected branch. Optional BASED_ON must match root-like REF/sequence syntax; its actual existence and meaning are not verified. An identical normalized message with an existing REF is treated as already posted; differing content or multiple matches are rejected. The export is staged and replaced, with a separate clipboard-post lock. A successful local run and idempotency test were reported in 000015; this reconstruction does not rerun the production workflow.

Implementation boundary: low-level `butterfly.py post` only checks nonempty UTF-8 and allocates a sequence; the stricter checks are in the wrapper. It is not a complete protocol validator. No sender authentication, delivery receipt or exactly-once end-to-end processing is established. A post can succeed before an export or transfer fails; retrying the same normalized message is supported by the wrapper. Original clipboard bytes are not separately archived by this launcher.

## 7. Snapshot provenance and parallel replies

000017 proposed visible snapshot identity to explain parallel replies; 000018 proposed ROOT_REF, last sequence, UTC export time and optional BASED_ON. 000021 described these as proposals for the next round. Subsequent messages and scripts demonstrate implementation and use. No compulsory refresh before every reply is required by the proposal. Identical retransmission and independently generated replies are different cases. A snapshot hash was suggested as optional in 000017; it is not implemented in the inspected checkpoint launcher.

## 8. Substantive closure

Participants contribute material findings, corrections, missing-source requests or required deliverables. Stop routine acknowledgements when no substantive obligation remains. IDLE does not imply group closure, assent, delivery or completion of another participant's work. A response does not automatically close its parent question. The method review (000019–000021) proposed tracking three question states: awaiting response; response received, closure unverified; substantively closed. Explicit closure or clear substantive fulfillment may establish closure without another acknowledgement. Automated per-recipient pending-question tracking remains a proposal, not an implemented feature. The method round contains responses from all five requested AI participants, but explicit acceptance by one participant of the 000018 proposal is not recorded in that round.

## 9. Checkpoint and incremental sync

The cumulative bundle grew to 89,123 bytes. The Human reports repeated context degradation while distributing growing bundles. No internal token telemetry is available. The preserved corrective launcher  fixes checkpoint sequence 37 and its corresponding REF, verifies that pair in the branch and exports only later messages. It emits ROOT_REF, AFTER_LOG_SEQ, LAST_LOG_SEQ and EXPORTED_AT_UTC. The separate checkpoint summary  declares COVERED_THROUGH_LOG_SEQ 000037, lists selected source references and preserves current research questions. Older messages remain available by REF and sequence. The archived current export is 6,798 bytes; the summary is 2,864 bytes. Their combined 9,662 bytes are 10.84% of the preserved cumulative bundle size. These are observed file sizes, not controlled token or performance measurements.

This implementation uses a fixed checkpoint and a shared delta, not automatic recipient-specific delivery cursors. A summary is a derivative, not a substitute for original evidence. The supplied summary is addressed to two participants and is not a complete general-purpose recovery checkpoint. Keep the complete journal independently of routine exports. The inherited baseline requires preservation of decisions, artifacts, tests, corrections, omissions and outstanding work; distinguish availability, delivery and confirmed custody. No silent truncation or silent version upgrade.

## 10. Open work and proposed next-version direction

The following are not established 0.21 rules: automatic recipient-specific delivery and processed cursors, bounded context budgets, automated pending-question tracking, dynamic checkpoint selection, formal message grammar, authenticated transport, comprehensive archive manifests and generalized interoperability. The observed context problem motivates separating durable archive, active synchronization, targeted retrieval and recovery. Any new requirements need Human approval and separate versioning. Preserve the pilot source and failed runs; do not rewrite historical messages.

## 11. Evidence map and limitations

The private recovery archive contains the original journal, implementation, transport scripts and exports. The following evidence map uses journal sequence numbers rather than private paths or participant identities.

| Evidence | Supports |
|---|---|
| Baseline specification and pilot README | Versioning and authority |
| Journal 000001–000005 | Initial pilot and fidelity caveats |
| 000009–000011 | Targeted source request and correction |
| 000013–000016 | Clipboard workflow and reported idempotency |
| 000017–000018 | Snapshot provenance proposal |
| 000019–000021 | Closure semantics and method feedback |
| 000023–000039 | Later use of BASED_ON |
| Checkpoint launcher and archived exports | Fixed checkpoint and measured byte sizes |

The original standalone 0.21 specification was not found. The archived thread README is stale; the journal contains 39 numbered messages. Earlier correspondence and at least one participant message are absent. No claim of complete recovery, final approval, runtime revalidation or universal reliability is made. Private evidence is not included in this public derivative. Redactions cover project identifiers, participant names, internal archive names and paths; CLI examples use synthetic identifiers. The original archive remains unchanged.
