# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html) for specification text revisions.

## [0.1.3-r1] - 2026-11-01

Editorial and verification-rule clarifications. There is no wire-format change and no new `agef_version` value; every valid v0.1.1–v0.1.3 bundle produced by a conforming writer remains valid. The clarified rules match what the reference implementation (Akmon v3.0.0) enforces.

### Changed
- **Section 5 (archive):** a verifier **MUST** reject duplicate entries for `manifest.json`, `events.bin`, or the same `objects/<hex>` path, and object filenames that are not exactly the lowercase hex digest length. A non-regular entry (symlink, hard link, device) **MUST NOT** be read as evidence, and in strict mode **MUST** cause rejection. Verifiers **MAY** reject unknown files by default (strict mode) and **SHOULD** offer an option to ignore them. A configurable decompressed-size limit is **RECOMMENDED**.
- **Section 10 / 13 / 14 (objects):** unreferenced object files **MUST NOT** be written and **MUST** be rejected, because content outside the hash chain is not covered by the head or any signature.
- **Section 12 / 14 (timestamps):** a reader **MUST** reject an event timestamp it cannot represent exactly, rather than clamping or defaulting it.
- **Section 13 / 14 (`ProviderCall`):** the Section 9.3 attempt invariants are now an explicit verification step and rejection rule.
- **Section 6:** `agef_version` text now lists `0.1.1`/`0.1.2`/`0.1.3`, consistent with Section 1 (it previously said only `"0.1.1"`).
- **Section 16 (security):** time is not signed by either statement, so a signature does not prove *when*. The section recommends external RFC 3161 tokens, recommends escaping untrusted manifest text on display, and asks verifiers to state clearly whether a passing result was integrity-only.
- **Section 19.5 / 19.6:** an `openssl` check proves only that a key signed `session_id` + `head`. The binding to content comes from the Section 13 procedure. Adds an interim external RFC 3161 recipe.
- **Section 17:** Akmon now implements both conformance profiles. New non-normative Section 17.2 on recording capture fidelity inside the hashed session.

### Corrected
- **Section 20 and the 0.1.3-seed entry below** said operator attestations address EU AI Act Art. 14 / Art. 12(3). That overstated their scope. An attestation can help *evidence* oversight or sign-off, but it does not satisfy a legal obligation by itself, and the Art. 12(3) minimum fields apply only to Annex III point 1(a) systems.

## [0.1.3-seed] - 2026-06-06

### Added
- **OPTIONAL operator attestations (`manifest.operator_attestations[]`).** AGEF v0.1.3 adds an additive, OPTIONAL operator-attestation envelope (new Section 20) binding an accountable operator/human identity to the session head — addressing the EU AI Act Art. 14 / Art. 12(3) accountability axis without PKI/DID/cloud. Absence means the session is "unattributed" (still fully valid). Each entry carries `scheme` (`ed25519`), `key_id` (lowercase-hex SHA-256 of the raw 32-byte operator public key), `statement_version` (`AGEF-OPERATOR-v1`), the signed identity fields `operator_id`/`display_name`/`role`/`org`, `signature` (lowercase hex), and a non-signed `created_at`.
- **`AGEF-OPERATOR-v1` signed statement**, domain-separated from `AGEF-SIG-v1` (distinct first-line tag + field set), binding `session_id` + `head` to prevent transplanting an attestation onto another session. Identity fields are signed and MUST contain no `\n`/`\r`.
- Offline `openssl` verification recipe for the operator statement, and `require-operator` / `require-operator-key` verification modes; per-attestation outcomes (verified / hard failure / unverified-no-key / unattributed).
- **Normative honesty rule:** "verified" attaches to the operator *key*, never to the self-asserted identity string; trust in the name → key mapping is out of band.

### Changed
- Section 3.2 adds an explicit non-goal: AGEF is not a human-identity, PKI, or DID standard; the operator binding is a separately-signed claim with out-of-band key trust.
- Sections 1/13/14/15/16 record v0.1.3 as an additive minor and extend verification independence, rejection rules, compatibility, and security notes to the operator layer. v0.1.1 and v0.1.2 readers read v0.1.3 bundles unchanged, ignoring the new field.

## [0.1.2-seed] - 2026-06-06

### Added
- **OPTIONAL detached signatures (`manifest.signatures[]`).** AGEF v0.1.2 adds an additive, OPTIONAL detached-signature envelope over the session head (new Section 19). Absence means the bundle is unsigned. Each entry carries `scheme` (`ed25519`), `key_id` (lowercase-hex SHA-256 of the raw 32-byte public key), `statement_version` (`AGEF-SIG-v1`), `signature` (lowercase hex), and a self-reported `created_at`.
- **`AGEF-SIG-v1` signed statement.** Signers sign a canonical, domain-separated UTF-8 statement binding `agef_version`/`hash_algorithm`/`session_id`/`head` (fixed field order, LF after every line), not the bare head hash.
- Offline verification recipe using stock `openssl pkeyutl -verify … -rawin`, including the fixed 12-byte Ed25519 SPKI DER prefix.
- OPTIONAL `require-signature` verification mode; per-signature outcomes (verified / hard failure / unverified-no-key / unsigned).

### Changed
- Section 3.2 non-goal reworded: AGEF remains not a PKI/identity *standard*, but now offers an OPTIONAL signature layer that mandates no PKI, key distribution, keyless/Sigstore, or transparency log.
- Section 1 / Section 15 clarify that v0.1.2 is an additive minor: `0.1.x` readers **MUST** accept any `0.1.x` bundle and ignore unknown manifest fields, so v0.1.1 readers read v0.1.2 bundles unchanged.

## [0.1.1-seed] - 2026-04-26

### Added
- Conformance Profiles guidance defining:
  - **Bundle Profile** (Sections 5-14 bundle producer/consumer behavior)
  - **Substrate Profile** (AGEF-compatible journal substrate with export path to Bundle Profile)
- Explicit implementation note that internal storage format is implementation-defined; canonical CBOR requirements apply to `events.bin` and event-hashing bytes, not internal persistence.

### Changed
- Clarified v0.1 event-parent invariant: every non-`SessionStart` event must have exactly one parent equal to the immediately preceding event by sequence.
- Clarified timestamp encoding rules:
  - producers may emit CBOR tag 1 timestamps as integer or float,
  - readers must accept both forms,
  - `akmon-journal` v0.1 reference behavior is documented as integer-seconds emission.

### Fixed
- **`agef_version` wire format clarification.**
  `manifest.json` `agef_version` MUST be a three-part semantic version string. For AGEF v0.1.1 the value is `"0.1.1"`. Earlier 0.1.0-seed documentation suggested a two-part form (`"0.1"`); that wording is corrected. The three-part form has always been required by the reference implementation and is now reflected in the specification text.

## [0.1.0-seed] - 2026-04-26

### Added
- Initial public publication of the AGEF v0.1 pre-stable specification (`SPEC.md`).
- Initial repository scaffolding with governance and examples directories.
