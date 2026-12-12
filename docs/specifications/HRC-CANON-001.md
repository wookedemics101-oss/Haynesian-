# HRC-CANON-001 — Canonical Serialization and Digest Specification

**Version:** 1.0.0-draft  
**Canonicalization version:** `HRC-CANON-001/1.0`  
**Scope:** Ecosystem-wide standard for HRC-GRIDIRON, Temporal Atlas, MARS-SEPE, TCRPP, and the Independent Verifier  
**Posture:** Design specification; HOLD retained; not implemented

## 1. Verification and hydration pipeline

Every ecosystem producer and verifier MUST execute this pipeline in the stated order, rejecting ambiguous or malformed inputs rather than silently repairing them:

`Raw Bytes -> Strict Parse -> Schema Validation -> Canonicalization -> Digest Verification -> Hydration -> Deep Immutability Audit`

Deep immutability is an in-memory property; it cannot establish that serialized inputs are authentic. Authenticity MUST be established before hydration through digest verification and trusted genesis/authority checks.

## 2. Byte, encoding, and Unicode rules

- **UTF-8 only; no BOM:** Input must be valid UTF-8. Reject a UTF-8 byte-order mark (`0xEF 0xBB 0xBF`) at the beginning of input and reject invalid UTF-8 sequences.
- **No invalid surrogate values:** Reject unpaired or invalid Unicode surrogate code points (`U+D800`–`U+DFFF`). A valid UTF-16 surrogate pair in escaped JSON is accepted only when the parser decodes it to the corresponding Unicode scalar value; surrogate code points must not remain in hydrated strings.
- **NFC:** Every string value and object key must already be Unicode Normalization Form C (NFC). Reject non-NFC strings; do not normalize them during verification.
- **Canonical JSON strings:** Emit Unicode scalar values as UTF-8, escaping quotation marks, reverse solidus, and control characters using the JSON escaping rules in RFC 8785. Do not apply HTML escaping or any additional Unicode normalization.

## 3. Strict JSON parse and type rules

- **Duplicate keys (FIX-10):** Reject any JSON object containing duplicate keys at any depth. The strict parser must detect duplicates before constructing a mapping (for example, with an `object_pairs_hook`).
- **Mapping keys (FIX-11):** Only strings are permitted as mapping keys, both at parse and canonicalization time. Reject integer, float, boolean, null, tuple, or other keys.
- **Boolean/integer separation (FIX-09):** Booleans and integers are disjoint types. In Python, check `bool` before `int` or numeric types. `true`/`false` must never be accepted where an integer or probability number is required.
- **Integer bounds:** Integers must be exact signed 64-bit values in `[-2^63, 2^63 - 1]`. Encode them as base-10 JSON integers without leading zeros, exponent notation, or silent promotion to float.
- **Finite floats:** Reject NaN, positive infinity, and negative infinity (`allow_nan=False`). Normalize `-0.0` to `0.0`. Format finite IEEE-754 binary64 values using the shortest decimal representation that round-trips to the same value, aligned with the number-formatting rules of JCS / RFC 8785: fixed decimal notation when the decimal exponent is in `[-6, 20]`, lowercase `e` exponential notation otherwise, and no ambiguous trailing `.0`. Do not silently round or renormalize a malformed probability distribution during verification.
- **Unsupported values:** Reject custom classes, callables, `bytes`, unsupported objects, and unsupported nested types. An implicit `str(obj)` fallback is prohibited.
- **Raw syntax versus canonical bytes:** Strict parsing validates the supplied JSON syntax and values. Canonicalization produces the unique canonical byte sequence used for digest calculation; whitespace or escape spelling in valid input is not itself part of the digest. Ambiguous values are rejected, not repaired.

## 4. Canonical type normalization

| Source type | Canonical representation |
|---|---|
| Enum | Exact string `.value`; the value must itself satisfy the string rules above. |
| `datetime` | Must be timezone-aware UTC. Reject naive or non-UTC values. Format as `YYYY-MM-DDTHH:MM:SS.ffffffZ` (six fractional digits and literal `Z`). |
| `dict` / `MappingProxyType` | JSON object; string keys sorted lexicographically by their UTF-8 byte sequences; no insignificant whitespace (`separators=(',', ':')`). |
| `tuple` / `list` | JSON array preserving element order. |
| `set` / `frozenset` | JSON array sorted by each element's canonical UTF-8 byte string. Reject distinct members that produce duplicate canonical bytes. |
| `None`, `bool`, `int`, `float`, `str` | JSON null, boolean, bounded integer, finite binary64 number, or NFC string, subject to Section 3. |

Canonical output is UTF-8 without a BOM. Object-key order uses UTF-8 bytewise lexicographic order, not locale-dependent ordering. The canonicalization version identifies these rules and MUST be carried into every digest construction.

## 5. Cryptographic domain separation and genesis trust

### 5.1 Domain-separated record digest (FIX-12)

Every record digest binds its record-domain identifier (`D_record`), canonicalization version (`V_canon`), and canonical payload bytes (`C_record`) using SHA-256:

`H_record = SHA256(uint32_be(len(D_record)) || D_record || uint32_be(len(V_canon)) || V_canon || C_record)`

`D_record` and `V_canon` are their exact UTF-8 bytes. Lengths count bytes, not characters, and must fit an unsigned 32-bit integer; reject oversized values. `C_record` is the canonical UTF-8 serialization of the schema-validated record payload with `record_sha256` excluded. The fields are concatenated exactly as shown; the two length prefixes make their boundaries unambiguous. Digest output is the lowercase 64-character hexadecimal representation of the SHA-256 result.

A verifier MUST determine the expected domain identifier from the independently selected schema/ruleset and record class, not from an untrusted producer-selected domain field. Identical canonical payload bytes under different domain identifiers or canonicalization versions produce different digests.

### 5.2 Registered domain identifiers

| Domain identifier (`D_record`) | Artifact / record class |
|---|---|
| `HRC.MARS.MARKET_IDENTITY.V1` | `MarketIdentityRecord` |
| `HRC.MARS.EVENT_DEFINITION.V1` | `EventDefinitionRecord` |
| `HRC.MARS.RELATIONSHIP.V1` | `MarketRelationshipRecord` |
| `HRC.MARS.SETTLEMENT_COMPAT.V1` | `SettlementCompatibilityRecord` |
| `HRC.SEPE.JOINT_PROBABILITY.V1` | `JointProbabilityRecord` |
| `HRC.MARS.MARKET_EVALUATION.V1` | `MarketEvaluationRecord` |
| `HRC.VERIFIER.EXECUTION.V1` | `VerificationExecutionRecord` |
| `HRC.VERIFIER.FINDING.V1` | `VerificationFindingRecord` |
| `HRC.ATLAS.CHECKPOINT.V1` | Temporal Atlas checkpoint |
| `HRC.STREAM.MANIFEST.V1` | Telemetry stream manifest |

Adding or changing a domain identifier requires a versioned update to this registry and compatible verifier rules. Domain identifiers are type boundaries; a digest from one record class cannot be substituted for a different class.

### 5.3 Trusted genesis authentication (FIX-13)

A valid hash chain proves internal linkage only; it does not authenticate origin. Every chain's genesis record MUST be anchored by an externally trusted signature, pinned authority key, or another governed trust anchor before the independent verifier accepts any downstream record. The verifier must receive the trust anchor independently of the untrusted record chain and validate the applicable authority, signature, and key status under its ruleset. A self-asserted or merely hash-consistent genesis is not authenticated.

## 6. Adversarial compliance gates

HRC-CANON-001 conformance includes, at minimum:

| Fixture | Adversarial condition | Required result |
|---|---|---|
| FIX-09 | Boolean supplied where an integer or probability is required | Reject as wrong type |
| FIX-10 | Duplicate JSON object keys at any depth | Reject during strict parsing |
| FIX-11 | Non-string mapping key | Reject during parsing or canonicalization |
| FIX-12 | Identical payload reused under incompatible digest domains or canonicalization versions | Produce domain/version-specific digests; reject cross-domain substitution |
| FIX-13 | Unauthenticated genesis record | Reject the chain and all dependent records |

Conformance must also verify UTF-8/BOM handling, surrogate and NFC rejection, signed 64-bit boundaries, finite float formatting and negative-zero normalization, canonical mapping/set ordering, unsupported-object rejection, and digest recomputation over the exact canonical bytes.

## 7. Status and limitations

This document defines the proposed ecosystem contract; it does not establish that a producer, verifier, signature authority, or implementation conforms. Tests have not been executed and implementation has not been verified. Any unresolved trust-anchor policy, signature algorithm, key lifecycle, or verifier deployment authorization must be specified by the applicable governance ruleset before operational use. Production HOLD remains in force.