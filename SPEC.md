# AGEF v0.1.4 Specification

## 1. Status and Versioning

This document defines **AGEF v0.1.4** (Agent Governance Evidence Format), a pre-stable format for portable, tamper-evident AI agent session evidence.

This specification is versioned independently from any implementation. Repositories MAY tag this text as `v0.1.4-seed`. Editorial revisions that change neither the wire format nor any `agef_version` value are tagged `v0.1.4-rN`.

Three layers are OPTIONAL. Each one is a field of `manifest.json`:

- detached signatures: `manifest.signatures[]` (Section 19, added in v0.1.2),
- operator attestations: `manifest.operator_attestations[]` (Section 20, added in v0.1.3),
- trusted timestamps: `manifest.timestamps[]` (Section 21, added in v0.1.4).

**The presence of its field signals a layer. `agef_version` does not.** `agef_version` states the format version that the writer declares. A writer **MUST** declare a `0.1.x` value. A reader **MUST NOT** infer from `agef_version` that a layer is present or absent.

Timestamps need no new `agef_version` value. A bundle with `manifest.timestamps[]` **MAY** declare any `0.1.x` version. New bundles written by the reference implementation declare `"0.1.3"`, with or without timestamps.

`agef_version` is part of every signed statement (Sections 19.1, 20.1, and 21.3). Once a bundle carries a signature, an operator attestation, or a timestamp, its `agef_version` **MUST NOT** change. A change would invalidate all of them. Later signatures, attestations, and timestamps use the value that is already there.

AGEF v0.1.2, v0.1.3, and v0.1.4 are **additive minors**. Within the `0.1.x` line, a reader **MUST** accept any `0.1.x` `agef_version` it does not specifically recognize and **MUST** ignore unknown `manifest.json` fields. An older reader therefore reads a bundle with timestamps and ignores them.

Per pre-stable policy, **v0.x MAY introduce breaking changes** across minor lines. Readers and writers **MUST** check `agef_version` and reject values outside a `major.minor` line they support.

## 2. Conformance Language

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** in this document are to be interpreted as described in RFC 2119.

## 3. Scope and Non-Goals

### 3.1 Scope

AGEF defines a format for recording one AI-agent session as a portable bundle with:
- content-addressed objects,
- ordered event records,
- verifiable parent linkage,
- offline integrity verification.

### 3.2 Non-Goals

AGEF does **not** define:
- agent runtime behavior,
- model correctness guarantees,
- a full signature or cryptographic-identity *standard*. AGEF v0.1.2 adds an OPTIONAL detached-signature envelope over the session head (`manifest.signatures[]`; see Section 19), but it mandates no PKI, no key-distribution mechanism, no keyless/Sigstore signing, and no transparency log. Public-key trust is established out of band.
- a human-identity, PKI, or DID standard for operator accountability. AGEF v0.1.3 adds an OPTIONAL operator-attestation envelope (`manifest.operator_attestations[]`; see Section 20) that binds a self-asserted operator identity to a session, but the binding is a separately-signed claim with out-of-band key trust — no PKI, DID, directory, or cloud service is required or defined.
- a time-stamping service, a list of trusted time-stamping authorities, or a way to check certificate revocation. AGEF v0.1.4 adds an OPTIONAL field for RFC 3161 tokens (`manifest.timestamps[]`; see Section 21). Which authority to trust is the verifier's decision.

## 4. Core Terms

- **Session**: logical run from `SessionStart` to `SessionEnd`.
- **Event**: one structured record in session order.
- **Object**: immutable blob addressed by content hash.
- **Head**: hash of the terminal session event.
- **Bundle**: portable archive containing manifest, events, and objects.
- **TSA**: time-stamping authority, a service that issues RFC 3161 timestamp tokens.

## 5. Bundle Format

An AGEF bundle **MUST** be a `tar.zst` archive containing exactly these top-level paths:

- `manifest.json`
- `events.bin`
- `objects/` (directory containing one file per object hash)

Producers **SHOULD NOT** add other files. Verifiers **MAY** reject unknown files by default (a strict mode) and, if they do, **SHOULD** offer an option to ignore them; a verifier that ignores unknown files **MUST NOT** treat their contents as evidence.

Regardless of mode, a verifier **MUST** reject an archive that:

- contains more than one entry for `manifest.json`, `events.bin`, or the same `objects/<hex>` path (a later entry silently shadowing an earlier one would let two readers see different evidence);
- names an object file whose name is not exactly the lowercase hex digest length of the active `hash_algorithm` (64 characters for `sha256` and `blake3`).

A verifier **MUST NOT** read a non-regular entry (for example a symlink, hard link, or device) as `manifest.json`, `events.bin`, or an object.

### 5.1 Strict Archive Rules

No signature covers the archive container. Text hidden in it would travel with a bundle that verifies. Two tools could also read different content from the same file. The rules below close those gaps. Writers **MUST** follow them. A verifier in strict mode **MUST** reject an archive that breaks one. Strict mode **SHOULD** be the default.

**Compression:**

- The file **MUST** be exactly one zstd frame. Nothing may come before or after it: no second frame, no empty or skippable frame, no raw bytes, not even zeros.

**End of the archive:**

- Writers **MUST** end the tar archive with two 512-byte blocks of zeros.
- A reader **MUST** treat the first all-zero header block as the end of the archive. Every decompressed byte after it **MUST** be zero. The number of zero bytes does not matter.
- A reader **MAY** accept an archive whose end marker is short or missing. The reference implementation does.

**Entries:**

- Every entry **MUST** be a regular file (type flag `0` or NUL). There is one exception: a single directory entry (type flag `5`) named exactly `objects/` with size 0.
- PAX extension headers (type flags `x` and `g`) and GNU long-name entries (`L` and `K`) are not regular files and are not allowed. No AGEF name needs them.
- Entry names are compared byte for byte and never normalized. `./manifest.json` is not `manifest.json`. Names **MUST** be UTF-8 and **MUST NOT** contain a backslash.
- The order of entries does not matter.
- The bytes that pad an entry's data to a multiple of 512 **MUST** be zero.

**Entry headers.** Offsets are in bytes from the start of the 512-byte header:

| Offset | Field | Rule |
|---|---|---|
| 0-99 | name | all bytes after the first NUL are zero |
| 100-123 | mode, uid, gid | only the digits `0` to `7`, spaces, and NUL |
| 124-135 | size | the same, or the binary form marked by the top bit of the first byte |
| 136-147 | mtime | only the digits `0` to `7`, spaces, and NUL |
| 148-155 | checksum | the same, and the checksum is correct |
| 156 | type flag | see above |
| 157-256 | link name | all zero |
| 257-264 | magic and version | `ustar` NUL `0` `0`, or `ustar` and two spaces and NUL, or all zero |
| 265-296 | user name | all zero |
| 297-328 | group name | all zero |
| 329-344 | device numbers | only the digits `0` to `7`, spaces, and NUL |
| 345-511 | prefix or other data, padding | all zero |

The mode, uid, gid, mtime, and device numbers are not evidence. No signature covers them. Writers **SHOULD** set uid, gid, and mtime to 0.

A verifier that is not in strict mode (one told to ignore unknown files) **MAY** skip these rules, except the checksum. It can then accept an archive that holds data no check looked at.

### 5.2 Limits

Verifiers **SHOULD** enforce a configurable limit on the total decompressed size of the archive to resist decompression bombs. They **SHOULD** also limit the size of `manifest.json` and the number of events. The reference implementation uses 1 GiB, 16 MiB, and 1,000,000 events by default.

## 6. Manifest (`manifest.json`)

`manifest.json` **MUST** be UTF-8 JSON with LF line endings and sorted object keys.

It **MUST** contain:

- `agef_version` (string, required): **MUST** be a three-part semantic version string (`major.minor.patch`) in the `0.1.x` line. It does not say which optional layers the bundle uses (Section 1).
- `producer` (object, required)
  - `name` (string, required)
  - `version` (string, required)
- `session` (object, required)
  - `id` (UUIDv4 string, required)
  - `head` (hash string, required)
  - `created_at` (RFC3339 timestamp, required)
  - `ended_at` (RFC3339 timestamp, required)
- `hash_algorithm` (string, required; `"sha256"` default in v0.1, `"blake3"` optional)
- `object_count` (integer >= 0, required)
- `event_count` (integer >= 0, required)

Writers **MUST** ensure `event_count` and `object_count` match actual bundle contents.
Readers **MUST** reject malformed or incomplete required fields.

`manifest.json` **MAY** additionally contain optional fields. Readers **MUST** ignore any field they do not recognize (forward compatibility within the `0.1.x` line). The following optional fields are defined:

- `signatures` (array, optional; AGEF v0.1.2): detached signatures over the session head. Absence means the bundle is unsigned. Each entry is an object with:
  - `scheme` (string, required): signature scheme; `"ed25519"` in v0.1.2.
  - `key_id` (string, required): lowercase-hex SHA-256 digest of the raw 32-byte public key.
  - `statement_version` (string, required): `"AGEF-SIG-v1"`.
  - `signature` (string, required): lowercase-hex detached signature bytes.
  - `created_at` (RFC3339 timestamp, required): self-reported signing time; **NOT** part of the signed statement.

  Signatures are manifest metadata, outside the event hash chain (Section 19). Adding or counter-signing entries does not change the head or any event/object hash. Multiple entries are permitted (counter-signing).

- `operator_attestations` (array, optional; AGEF v0.1.3): operator/human-accountability attestations bound to the session head. Absence means the session is **unattributed** (still fully valid). Each entry is an object with:
  - `scheme` (string, required): `"ed25519"` in v0.1.3.
  - `key_id` (string, required): lowercase-hex SHA-256 digest of the raw 32-byte operator public key.
  - `statement_version` (string, required): `"AGEF-OPERATOR-v1"`.
  - `operator_id` (string, required, non-empty): self-asserted operator identifier.
  - `display_name` (string, optional, default `""`): self-asserted display name.
  - `role` (string, optional, default `""`): self-asserted role.
  - `org` (string, optional, default `""`): self-asserted organization.
  - `signature` (string, required): lowercase-hex detached signature bytes.
  - `created_at` (RFC3339 timestamp, required): self-reported attestation time; **NOT** part of the signed statement.

  `operator_id`, `display_name`, `role`, and `org` are all covered by the signature and **MUST NOT** contain `\n` or `\r`. Attestations are manifest metadata, outside the event hash chain, and do not affect `signatures[]` or the `AGEF-SIG-v1` head statement (Section 20). Multiple entries are permitted (e.g. operator plus reviewer/approver).

- `timestamps` (array, optional; AGEF v0.1.4): RFC 3161 timestamp tokens over the session head or over a head signature. An absent field and an empty array both mean the bundle carries no timestamp. Each entry **MUST** be a JSON object with:
  - `scheme` (string, required): `"rfc3161"`.
  - `target` (string, required): `"head-statement"` or `"signature"`.
  - `key_id` (string): the `key_id` of the stamped `signatures[]` entry. **MUST** be present when `target` is `"signature"`. **MUST NOT** be present when `target` is `"head-statement"`.
  - `token` (string, required): the DER `TimeStampToken` in standard base64 (RFC 4648 Section 4), with padding and without line breaks. At most 65536 bytes of DER.

  A bundle **MUST NOT** hold more than 16 timestamps. Timestamps are manifest metadata, outside the event hash chain (Section 21). A damaged `timestamps` field or entry **MUST NOT** make the manifest unreadable; it is reported as **malformed** (Section 21.5).

## 7. Events Stream (`events.bin`)

`events.bin` **MUST** contain an ordered sequence of event records using **length-delimited CBOR framing**:

For each event record:
1. a 4-byte unsigned big-endian length prefix `N`,
2. followed immediately by `N` bytes of canonical CBOR representing one `Event`.

Rationale: length-delimited framing supports partial recovery from truncated files and deterministic scanning.

Readers **MUST** reject records with invalid length prefix, truncated CBOR payload, or non-canonical encoding where canonical encoding is required.

## 8. Event Envelope

Each event **MUST** encode the following fields:

- `parents`: array of `Hash` (zero or more parent event hashes)
- `kind`: `EventKind` (see Section 9)
- `emitted_at`: timestamp
- `sequence`: integer, monotonic per session, starting at 0

### Envelope Rules

- `sequence` **MUST** start at 0 and increase by exactly 1 per event.
- Every event except `SessionStart` **MUST** have at least one parent.
- `SessionStart` **MUST** have exactly zero parents.
- In v0.1, every non-`SessionStart` event **MUST** have exactly one parent, and that parent **MUST** equal the hash of the immediately preceding event by `sequence`. Multi-parent events are reserved for future versions.
- `parents` entries **MUST** reference previously seen event hashes in the same bundle.
- Event hash **MUST** be computed over canonical CBOR bytes of the full event envelope.
- Event ordering in `events.bin` **MUST** match `sequence`.

## 9. Event Kinds (v0.1)

Readers **MUST** recognize exactly the event kinds listed below for v0.1.

### 9.1 `SessionStart`

Fields:
- `cwd_hash`
- `config_hash`

### 9.2 `UserTurn`

Fields:
- `prompt_hash`

### 9.3 `ProviderCall`

Fields:
- `provider_id`
- `attempts` (array of `AttemptRecord`, required, length >= 1)
- `stream_hash` (optional)

`attempts` **MUST** preserve chronological attempt order.

#### AttemptRecord

Fields:
- `attempt_number` (u32, 1-indexed)
- `started_at`
- `ended_at`
- `status` (`AttemptStatus`)
- `request_hash`
- `response_hash` (optional)
- `stream_hash` (optional)
- `error_message` (optional)

`attempt_number` **MUST** begin at 1 and increase by exactly 1 per attempt in the same `ProviderCall`.

#### AttemptStatus (closed set)

`AttemptStatus` **MUST** be exactly one of:

- `Success`
- `RateLimited` (HTTP 429 or provider-specific rate-limit signal)
- `NetworkError` (DNS, connection refused, TLS, timeout, similar transport failures)
- `ServerError` (HTTP 5xx)
- `ClientError` (HTTP 4xx except 429, e.g. auth or malformed request)
- `Cancelled` (aborted by caller)
- `Other(string)` (escape hatch with free-form reason)

Writers **MUST NOT** emit additional status variants in v0.1.
Readers **MUST** reject unknown variants.

### 9.4 `ToolCall`

Fields:
- `tool_id`
- `input_hash`
- `output_hash`
- `side_effects_hash` (optional)

### 9.5 `RetrievalCall`

Fields:
- `index_id`
- `query_hash`
- `results_hash`

### 9.6 `PermissionGate`

Fields:
- `policy_id`
- `decision`
- `context_hash`

`decision` **MUST** be a string. v0.1 defines no closed enum. Producers **SHOULD** use lowercase verbs (for example: `allowed`, `denied`, `deferred`) but **MAY** use producer-specific values. Future versions may close this set.

### 9.7 `AssistantTurn`

Fields:
- `message_hash`
- `tool_calls_hash` (optional)

### 9.8 `SessionEnd`

Fields:
- `summary_hash` (optional)

## 10. Objects Directory (`objects/<hex>`)

Each object referenced by any event hash field **MUST** exist as a file under `objects/<hex>` where `<hex>` is the lowercase hex digest for the active `hash_algorithm`.

Rules:
- Object filenames **MUST** be hash digests.
- Object bytes **MUST** hash to their filename digest.
- Every object file **MUST** be referenced by at least one event. Writers **MUST NOT** include unreferenced objects, and verifiers **MUST** reject them: content outside the hash chain is not covered by the session head or by any signature, so it must not travel inside a bundle that otherwise verifies.
- Objects are opaque bytes; AGEF does not require object MIME metadata in v0.1.

## 11. Hashing Rules

v0.1 default algorithm is `sha256`.

Writers:
- **MUST** set `manifest.hash_algorithm`.
- **MUST** use that algorithm consistently for event linkage and object addressing.

Readers:
- **MUST** support `sha256`.
- **MAY** support `blake3`.
- **MUST** reject bundles declaring unsupported `hash_algorithm`.

Within CBOR-encoded events, hashes **MUST** be encoded as CBOR byte strings (major type 2) of length 32 for SHA-256 and BLAKE3. Hex string representation is used only in `manifest.json` (`session.head`) and in object filenames.

## 12. Serialization Rules

- Event payloads in `events.bin` **MUST** use canonical CBOR (RFC 8949 canonical form).
- `manifest.json` **MUST** be UTF-8 JSON with LF endings.
- JSON object keys in `manifest.json` **MUST** be sorted.
- Canonical encoding requirements apply to any structured CBOR payload used for event hashing.
- Timestamps in CBOR-encoded events **MUST** use CBOR tag 1 (epoch-based time, number).
- Producers **MAY** emit tag 1 timestamps as either integer epoch seconds (UTC) or floating-point values for sub-second precision.
- Readers **MUST** accept both integer and floating-point tag 1 timestamp encodings.
- The `akmon-journal` v0.1 reference implementation emits integer epoch seconds.
- Implementations **MAY** use any internal storage format; AGEF canonical-CBOR requirements apply only to events emitted in `events.bin` and to bytes used for event hashing.
- Timestamps in `manifest.json` **MUST** use RFC3339 strings.
- A reader **MUST** reject an event timestamp it cannot represent exactly (for example one outside its supported range). It **MUST NOT** clamp, substitute, or default such a value, because that would let `events.bin` bytes change without the reader noticing.

## 13. Verification Procedure

Given a bundle, verifier **MUST**:

1. Extract archive.
2. Parse `manifest.json`; reject on schema/version failure.
3. Read `events.bin` using 4-byte length-delimited framing.
4. For each event:
   - decode canonical CBOR,
   - recompute event hash,
   - verify `sequence` monotonicity,
   - verify all `parents` resolve to previously seen events,
   - verify all referenced content hashes resolve to files in `objects/`,
   - for `ProviderCall`, verify the `attempts` invariants of Section 9.3 (at least one attempt; `attempt_number` starting at 1 and increasing by exactly 1; `started_at` non-decreasing across attempts).
5. For each referenced object:
   - read bytes,
   - hash bytes with `manifest.hash_algorithm`,
   - compare to filename digest.
6. Confirm:
   - `manifest.event_count` equals decoded event count,
   - `manifest.object_count` equals object file count,
   - `manifest.session.head` equals terminal event hash,
   - `SessionStart` is reachable ancestor of head,
   - every file under `objects/` is referenced by at least one event (Section 10).

Verifiers **MUST** fail on first invariant violation in default operation. Verifiers **MAY** offer an optional "report-all mode" that continues past failures and emits a complete diagnostic report; behavior in this mode is implementation-defined.

Signature verification (Section 19), operator-attestation verification (Section 20), and timestamp verification (Section 21) are OPTIONAL and **independent** of the procedure above: a verifier **MUST** complete the integrity checks regardless of whether signatures, operator attestations, or timestamps are present, and their presence, absence, or validity **MUST NOT** affect the integrity verdict. Signatures and operator attestations are also independent of each other. Whether a timestamp is accepted does depend on the integrity verdict and, for target `signature`, on the signature result (Section 21.6).

## 14. Rejection Rules

A reader/verifier **MUST** reject if any of the following occur:

- unsupported `agef_version`,
- unsupported `hash_algorithm`,
- missing required manifest fields,
- invalid UUID or timestamp syntax in required manifest fields,
- malformed `events.bin` framing,
- non-canonical CBOR where canonical is required,
- unknown `EventKind`,
- unknown `AttemptStatus`,
- broken parent linkage,
- missing referenced object,
- object hash mismatch,
- sequence gaps or duplicates,
- head mismatch against manifest,
- unreferenced object files (Section 10),
- duplicate archive entries for normative paths, or malformed object filenames (Section 5), and in strict mode any violation of the strict archive rules (Section 5.1),
- event timestamps the reader cannot represent exactly (Section 12),
- `ProviderCall` attempts violating Section 9.3.

A reader **MAY** expose partial diagnostics for corrupted bundles but **MUST NOT** claim successful verification unless all required checks pass.

When signature verification is performed against a trusted key (Section 19), a well-formed `signatures[]` entry that fails to verify under a trusted key matching its `key_id` **MUST** cause rejection. Entries with the outcome **malformed** or **unsupported scheme** do not cause rejection by themselves (Section 19.4). This signature-level check is independent of, and subsequent to, the integrity-level rejection rules above.

When operator-attestation verification is performed (Section 20), a verifier **MUST NOT** attempt to verify an `operator_attestations[]` entry whose `statement_version` is not `"AGEF-OPERATOR-v1"` or whose `scheme` is not `"ed25519"` (domain-separation guard), and **MUST** treat an entry whose signed identity fields contain `\n` or `\r` as malformed. A well-formed entry that fails to verify under a trusted operator key matching its `key_id` **MUST** cause rejection. Entries with the outcome **malformed** or **unsupported scheme** do not cause rejection by themselves (Section 20.4). These checks are likewise independent of the integrity-level rules above.

When timestamp verification is performed with at least one trusted CA (Section 21), an entry with the outcome **invalid** **MUST** cause rejection. Entries with the outcome **malformed**, **unsupported**, or **untrusted** do not cause rejection by themselves. None of these outcomes changes the integrity verdict.

## 15. Compatibility and Evolution

- v0.x is pre-stable: breaking changes are permitted across minor lines.
- Within the `0.1.x` line, changes are additive: AGEF v0.1.2 introduces the OPTIONAL `manifest.signatures[]` envelope (Section 19), v0.1.3 the OPTIONAL `manifest.operator_attestations[]` envelope (Section 20), and v0.1.4 the OPTIONAL `manifest.timestamps[]` field (Section 21). An older `0.1.x` reader reads a bundle with any of them and ignores the fields it does not recognize.
- v0.1.4 also tightens the archive rules for strict verifiers (Section 5.1). An archive with, for example, owner names in its tar headers was accepted before and is now rejected in strict mode. Its events, objects, and signatures are not affected, so the same content can be packed again. Bundles written by the reference implementation already follow the rules.
- Future versions **SHOULD** preserve forward migration guidance.
- v1.0 is intended as first stable major.
- New event kinds in future majors **MUST** be version-gated.
- v0.1 readers **MUST NOT** silently ignore unknown required semantics, but **MUST** ignore unknown OPTIONAL manifest fields within a supported `0.1.x` line.

## 16. Security Considerations

AGEF provides tamper-evidence and portability; it does not provide identity attribution by itself.

Implications:
- AGEF v0.1.2 defines an OPTIONAL detached-signature layer (Section 19) for attributability; external signing tools **MAY** also be applied. Such a signature attests to the signing *key*, whose trust is established out of band.
- AGEF v0.1.3 defines an OPTIONAL operator-attestation layer (Section 20). A successful check proves only that a known *key* signed the claim; "verified" **MUST NOT** be presented as proof of the self-asserted identity string (`operator_id`/`display_name`/`role`/`org`). Binding a name to a key is an out-of-band trust decision.
- Bundles may contain sensitive content; storage and sharing controls **MUST** be handled by operators.
- Verification checks integrity, not semantic correctness of model/tool outputs.
- **A signature does not cover time.** Neither `AGEF-SIG-v1` (Section 19) nor `AGEF-OPERATOR-v1` (Section 20) covers a timestamp. `created_at` values, `session.created_at`/`ended_at`, and event timestamps come from the producer's clock. A valid signature does not prove *when* a session existed or was sealed. Deployments that must prove existence at a time **SHOULD** add a trusted timestamp (Section 21).
- **What a timestamp does not prove.** A timestamp proves that the stamped bytes existed no later than its time, to someone who trusts the TSA. It does not prove when the events happened, that the event times are right, that the record is complete, or who made it. It is an upper limit only: the session may be much older. A timestamp over the head statement does not show that any signature existed at that time. A timestamp over a signature does not show that the signature is valid; the verifier must check that separately. No timestamp covers operator attestations, producer data, or other manifest fields.
- **Timestamps can be stripped.** Nothing signs the `timestamps` field. Anyone who holds the file can remove, add, or reorder entries without breaking a signature. A bundle without a timestamp is not evidence that none was made. A verifier that needs a timestamp **MUST** require one (Section 21.6). Someone who can edit the file can also make a good entry fail, for example by adding a second, different signature under the same `key_id`.
- **Revocation is not checked.** Section 21 defines no revocation check. A token signed with a stolen and later revoked TSA key still verifies. Verifiers **MUST** state that revocation was not checked. Those who need the check can get the revocation lists or responses from the CA and keep them with the bundle.
- **TSA trust.** A timestamp is only as good as the TSA's clock and key and the CA that vouches for it. The CA certificate **MUST** come from a source the verifier trusts, never from the bundle. AGEF defines no renewal of old tokens. A token loses its value when its algorithms are broken.
- **Privacy.** A timestamp request shows the TSA a hash, and the TSA sees who asks. It does not show the session's content.
- **Untrusted text.** Every manifest string (for example `producer`, `key_id`, `scheme`, `target`, and operator identity fields) is attacker-controlled. Verifiers **SHOULD** escape control characters (C0, DEL, C1) and bidirectional or invisible format characters before displaying them, so a crafted bundle cannot forge verifier output on a terminal.
- **`key_id` is an unsigned hint.** No signature covers the `key_id` in `signatures[]` or `operator_attestations[]`. Anyone can change it. A verifier **MUST NOT** use it to say who signed. It **MUST** compute the `key_id` of the trusted key that validated the signature and report that one (Sections 19.4 and 20.4).
- **Integrity-only results.** For an unsigned bundle, or one whose signatures were not checked against a trusted key, a passing integrity check shows only that the contents are internally consistent with `session.head`. Anyone can modify the contents and recompute a consistent head. Verifiers **SHOULD** make clear in their output whether a signature was verified by a trusted key.

## 17. Implementation Notes (Non-Normative)

Known libraries often used for canonical CBOR implementations:

- Rust: `ciborium`
- Go: `fxamacker/cbor`
- Python: `cbor2`
- JavaScript/TypeScript: `cbor-x`

These are known to produce RFC 8949 canonical encoding when configured correctly. Implementers should validate canonical-encoding behavior with test vectors before claiming conformance.

### 17.1 Conformance Profiles

AGEF defines two conformance profiles in v0.1:

- **Bundle Profile**: an implementation that produces and/or consumes AGEF bundles per Sections 5-14.
- **Substrate Profile**: an implementation that maintains a content-addressed event journal compatible with AGEF semantics, but does not necessarily produce bundles directly.

A Substrate Profile implementation **MUST** be able to produce Bundle Profile output via an export pathway when required.

Akmon implements both profiles: `akmon-journal` is a Substrate Profile implementation, and `akmon bundle export`/`import`, `akmon seal`, and the standalone `agef-verify` verifier provide Bundle Profile capability (Akmon v2.0.0 and later; v3.0.0 enforces the clarified rejection rules of revision `v0.1.3-r1`). Sections 5.1 and 21 describe Akmon 3.1.0, which adds `akmon bundle timestamp` and the `--tsa-ca`, `--tsa-cert`, and `--require-timestamp` options of `akmon bundle verify` and `agef-verify`.

### 17.2 Capture Fidelity (Non-Normative)

AGEF proves that recorded evidence was not altered. It does not prove the recording was complete. A bundle built from another system's telemetry, such as OpenTelemetry GenAI traces, may carry only structure and metadata, without message content. Producers **SHOULD** record how complete their capture was inside the hashed session (for example in the `SessionStart` configuration object), so the claim is covered by the head and by any signature. Verifiers **SHOULD** surface it. Akmon records `capture_level` as `full`, `partial`, or `structural` for imported sessions.

## 18. Licensing Note for Spec Text

The normative spec text in `SPEC.md` is intended for CC BY 4.0 licensing.
Reference implementations may use different licenses.

## 19. Detached Signatures (v0.1.2, OPTIONAL)

AGEF v0.1.2 defines an OPTIONAL detached-signature envelope so a session's *attributability* can be verified by a third party, independently of the producer. Signing is additive: it never alters the event hash chain, the objects store, or any content hash. AGEF is not a cryptographic-identity or PKI standard (Section 3.2); this layer is a signature envelope only, and key trust is established out of band.

### 19.1 Signed Statement (`AGEF-SIG-v1`)

Signers do not sign the bare head hash. They sign a canonical, domain-separated UTF-8 statement. The statement **MUST** be encoded exactly as follows: fixed field order, a single `\n` (LF) after every line including the last, and no other whitespace:

```
AGEF-SIG-v1
agef_version:<manifest.agef_version>
hash_algorithm:<sha256|blake3>
session_id:<uuid>
head:<lowercase-hex-of-session-head>
```

All values are copied verbatim from the manifest. `agef_version` is the value the bundle declares, whatever it is (Section 1).

The `AGEF-SIG-v1` first line versions the statement independently of the bundle. Binding `session_id`, `hash_algorithm`, and `head` prevents a signature from being replayed as if it covered a different session, algorithm, or protocol.

### 19.2 Schemes

v0.1.2 defines one scheme:

- `ed25519` — a raw Ed25519 signature (RFC 8032) over the statement bytes. The public key is distributed as SPKI/PEM (openssl-compatible).

`ecdsa-p256` with X.509 is **reserved** for PKI-oriented deployments and **MAY** land in a later minor. Keyless/transparency-log schemes are out of scope for the `0.1.x` line. (OpenPGP was considered and rejected by the reference implementation: every pure-Rust OpenPGP implementation transitively requires the advisory-bearing `rsa` crate.)

### 19.3 Placement

Signatures live in `manifest.signatures[]` (Section 6). Because the head already commits to the entire DAG, a single signature authenticates the whole session; multiple entries allow counter-signing. Signatures are manifest metadata and are excluded from event hashing — adding or counter-signing never mutates the head or any event/object hash.

### 19.4 Verification

Signature verification is OPTIONAL and runs only after, and independently of, the Section 13 integrity checks. Given one or more trusted public keys, a verifier reconstructs the `AGEF-SIG-v1` statement (§19.1) from the manifest's `agef_version`, `hash_algorithm`, `session.id`, and `session.head`, then verifies each `signatures[]` entry under its named `scheme`.

The entry's `key_id` is an unsigned hint. The verifier **MUST** try every trusted key, not only the one that the `key_id` names. It **MUST** report the `key_id` computed from the trusted key that validated the signature. It **MAY** show the entry's own `key_id`, but only marked as claimed.

The verifier checks the form of each entry first, in this order:

1. `scheme` is not `"ed25519"` ⇒ **unsupported scheme**;
2. `statement_version` is not `"AGEF-SIG-v1"`, or `signature` is not valid hex ⇒ **malformed**.

Neither outcome is a failure by itself, even if the entry's `key_id` is that of a trusted key. The verifier **MUST NOT** report such an entry as verified. Every other entry is well-formed. Hex of the wrong length is well-formed in this sense, but no key validates it. Outcomes for well-formed entries:

- a trusted key validates the signature ⇒ **verified**, whatever `key_id` the entry states;
- no trusted key validates the signature, and the entry's `key_id` is that of a trusted key ⇒ **hard failure** (Section 14);
- no trusted key validates the signature, and none has the entry's `key_id` ⇒ **unverified (no key)** — integrity is still established and this is not a failure.

If no signatures are present, the bundle is **unsigned** — not a failure.

A verifier **MAY** offer a `require-signature` mode that fails unless a trusted key verified at least one signature. Absent, unverified, malformed, and unsupported signatures do not satisfy it. A verifier that depends on a signature **SHOULD** use this mode: without it, a damaged entry does not fail the run.

### 19.5 Offline Verification with `openssl`

Because `ed25519` signs the raw statement bytes, a third party can verify a signature with stock `openssl` and no AGEF tooling. Given the statement bytes in `statement.bin`, the detached signature bytes in `signature.bin`, and the signer's public key in `pubkey.pem`:

```
openssl pkeyutl -verify -pubin -inkey pubkey.pem -rawin -in statement.bin -sigfile signature.bin
```

An Ed25519 public key in SPKI DER form is the fixed 12-byte prefix `30 2a 30 05 06 03 2b 65 70 03 21 00` followed by the raw 32-byte public key (44 bytes total); `pubkey.pem` is the PEM encoding of those bytes. The `key_id` recorded in `manifest.signatures[]` is the lowercase-hex SHA-256 of the raw 32-byte key.

An `openssl` check of this statement proves only that the holder of the key signed the stated `session_id` and `head`. It does not, by itself, show that the bundle's events and objects hash to that head. That binding comes from the Section 13 integrity procedure, run by any conforming AGEF verifier or an independent re-implementation. A verifier that exports `openssl` artifacts **SHOULD** run Section 13 and the signature check first and refuse to emit artifacts for a bundle that fails either.

### 19.6 Trust Model

Public keys are distributed out of band; AGEF specifies no PKI, web-of-trust, or transparency log for signatures. A signature does not prove when it was made. Use a trusted timestamp for that (Section 21).

## 20. Operator Attestations (v0.1.3, OPTIONAL)

AGEF v0.1.3 defines an OPTIONAL operator-attestation envelope so a session's *human/role accountability* can be asserted and checked independently of who produced or sealed it. It records the accountable-operator axis that review, sign-off, and human-oversight processes need, without introducing a PKI, DID, directory, or cloud dependency. It can help *evidence* oversight or sign-off, for example dated, signed test records under EU AI Act Annex IV point 2(g), but it does not by itself satisfy any legal obligation. Note in particular that the minimum log fields of EU AI Act Art. 12(3) apply only to Annex III point 1(a) systems. It is additive: it never alters the event hash chain, the objects store, any content hash, the `signatures[]` envelope, or the `AGEF-SIG-v1` head statement (Section 19). An operator attestation is a *separately-signed* claim and is **never** folded into `AGEF-SIG-v1`.

### 20.1 Signed Statement (`AGEF-OPERATOR-v1`)

An operator signs a canonical, domain-separated UTF-8 statement. The statement **MUST** be encoded exactly as follows: fixed field order, a single `\n` (LF) after every line including the last, and no other whitespace. All four identity fields are inside the signed bytes, so the displayed strings are exactly what was signed; `display_name`, `role`, and `org` default to the empty string when unset, `operator_id` is required and non-empty, and none may contain `\n` or `\r`:

```
AGEF-OPERATOR-v1
agef_version:<manifest.agef_version>
hash_algorithm:<sha256|blake3>
session_id:<uuid>
head:<lowercase-hex-of-session-head>
operator_id:<...>
display_name:<...>
role:<...>
org:<...>
```

`agef_version` is the value the bundle declares, as in Section 19.1.

Binding `session_id` + `head` prevents lifting an attestation onto a different session. The `AGEF-OPERATOR-v1` first line and its additional fields domain-separate it from `AGEF-SIG-v1` (Section 19): because the first line and field set differ, an Ed25519 signature over one statement can never validate as the other.

### 20.2 Scheme

`ed25519` — a raw Ed25519 signature (RFC 8032) over the statement bytes, with the public key distributed as SPKI/PEM. This is the same primitive as Section 19, so an operator claim is verifiable with stock `openssl` over a second statement file (§20.6). `ecdsa-p256`/X.509 is **reserved**; keyless/transparency-log schemes are out of scope for the `0.1.x` line.

### 20.3 Placement

Attestations live in `manifest.operator_attestations[]` (Section 6), as manifest metadata excluded from event hashing. Multiple entries are allowed (e.g. operator plus reviewer/approver); a verifier reports all of them and **MUST NOT** collapse them into a single "the operator." Adding an attestation changes no event or object hash, does not affect any `signatures[]` entry, and — on an already-head-signed bundle — **MUST NOT** change `manifest.agef_version` (Section 1).

### 20.4 Verification

Operator verification is OPTIONAL and **independent** of both the Section 13 integrity checks and Section 19 head-signature verification. A verifier **MUST** reject any entry whose `statement_version` is not `"AGEF-OPERATOR-v1"` or whose `scheme` is not `"ed25519"` as a verification candidate **before** any signature check (domain-separation guard), and **MUST** treat an entry whose identity fields contain `\n` or `\r` as malformed. The form of each entry is checked first, in this order:

1. `scheme` is not `"ed25519"` ⇒ **unsupported scheme**;
2. `statement_version` is not `"AGEF-OPERATOR-v1"`, an identity field contains `\n` or `\r`, or `signature` is not valid hex ⇒ **malformed**.

As in Section 19.4, neither outcome is a failure by itself, even if the entry's `key_id` is that of a trusted operator key, and hex of the wrong length is well-formed but never validates.

For each well-formed entry, the verifier reconstructs the `AGEF-OPERATOR-v1` statement (§20.1) from the manifest's protocol-context fields (`agef_version`, `hash_algorithm`), the `session.id` and `session.head`, and the entry's stored identity fields, then checks it against every trusted operator key. As in Section 19.4, the entry's `key_id` is an unsigned hint, and the verifier **MUST** report the `key_id` of the key that validated the attestation. Outcomes for well-formed entries:

- a trusted key validates the signature ⇒ **verified**, whatever `key_id` the entry states;
- no trusted key validates the signature, and the entry's `key_id` is that of a trusted key ⇒ **hard failure** (Section 14);
- no trusted key validates the signature, and none has the entry's `key_id` ⇒ **unverified (no key)** — not a failure.

If no attestations are present, the session is **unattributed** — not a failure.

A verifier **MAY** offer a `require-operator` mode (no attestation verified by a trusted operator key ⇒ failure, including when entries are malformed or unsupported) and a `require-operator-key` mode (a specific trusted operator key **MUST** have validated an attestation; a matching `key_id` in the manifest is not enough, and the presence of arbitrary self-asserted text is never sufficient).

### 20.5 Honesty (Normative)

"Verified" **MUST** be presented as a property of the **key**, never of the self-asserted identity string. The `key_id` is a matching hint, never the trust anchor; trust in the `operator_id` → key mapping is established out of band. A verifier **MUST NOT** present a verified signature as proof that the named person, role, or organization approved the session — only that a signature by the matching key was checked. Self-asserted fields are attacker-controlled text and **SHOULD** be escaped or quoted on display.

`created_at` is not part of the signed statement; it is unverifiable, self-reported provenance and **MUST NOT** be treated as an anchored timestamp.

### 20.6 Offline Verification with `openssl`

As in §19.5, an operator claim is verifiable with stock `openssl` and no AGEF tooling. Given the `AGEF-OPERATOR-v1` statement bytes in `operator_statement.bin`, the detached signature in `operator_signature.bin`, and the operator public key in `operator_pubkey.pem`:

```
openssl pkeyutl -verify -pubin -inkey operator_pubkey.pem -rawin -in operator_statement.bin -sigfile operator_signature.bin
```

The operator public key uses the same Ed25519 SPKI encoding described in §19.5; the `key_id` is the lowercase-hex SHA-256 of the raw 32-byte operator key.

### 20.7 Trust Model

Operator public keys are distributed out of band; AGEF specifies no PKI, DID, web-of-trust, directory, or transparency log in v0.1.3. This preserves offline, no-cloud, `openssl`-only verification. The statement deliberately does not bind the head-signer's `key_id`: cross-session transplant is fully prevented by `session_id` + `head`, while "operator O attested head X" and "key S sealed head X" are established by checking the two axes independently. A future `AGEF-OPERATOR-v2` **MAY** add a `sig_key_id` line if single-signature endorsement semantics are ever needed.

## 21. Trusted Timestamps (v0.1.4, OPTIONAL)

A time-stamping authority (TSA) signs a hash together with its own clock reading. AGEF v0.1.4 defines an OPTIONAL field that stores such tokens in the bundle. A token shows that the stamped bytes existed no later than the token's time. All checks work offline.

Timestamps are additive. They do not change the events, the objects, any hash, the session head, any signature, or any operator attestation. They never affect the integrity verdict (Section 13).

### 21.1 Placement

Tokens live in `manifest.timestamps[]` (Section 6). Example entries:

```json
"timestamps": [
  {
    "key_id": "<key_id of the stamped signature>",
    "scheme": "rfc3161",
    "target": "signature",
    "token": "<base64>"
  },
  {
    "scheme": "rfc3161",
    "target": "head-statement",
    "token": "<base64>"
  }
]
```

- The array holds at most 16 entries. Writers **MUST NOT** add more.
- An entry **MUST** be a JSON object. Other JSON types, including an array with the values in order, are malformed.
- Verifiers **MUST** ignore fields of an entry that they do not know.
- A `key_id` of JSON `null` counts as absent. Writers **MUST** omit the field instead.
- The `token` is the `TimeStampToken` only. It is not the whole `TimeStampResp` that a TSA returns.
- Adding an entry **MUST NOT** change `agef_version` or any other field.

### 21.2 Targets

`target` names the bytes that the token covers.

| `target` | Stamped bytes | `key_id` |
|---|---|---|
| `head-statement` | the `AGEF-SIG-v1` statement (Section 19.1) | absent |
| `signature` | the `AGEF-TIMESTAMP-v1` statement (Section 21.3) | present |

- `head-statement` stamps the session head. It needs no signature, so it also works for an unsigned bundle.
- `signature` stamps one head signature, and through it the head. Use it to show that a signature existed at a time.

The token's message imprint is the hash of the stamped bytes. It is not the hash of the head alone, of the signature alone, or of the bundle file.

### 21.3 Stamped Statement (`AGEF-TIMESTAMP-v1`)

For target `signature`, the stamped bytes are a UTF-8 statement. It **MUST** be encoded exactly as follows: seven lines in this order, a single `\n` (LF) after every line including the last, and no other whitespace:

```
AGEF-TIMESTAMP-v1
agef_version:<manifest.agef_version>
hash_algorithm:<sha256|blake3>
session_id:<uuid>
head:<lowercase-hex-of-session-head>
key_id:<key_id-of-the-signatures-entry>
signature:<signature-of-that-entry>
```

- The first five values are fixed text or copied verbatim from the manifest.
- `key_id` is copied verbatim from the timestamp entry. It **MUST** be 64 lowercase hex characters.
- `signature` is copied verbatim from the `signatures[]` entry with the same `key_id`. It **MUST** be 128 lowercase hex characters.
- The manifest **MUST** hold exactly one signature value under that `key_id`. Several entries with the same `key_id` and the same `signature` count as one value. With none, or with different values, no statement exists.

The first line separates this statement from `AGEF-SIG-v1` and `AGEF-OPERATOR-v1`.

### 21.4 Requesting a Token

This section is for writers.

- The request **SHOULD** use SHA-256 for the message imprint, a random nonce, and `certReq` set to TRUE. With `certReq`, the TSA puts its certificate in the token.
- The writer **MUST** extract the `TimeStampToken` from the response. It **MUST NOT** store anything if the TSA did not grant the request (status 0 or 1).
- Before it stores a token, the writer **MUST** check that the token covers the stamped bytes. If the writer sent the request itself, it **MUST** also check the nonce.

### 21.5 Verifying an Entry

The verifier supplies the CA certificates that it trusts for timestamps. AGEF defines no default list. A certificate from the bundle **MUST NOT** be trusted because it is in the bundle. The verifier **MAY** also supply TSA certificates for tokens that do not carry their own. Those are not trusted; they only help to build the chain.

If `timestamps` is present and is not an array, the verifier reports it as malformed. Otherwise it checks the first 16 entries, each on its own. If there are more, it reports that the rest were not checked.

**Step 1. Read the entry.** Check in this order:

1. The entry is an object with string fields as in Section 6. Otherwise: malformed.
2. `scheme` is `rfc3161`. Otherwise: unsupported.
3. `target` is a known value. Otherwise: unsupported.
4. `key_id` is present exactly when `target` is `signature`. Otherwise: malformed.
5. `token` is canonical base64 and at most 65536 bytes of DER. Line breaks, missing padding, the URL alphabet, and non-zero bits under the padding make it malformed.

**Step 2. Parse the token.** It **MUST** be one DER `ContentInfo` with CMS `SignedData` (RFC 5652) over a `TSTInfo` (RFC 3161). Each of these makes it malformed:

- bytes after the token, indefinite or non-minimal lengths, or non-minimal integers,
- a `SignedData` version other than 3, content other than `TSTInfo`, or a `TSTInfo` version other than 1,
- no `SignerInfo` or more than one, or one whose digest algorithm is not listed in `digestAlgorithms`,
- more than 16 certificates,
- a signed attribute that appears twice, or that has more than one value where one is required,
- a missing `contentType` (which must name `TSTInfo`), `messageDigest`, or signing-certificate attribute (`SigningCertificate` or `SigningCertificateV2`),
- a `genTime` that is not `YYYYMMDDhhmmss[.fraction]Z`.

A digest algorithm other than SHA-256, SHA-384, or SHA-512, or a critical `TSTInfo` extension, makes the token unsupported.

**Step 3. Find the signer certificate.** Look in the token and in the supplied TSA certificates for one that the token's signer identifier names. If several match, use the one that the first certificate identifier of each signing-certificate attribute names by its hash. The same certificate **MUST** be used for all later checks. If none is found, the outcome is untrusted.

**Step 4. Check the content.**

1. The first certificate identifier of each signing-certificate attribute names the signer certificate. Its hash **MUST** match that certificate, and so **MUST** its issuer and serial number if it states them. If the token has both `SigningCertificate` and `SigningCertificateV2`, this applies to the first identifier of each. Further identifiers name other certificates of the chain, such as CA certificates. They are parsed, but the verifier **MUST NOT** compare them with the signer certificate.
2. The signer certificate may sign timestamps (Section 21.7).
3. If `TSTInfo` names a TSA, the name is the subject or a subject alternative name of the signer certificate.
4. The `messageDigest` attribute is the digest of the `TSTInfo` bytes.
5. The stamped bytes, rebuilt from the manifest (Sections 21.2 and 21.3), hash to the message imprint, with the hash algorithm that the imprint names. If no statement exists, this check fails.
6. The signature over the signed attributes verifies with the signer certificate's key.

**Step 5. Check the chain.** The signer certificate chains to a supplied CA at the token's `genTime` (Section 21.7).

**Outcomes:**

- **verified**: all checks pass.
- **invalid**: the signer chains to a trusted CA, but a check of step 4 fails. Also: a path leads to a trusted CA, but a certificate on it, the trusted CA included, was outside its validity at `genTime`, a CA's key usage does not allow signing certificates, or the trusted CA's path length constraint is exceeded. This is a hard failure (Section 14).
- **untrusted** (`untrusted_no_anchor` in the reference implementation): no CA was supplied, the signer certificate was not found, or there is no path to a supplied CA. A certificate without `cA` TRUE cannot issue another certificate on a path. In the reference implementation, a path also does not count if it exceeds the path length constraint of an intermediate CA, or if a CA key on it is an RSA key outside 2048 to 8192 bits (Section 21.7). This outcome applies even if step 4 also failed, because anyone can make such a token. The verifier **SHOULD** mention the other defect.
- **unsupported**: the verifier cannot check an algorithm or feature that another tool may accept. It **MUST NOT** report this as invalid.
- **malformed**: the entry or the token is not well formed.

### 21.6 Accepting a Timestamp

A verified token is not enough. A verifier **MUST NOT** present a time as established unless all of these hold:

1. The outcome is **verified**.
2. The integrity checks of Section 13 passed. Otherwise the stamped head does not stand for the bundle's contents.
3. For target `signature`: a trusted key verified that signature (Section 19.4), and the `key_id` of that key is the `key_id` in both the signature entry and the timestamp entry. A signature relabelled with another key's `key_id` does not count.

For an accepted timestamp, a verifier reports `genTime`, the accuracy if the token states one, and that revocation was not checked. If it shows the time of any other entry, it **MUST** mark it as a claim.

A verifier **SHOULD** warn, without failing, when an accepted timestamp:

- is earlier than the last event, allowing for the stated accuracy. The stamped head covers that event, so the event time is wrong.
- is later than the verifier's own clock, allowing for the stated accuracy. The reference implementation also allows one minute.

A verifier **MAY** offer a `require-timestamp` mode that fails unless at least one timestamp is accepted.

### 21.7 Certificate Rules

**Signer certificate:**

- It **MUST** have an extended key usage extension that is critical and lists `id-kp-timeStamping` and nothing else (RFC 3161 Section 2.3).
- If it has a key usage extension, that extension **MUST** contain `digitalSignature` or `nonRepudiation`, or both, and no other bit.
- A signer certificate that is itself a CA certificate makes the outcome unsupported in the reference implementation.

**CA certificates,** both the trusted one and those between it and the signer:

- Each **MUST** have basic constraints with `cA` TRUE. One exception: a trusted CA **MAY** be a self-signed X.509 v1 certificate, which cannot carry the extension.
- If a CA certificate has a key usage extension, it **MUST** contain `keyCertSign`.
- Path length constraints apply, including that of the trusted CA. The reference implementation treats the two cases differently:
  - Trusted CA: self-issued intermediate certificates do not count (RFC 5280 Section 4.2.1.9). If the constraint is exceeded, the outcome is invalid.
  - Intermediate CA: every CA certificate below it counts, self-issued or not. If the constraint is exceeded, the outcome is untrusted, not invalid. This is stricter than RFC 5280, so another tool may accept such a chain.
- If a CA certificate has an extended key usage extension without `id-kp-timeStamping` and without `anyExtendedKeyUsage`, the outcome is unsupported. Tools disagree on what it means.
- An unknown critical extension in the trusted CA certificate makes the outcome unsupported.

**Trusted CAs:**

- A verifier **MUST NOT** accept a certificate that may not issue others as a trusted CA. A TSA's own certificate is not a trust anchor.
- A trusted CA does not have to be self-signed.

**Validity:** the signer certificate and every CA certificate, including the trusted one, **MUST** be valid at the token's `genTime`. The verifier's own clock does not matter. A token stays verifiable after its certificates expire.

**Revocation** is not checked (Section 16).

**Algorithms** that the reference implementation checks, for the token and for the chain: RSA (PKCS #1 v1.5 and PSS, 2048 to 8192 bits) with SHA-256, SHA-384, or SHA-512; ECDSA on P-256 or P-384 with SHA-256 or SHA-384; and Ed25519 (in the token only with SHA-512 as the digest algorithm). Anything else is unsupported, with one exception. An RSA key outside 2048 to 8192 bits gives unsupported only when it is the signer's own key. When it is the key of a CA in the chain, the trusted CA included, the reference implementation reports untrusted.

### 21.8 Offline Verification with `openssl`

OpenSSL 3 can check a token without AGEF tooling. Write the stamped bytes to `statement.bin` and the decoded token to `token.der`:

```
openssl ts -verify -data statement.bin -in token.der -token_in -CAfile tsa-ca.pem -partial_chain -attime <genTime-as-unix-seconds>
```

- `tsa-ca.pem` is the CA certificate, obtained from the TSA and not from the bundle.
- `-partial_chain` allows a CA certificate that another CA signed.
- `-attime` keeps the check working after the certificates expire.
- If the token does not carry its signer certificate, add `-untrusted tsa-cert.pem`.

This check covers the token only. The binding of the head to the content comes from Section 13, and for target `signature` the signature still has to be verified (Section 19).

### 21.9 Test Vector

These values come from the reference implementation (Section 17.1), which signed `examples/minimal-bundle/reference.agef` with a public test key. The key is the Ed25519 key of RFC 8032 Section 7.1, TEST 1. **Do not use it for anything else.** Ed25519 signatures are deterministic, so the values can be reproduced.

`akmon bundle sign` changes the `agef_version` of this unsigned bundle from `0.1.1` to `0.1.3` before it signs. That is allowed because nothing was signed yet (Section 1).

Inputs:

| Field | Value |
|---|---|
| private key (seed) | `9d61b19deffd5a60ba844af492ec2cc44449c5697b326919703bac031cae7f60` |
| public key | `d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a` |
| `agef_version` | `0.1.3` |
| `hash_algorithm` | `sha256` |
| `session.id` | `44b87e14-937e-4f1f-bcea-eb02efe81be3` |
| `session.head` | `66405ca6517c78d1bea3d69d5438bd6b7714c4ce5024ce2aa8ca7289c460b1f6` |

Target `head-statement`. The `AGEF-SIG-v1` statement, 171 bytes with the final LF:

```
AGEF-SIG-v1
agef_version:0.1.3
hash_algorithm:sha256
session_id:44b87e14-937e-4f1f-bcea-eb02efe81be3
head:66405ca6517c78d1bea3d69d5438bd6b7714c4ce5024ce2aa8ca7289c460b1f6
```

SHA-256 (the message imprint):

```
cd01e9f494f37d6d800e8461912e2ff20780b000a1e1f96083a2b3753d13aa8b
```

Target `signature`. The `AGEF-TIMESTAMP-v1` statement over the key's Ed25519 signature of the statement above, 388 bytes with the final LF:

```
AGEF-TIMESTAMP-v1
agef_version:0.1.3
hash_algorithm:sha256
session_id:44b87e14-937e-4f1f-bcea-eb02efe81be3
head:66405ca6517c78d1bea3d69d5438bd6b7714c4ce5024ce2aa8ca7289c460b1f6
key_id:21fe31dfa154a261626bf854046fd2271b7bed4b6abe45aa58877ef47f9721b9
signature:ff1d79d74b200a461dcc211edbfcb7e362a11ccebd0b717ac6e721539fa373a50aa85f01876306e56f9f7c8a675ac18d0efa070b992e2bb03d358498a0601b09
```

SHA-256 (the message imprint):

```
ee4fed78d643236170f51350039ee98d03e6990841420bb730fe9179fd3d1e2f
```
