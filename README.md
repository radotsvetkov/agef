# AGEF (Agent Governance Evidence Format)

AGEF is an open specification for portable, tamper-evident AI-agent session evidence. It defines how a session can be represented as content-addressed objects plus merkle-linked events so evidence can be verified offline, transferred across systems, and reviewed by independent tools.

**Status:** `v0.1.4` (pre-stable).

On top of the baseline bundle format, AGEF defines three optional, additive layers:

- **Detached signatures** (`manifest.signatures[]`, added in v0.1.2) let anyone holding the signer's public key confirm that a session was sealed by a particular key, independently of the producer. See `SPEC.md` Section 19.
- **Operator attestations** (`manifest.operator_attestations[]`, added in v0.1.3) record which accountable operator or role stands behind a session. This is a separately-signed claim whose key trust is established out of band. See `SPEC.md` Section 20.

- **Trusted timestamps** (`manifest.timestamps[]`, added in v0.1.4) store RFC 3161 tokens from a time-stamping authority. They show that the session head, or one signature over it, existed no later than a given time. See `SPEC.md` Section 21.

The presence of its field signals a layer, not `agef_version`. New bundles currently declare `"0.1.3"`, with or without timestamps. Every signature covers `agef_version`, so it never changes once a bundle is signed, attested, or timestamped. Every layer is additive: an older reader still reads a newer bundle and ignores the fields it does not recognize.

The reference implementation is [Akmon](https://github.com/radotsvetkov/akmon). Akmon v2.0.0 and later ship bundle export and import, with journaling in `akmon-journal`. Akmon v3.0.0 adds `akmon seal`, which seals a session into a signed bundle in one step. Akmon 3.1.0 (commit `b37acb4`) implements this specification: it adds and checks timestamps and enforces the strict archive rules. Its standalone `agef-verify` binary checks a bundle without the rest of Akmon.

**What a verification proves.**

- A passing integrity check shows that the bundle is consistent with its session head.
- A verified signature also shows that a trusted key signed that head. It does not prove *when*.
- An accepted timestamp also shows that the stamped bytes existed no later than the stated time, if you trust the time-stamping authority. It does not prove when the session ran. Certificate revocation is not checked.

See `SPEC.md` Section 16 for the limits. Section 21.9 has a test vector for the timestamp statement.

## Conformance Profiles

AGEF v0.1 defines two conformance profiles:

- **Bundle Profile** - produces and/or consumes AGEF bundles per `SPEC.md` Sections 5-14.
- **Substrate Profile** - maintains AGEF-compatible content-addressed session journals, without necessarily emitting bundles directly.

A Substrate Profile implementation must be able to produce Bundle Profile output through an export pathway.

## Repository Layout

- `SPEC.md` - normative AGEF specification text.
- `GOVERNANCE.md` - current governance model and evolution path.
- `examples/` - interoperability-oriented examples and scaffolding.

## Licensing

- Specification text (`SPEC.md` and other normative docs): **CC BY 4.0**
- Code and repository implementation artifacts: **Apache-2.0**

## Get Involved

Contributions, review feedback, and interoperability notes are welcome.  
Please start with `GOVERNANCE.md` for process and decision flow.
