# HRC-CANON-001 — Canonical Serialization and Digest Specification

**Version:** 1.0.0-draft (design baseline; amendments incorporated, not frozen)  
**Canonicalization version:** `HRC-CANON-001/1.0`  
**Scope:** Ecosystem-wide standard for HRC-GRIDIRON, Temporal Atlas, MARS-SEPE, TCRPP, and the Independent Verifier  
**Posture:** Design specification; HOLD retained; not implemented; tests not executed

## 1. Purpose and verification pipeline

This standard defines a versioned canonicalization profile and digest construction shared by ecosystem producers and independent verifiers. A canonical digest establishes integrity relative to the canonical payload and digest construction. It does not, by itself, establish who created a record, whether its source evidence is truthful, or whether the record is admissible. Those are separate authentication, evidence, and governance checks.

Every producer and verifier MUST execute the following pipeline in order and reject ambiguous or malformed inputs rather than silently repairing them:

`Raw Bytes -> Strict UTF-8/JSON Parse -> Schema and Type Validation -> Canonicalization -> Domain-Separated Digest Verification -> Genesis/Authority Authentication -> Reference/Dependency Verification -> Hydration -> Deep Immutability Audit`

A failure at any stage stops processing for that record; content is not truncated, partially parsed, normalized, rounded, or skipped. The verifier retains a SHA-256 digest of the exact raw input bytes in its rejection finding when bytes were received. This raw-input digest is a locator for the rejected bytes, not proof of authenticity.

Deep immutability is an in-memory property only. It cannot establish authenticity of the serialized source. Digest, signature, trust-anchor, and reference checks occur before hydration; immutability is checked after hydration and must not alter the verified source bytes.

## 2. Governed resource limits

Strict parsing and canonicalization MUST use a versioned schema profile or verification policy that defines positive finite limits for:

- maximum raw record size in bytes;
- maximum nesting depth;
- maximum object members per object;
- maximum array length;
- maximum UTF-8 byte length of a string;
- maximum numeric-token length in bytes; and
- maximum records in a verification batch.

The applicable limits and policy digest are part of the verification context and findings. An absent, unauthenticated, or unsupported limits profile makes verification `UNVERIFIED`; runtime defaults must not silently substitute for it. Exceeding any limit produces deterministic `CANON_LIMIT_EXCEEDED`; a missing profile produces `CANON_LIMIT_PROFILE_MISSING`. The verifier must not truncate, partially parse, or continue with skipped content.

## 3. Byte, encoding, and Unicode rules

- **UTF-8 only; no BOM:** Input must be valid UTF-8. Reject a UTF-8 byte-order mark (`0xEF 0xBB 0xBF`) at the beginning of input and reject invalid UTF-8 sequences.
- **Unicode scalar values:** Reject unpaired or invalid Unicode surrogate code points (`U+D800`–`U+DFFF`). A valid escaped surrogate pair is accepted only when decoded to its corresponding Unicode scalar value; surrogate code points must not remain in strings.
- **NFC:** Every string value and object key must already be Unicode Normalization Form C (NFC). Reject non-NFC strings; do not normalize them during verification.
- **No key transformation:** After JSON decoding, schema validation retains string keys unchanged. Keys are never case-folded, normalized, aliased, or otherwise transformed. Exact duplicate keys are rejected during parsing; any duplicate key created by a schema projection is also rejected.
- **Canonical JSON strings:** Emit Unicode scalar values as UTF-8, escaping quotation marks, reverse solidus, and control characters according to the JSON string-escaping rules in RFC 8785. Do not apply HTML escaping or additional Unicode normalization.
- **Key order:** For keys `k1` and `k2`, `k1 < k2` iff `UTF8(k1)` is lexicographically less than `UTF8(k2)` as unsigned byte sequences. This profile uses UTF-8 byte ordering and does not claim RFC 8785 property-ordering compatibility.

## 4. Strict JSON parse and type rules

### 4.1 Object and scalar types

- **Duplicate keys (FIX-10):** Reject any JSON object with duplicate keys at any depth before constructing a mapping (for example, using a strict `object_pairs_hook`).
- **Mapping keys (FIX-11):** Only strings are permitted as mapping keys, both at parse and canonicalization time. Reject integer, float, boolean, null, tuple, or other keys.
- **Boolean/integer separation (FIX-09):** Booleans and integers are disjoint. In Python, check `bool` before `int` or numeric types. `true`/`false` must never be accepted where an integer or probability number is required.
- **Integers:** Parse integer tokens directly to exact integers, without passing through floating point. Require signed 64-bit bounds `[-2^63, 2^63 - 1]`; reject values outside that range. Serialize as exact base-10 digits with no exponent, decimal point, leading zeros, or negative zero. For example, `9223372036854775807` remains exactly that integer through parsing, canonicalization, and verification.
- **Floating-point tokens:** JSON number tokens with a decimal point or exponent are parsed as IEEE-754 binary64 using correctly rounded decimal-to-binary conversion with round-to-nearest, ties-to-even. Reject non-standard numeric tokens including NaN and infinities. Reject overflow to infinity and reject a nonzero decimal token that underflows to `0.0`. Finite subnormal results are permitted if nonzero. Normalize either sign of floating-point zero to positive zero. Preserve integer-versus-float token type; never convert an integer token to float or a float token to integer.
- **Numeric token grammar:** Accept only the JSON number grammar. The parser must inspect the original token so overflow, underflow, integer/float distinction, and token-length limits are checked before ordinary application-object hydration. `1e9999` is rejected as overflow; a nonzero token such as `1e-9999` is rejected if it rounds to zero.
- **Unsupported values:** Reject custom classes, callables, `bytes`, unsupported objects, and unsupported nested types. An implicit `str(obj)` fallback is prohibited.

### 4.2 Canonical floating-point representation

Finite floats use the shortest decimal representation that round-trips to the same binary64 value, generated according to the Ryu binary64 shortest-representation rules (or a demonstrably byte-identical implementation). This is a custom HRC canonicalization profile informed by RFC 8785; it is **not** a claim of full JCS/RFC 8785 compliance. RFC 8785's ECMAScript number model and property ordering are not adopted wholesale.

After selecting the shortest round-tripping decimal digits:

- use fixed decimal notation when the decimal exponent is in `[-6, 20]`;
- use lowercase `e` notation otherwise, with an explicit `+` for positive exponents and no leading zeros in the exponent;
- include a decimal point and at least one fractional digit when needed to preserve that the source value is a float rather than an integer (for example, float `1.0` serializes as `1.0`, while integer `1` serializes as `1`); and
- serialize both `-0.0` and `0.0` as `0.0`.

No float is silently rounded beyond the prescribed decimal-to-binary64 conversion. No malformed probability distribution is normalized by canonicalization.

## 5. Schema-directed canonical type normalization

Schema validation defines each field's type before canonicalization. Timestamp-looking strings are treated as timestamps only in fields declared as timestamp fields; in ordinary text fields they remain strings. A schema may declare an array-valued input field to have set semantics, but sets are permitted only in fields explicitly declared unordered-set fields. An undeclared set or a set in an order-significant field is rejected. JSON itself has no set type; a declared set field is interpreted from its schema-defined representation before canonical output is produced.

| Source type | Canonical representation |
|---|---|
| Enum | Exact string `.value`; the value must satisfy the NFC/string rules. |
| `datetime` | See Section 5.1. |
| `dict` / `MappingProxyType` | JSON object; keys retained unchanged and sorted by UTF-8 byte order; no insignificant whitespace (`separators=(',', ':')`). |
| `tuple` / `list` | JSON array preserving element order. |
| `set` / `frozenset` | Only in schema-declared unordered-set fields; canonicalize each element, sort by canonical UTF-8 bytes, reject duplicate canonical byte encodings, then emit a JSON array. |
| `None`, `bool`, `int`, `float`, `str` | JSON null, boolean, bounded integer, finite binary64 number, or NFC string, subject to Section 4. |

### 5.1 Timestamp semantics

Raw JSON timestamps are strings. Schema validation identifies timestamp fields and applies the timestamp grammar before hydration; it never infers datetime type by string appearance.

- Reject naive datetimes and timestamp strings with no timezone.
- Accept only timestamps whose timezone offset is exactly zero (`Z` or an explicit zero offset), then represent the instant in UTC.
- Canonical output is exactly `YYYY-MM-DDTHH:MM:SS.ffffffZ`, with six fractional digits and a literal `Z`.
- Reject source timestamp precision finer than microseconds rather than truncating or rounding it. Fewer than six fractional digits may be accepted by the schema parser and are rendered with exactly six digits.
- Reject invalid or out-of-range calendar values and non-UTC offsets. Do not discard timezone or precision information silently.

## 6. Cryptographic domain separation and digest verification

### 6.1 Domain-separated record digest (FIX-12)

SHA-256 is mandatory for Version 1.0. Algorithm agility requires a future, explicitly versioned digest profile. Domain identifiers are case-sensitive exact UTF-8 strings; unknown or unregistered identifiers are rejected. The verifier selects the expected domain from its independently selected schema/ruleset and record class, never from an untrusted producer-selected value.

For record domain `D_record`, canonicalization version `V_canon`, and complete canonical payload bytes `C_record`:

```text
M_record =
    U32BE(byte_length(D_record)) || UTF8(D_record) ||
    U32BE(byte_length(V_canon)) || UTF8(V_canon) ||
    C_record

H_record = SHA256(M_record)
```

The `U32BE` fields are unsigned 32-bit big-endian byte lengths, not character counts. Reject a length that cannot be represented in uint32. `C_record` is the complete canonical UTF-8 byte sequence of the schema-validated record payload with `record_sha256` excluded. Output is exactly 64 lowercase hexadecimal characters. Reject uppercase hexadecimal, malformed or truncated hex, other encodings, or incorrect length. The record digest does not include its detached signature envelope.

Identical canonical payload bytes under different registered domains or canonicalization versions produce different digests. A cross-domain or cross-version digest is never accepted as a digest for the expected record.

### 6.2 Registered domain identifiers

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

Adding or changing a domain identifier requires a versioned update to this registry and compatible verifier rules. Domain identifiers are record-type boundaries; a digest for one class cannot be substituted for another.

### 6.3 Detached signature envelope

Record-content integrity and signer authentication are separate. A signature authenticates an authorized signer over a record digest and its domain context; it does not replace content-digest verification or trust-policy evaluation. The envelope is detached from the record payload so signature/key rotation does not change the record content digest.

Version 1.0 uses Ed25519 signatures with 32-byte public keys and 64-byte signatures. The detached envelope contains exactly: `record_domain`, `canonicalization_version`, `record_sha256`, `signature_algorithm` (`Ed25519`), `key_id`, and `signature` (base64url without padding). `key_id` is the lowercase SHA-256 hex fingerprint of the raw public key. Reject non-canonical base64url encodings, wrong lengths, unknown algorithms, and extra or missing required envelope fields.

The signed message is:

```text
M_signature =
    UTF8("HRC.SIGNATURE.ENVELOPE.V1") ||
    U32BE(byte_length(record_domain)) || UTF8(record_domain) ||
    U32BE(byte_length(canonicalization_version)) || UTF8(canonicalization_version) ||
    U32BE(byte_length(signature_algorithm)) || UTF8(signature_algorithm) ||
    U32BE(byte_length(key_id)) || UTF8(key_id) ||
    HEX_DECODE(record_sha256)
```

The Ed25519 signature is verified over `M_signature`. Each string field is NFC and encoded as exact UTF-8; lengths count bytes. The envelope and signature do not alter the record's canonical payload or `record_sha256`.

### 6.4 Trust anchors, key lifecycle, and genesis (FIX-13)

A valid hash chain proves internal linkage only; it does not authenticate origin. Every chain's genesis record MUST be authenticated against a trust anchor provisioned independently of the untrusted chain. The chain cannot nominate its own authority and use that nomination as proof.

The verifier's governed trust policy MUST define and authenticate:

- trust-anchor provisioning and out-of-band fingerprint verification;
- authorized Ed25519 key identities, authority scope, effective-from and expiration times;
- key rotation and the authority allowed to authorize each rotation;
- revocation and compromise records, including their authenticated effective times;
- required signature count/threshold (Version 1.0 default is one authorized signature unless a stricter policy applies);
- authenticated updates to the trust policy; and
- historical-signature evaluation.

Trust-policy updates must be authenticated by a currently authorized policy authority or the pinned root under the policy's rotation rules. For historical verification, a signature is accepted only when its signing time and key status can be established under authenticated chronology. A key revoked after a reliably established valid signing time may remain valid for that historical signature if policy allows; a signature at or after a compromise/effective-revocation time is rejected. If time or key status cannot be established, the result is `UNVERIFIED`, not presumed valid. An untrusted producer timestamp alone cannot establish signature chronology.

## 7. Reference and dependency graph verification

For every digest reference, the verifier MUST establish that:

1. the referenced digest resolves to an available record;
2. the record's domain matches the schema-required target type and its canonicalization version is supported;
3. the target's canonical bytes and domain-separated digest verify;
4. the target's signature/trust chain validates under the configured policy;
5. the reference edge is allowed by the schema and verification ruleset; and
6. all prohibited self-references and dependency cycles are rejected.

Provenance ancestry, genesis ancestry, and verifier-dependency graphs MUST be acyclic where required by their schema. A data-reference cycle is rejected only where the applicable schema declares that edge class acyclic; other cycles must be explicitly permitted and bounded. Verification must not depend circularly on its own execution or findings, such as an execution requiring a finding that itself requires that execution to authenticate.

## 8. Hydration and recursive immutability

Only after parsing, schema validation, canonical byte generation, digest verification, authority authentication, and reference checks pass may the verifier hydrate typed records. Hydrated mappings are immutable mapping proxies, sequences are tuples, and sets are frozensets only where the schema declares set semantics. All nested values are audited. No caller-owned mutable object may remain reachable after hydration, and mutation attempts must fail. This stage neither changes the canonical source bytes nor upgrades an unauthenticated record to an authenticated one.

## 9. Adversarial fixtures and acceptance criteria

### 9.1 Mandatory adversarial fixtures

| Fixture | Adversarial condition | Required result |
|---|---|---|
| FIX-09 | Boolean supplied where an integer or probability is required | Reject as wrong type |
| FIX-10 | Duplicate JSON object keys at any depth | Reject during strict parsing |
| FIX-11 | Non-string mapping key | Reject during parsing or canonicalization |
| FIX-12 | Identical payload reused under incompatible digest domains or canonicalization versions | Produce domain/version-specific digests; reject cross-domain substitution |
| FIX-13 | Unauthenticated genesis record | Reject chain and dependent records |
| CANON-01 | Invalid UTF-8 sequence | Reject |
| CANON-02 | UTF-8 BOM present | Reject |
| CANON-03 | Unpaired Unicode surrogate | Reject |
| CANON-04 | Non-NFC string or key | Reject |
| CANON-05 | Integer outside signed 64-bit bounds | Reject |
| CANON-06 | Nonzero float underflows to zero during conversion | Reject |
| CANON-07 | Finite decimal token overflows binary64 | Reject |
| CANON-08 | Negative floating-point zero | Canonicalize as `0.0` |
| CANON-09 | Naive or non-UTC datetime, or precision silently truncated | Reject |
| CANON-10 | Distinct set members have duplicate canonical byte encodings | Reject |
| CANON-11 | Unsupported custom object or callable | Reject |
| CANON-12 | Nesting exceeds governed profile limit | Reject with deterministic limit code |
| CANON-13 | Payload exceeds governed profile limit | Reject with deterministic limit code |
| CANON-14 | Uppercase, malformed, truncated, or wrong-length digest | Reject |
| CANON-15 | Unknown or unregistered record domain | Reject |
| CANON-16 | Invalid signature, unauthorized key, or revoked/compromised authority | Reject or mark `UNVERIFIED` when status cannot be established |
| CANON-17 | Dangling or wrong-domain digest reference | Reject |
| CANON-18 | Prohibited dependency/provenance cycle | Reject |
| CANON-19 | Independent implementations emit different canonical bytes or digests | Conformance failure |
| CANON-20 | Timestamp precision is silently truncated | Reject |

### 9.2 Acceptance criteria

- **CANON-AC-01 — Deterministic bytes:** Identical valid values under the same schema, canonicalization version, profile, and record domain produce byte-identical canonical UTF-8 output.
- **CANON-AC-02 — Strict rejection:** Invalid or ambiguous inputs are rejected without silent normalization, truncation, rounding, coercion, or repair.
- **CANON-AC-03 — Numeric preservation:** Signed 64-bit integers remain exact; binary64 parsing is correctly rounded; overflow and nonzero underflow are rejected; output floats round-trip as specified.
- **CANON-AC-04 — Domain separation:** Identical canonical payloads under different registered domains or canonicalization versions produce different digests and cannot be substituted.
- **CANON-AC-05 — Authenticity:** No chain is accepted without independently authenticated genesis and valid authority lineage.
- **CANON-AC-06 — Reference integrity:** Required references resolve to authenticated, expected-type records; prohibited cycles fail.
- **CANON-AC-07 — Cross-implementation agreement:** At least two independently implemented serializers/verifiers pass the same corpus with byte-for-byte identical canonical bytes and digests.
- **CANON-AC-08 — Immutability:** Hydrated records pass recursive immutability checks without altering their verified source bytes.
- **CANON-AC-09 — Reproducible findings:** Every rejection has a deterministic failure code and retains the exact raw-input digest when raw bytes were received.

The shared conformance corpus includes boundary integers, integer/float type pairs, binary64 edge values, overflow and underflow tokens, Unicode/NFC/surrogate cases, ordering and escaping cases, empty and nested containers, schema-declared sets, timestamps, digest-envelope examples, signature/trust examples, resource-limit boundaries, and domain-separated digest vectors. All expected bytes and digest outputs are normative test vectors in the future conformance suite; implementation-specific self-tests are insufficient.

## 10. Deterministic failure reporting

The verifier reports a stable failure code, affected input/artifact reference when available, stage, and severity. At minimum, the codes named above (`CANON_LIMIT_PROFILE_MISSING`, `CANON_LIMIT_EXCEEDED`) and fixture conditions have stable machine-readable identifiers in the versioned verification ruleset. Findings include the raw-input digest when available but do not claim that the digest authenticates malformed input. No rejection may be converted into a success-shaped fallback.

## 11. Status and limitations

This document is a design baseline with review amendments incorporated; it is not frozen pending an independently reviewed conformance corpus and test vectors. It does not establish that any producer, serializer, verifier, signature authority, or deployment conforms. Implementation has not been performed and tests have not been executed. The next controlled artifact is `HRC-CANON-001-CONFORMANCE-SUITE-001`, containing normative byte/digest vectors and independent-implementation acceptance tests. Production HOLD remains in force.