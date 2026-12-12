# HRC-GWI-001-EXPERIMENTAL-MARS-SEPE-VERIFICATION-SPEC-001

**Revision:** 1.0 (design specification for MARS-SEPE v0.2.1)  
**Disposition:** Design phase; proposed verification contract  
**Target branch:** `HRC-GWI-001-EXPERIMENTAL-MARS-SEPE`  
**Implementation status (EXP-MSE-003):** Not implemented  
**Test execution status (EXP-MSE-002):** Not executed  
**Baseline:** HRC-GWI-001 C1 and C1.1 remain unchanged  
**Release posture:** Production HOLD retained

## 1. Purpose and scope

This document fixes the trust boundary and acceptance gates for the experimental MARS-SEPE v0.2.1 schema and its independent verifier before implementation begins. It specifies verification of canonical records, temporal lineage, logical relationship claims, joint-probability mathematics, epistemic state, and candidate admissibility. It does not implement these controls, establish that any test has passed, authorize production use, or validate any live market, evidence source, model, or wager.

The planned sequence is EXP-MSE-001 (corrected schema contracts), EXP-MSE-002 (acceptance tests), and EXP-MSE-003 (independent verifier). The schema and tests must conform to this document; any change to a gate requires a versioned specification revision rather than an undocumented implementation exception. Remaining canonical records and hostile-fixture integration remain deferred.

## 2. Permanent trust-boundary invariant

The independent verifier receives canonical serialized records, trusted genesis/authority inputs, and the applicable verification ruleset. It independently parses and verifies them. It MUST NOT trust producer-asserted `record_sha256`, `mathematical_validity`, `candidate_admissibility`/`admissible`, or `evaluation_status`; these values are recomputed or checked against independently established criteria.

The verifier establishes only whether the submitted artifacts satisfy the declared verification contract and supplied trust anchors. It does not establish scientific truth, the quality of an unexamined source, or operational authorization. Verification is artifact-, version-, scope-, and ruleset-specific and is never inherited transitively by a consumer or downstream record.

The system MUST preserve these as independent dimensions:

- **Mathematical validity:** whether the numeric distribution and derived quantities satisfy the mathematical invariants.
- **Epistemic validity:** whether the evidence and method support the stated knowledge claim within its declared scope.
- **Candidate admissibility:** whether the verified candidate satisfies the applicable settlement, provenance, governance, and evaluation rules for downstream use.

A mathematically valid diagnostic distribution may be retained when epistemic validity or candidate admissibility is false. It MUST NOT thereby become an admissible candidate or be promoted to B[2] (TCRPP). Empty admissible candidate sets are valid outcomes.

## 3. Record and authority model

1. Producers emit immutable, versioned records and content digests. The verifier independently hydrates and checks the canonical bytes; it does not treat successful producer-side dataclass construction as proof.
2. Every referenced digest is resolved through the verifier's trusted input set to an authenticated record of the expected type. Reject dangling references, wrong-type targets, self-reference, cyclic lineage, and references that collapse distinct required roles onto one record. Authentication must terminate at an externally supplied trusted genesis/authority input; a producer-supplied assertion alone is not a trust anchor.
3. Relationship proofs bind the identified event definitions and settlement semantics. A proof reference is not sufficient merely because it is non-empty: the verifier checks it using the declared proof format and trusted ruleset.
4. Statistical evidence identifies its population, sampling window, methodology, data provenance, and uncertainty/decision threshold. Finite observations support only a scoped statistical assessment; they do not prove universal independence or logical exclusion.
5. Settlement compatibility is independently resolved from the authenticated settlement definitions and compatibility record, not inferred from a probability vector.

## 4. Canonical serialization and digest verification (GOV-04)

### 4.1 Parsing and normalization

- Input bytes MUST decode as strict UTF-8. Reject malformed UTF-8, malformed JSON, duplicate object keys, raw `NaN`, `Infinity`, and `-Infinity`, and any non-finite numeric value before record hydration.
- Reject naive datetimes and datetimes not represented as UTC. Canonical timestamps use exactly `YYYY-MM-DDTHH:MM:SS.ffffffZ` (six fractional digits and a literal `Z`). Hydrated datetime fields must be timezone-aware UTC; no local-time interpretation or implicit timezone default is permitted.
- Enumerations serialize as their exact declared string `.value`. Tuples and lists serialize as ordered JSON arrays. Mapping proxies serialize as JSON objects. Mapping keys MUST be strings and are ordered lexicographically by their UTF-8 encoded bytes.
- Sets and frozensets serialize as arrays ordered by each element's canonical JSON byte representation. Unsupported object types, unsupported mapping keys, and non-permitted leaves are rejected; they are never coerced with `str()` or silently omitted.
- Floats MUST be finite. Normalize negative zero to positive zero and encode finite values with a deterministic shortest-round-trip JSON number representation. The same value must produce identical bytes across producer and verifier implementations. JSON encoding uses UTF-8, `sort_keys=True` semantics under the key ordering above, separators `(',', ':')`, and no non-standard JSON values.

### 4.2 Record hash

The canonical record payload includes every declared record field except `record_sha256`. The verifier canonicalizes that payload, computes SHA-256 over the exact UTF-8 bytes, and requires the result to equal the supplied 64-character lowercase hexadecimal `record_sha256`. A locally constructed record may populate its digest from the same canonical algorithm; imported records are never accepted on the producer's assertion alone. Changing any included field must change the verified digest (subject to SHA-256 collision resistance).

Content digests bind bytes; authority and type are established by trusted lineage and the verification ruleset, not by the hash alone. `relationship_record_digest`, `evidence_snapshot_digest`, `market_snapshot_*_digest`, and `settlement_compatibility_digest` MUST resolve to authenticated, correctly typed records and MUST NOT be dangling or self-referential.

## 5. Recursive immutability (GOV-03)

Hydrated schema records and their nested values contain no mutable containers at any depth. Every mapping is a `types.MappingProxyType`; every sequence is a tuple; every set is a frozenset. Permitted scalar leaves are `str`, `int`, finite `float`, `bool`, `None`, UTC-aware `datetime`, and declared `Enum` values. Unsupported objects and mutable custom instances are rejected. Boolean values are treated as booleans, not as probability numbers.

The verifier checks the complete object graph, not only the outer record. Mutation attempts against the frozen dataclass, a top-level mapping, and a nested value MUST fail with the applicable immutable-object exception. No reference to a caller-owned mutable input may remain reachable after hydration. Reconstructing a later checkpoint creates a new record and does not mutate prior records.

## 6. Temporal chronology and checkpoint lineage (TAT-01–TAT-04)

- **TAT-01:** For each record with observation, receipt, and evaluation times, enforce `observed_at_utc <= received_at_utc <= evaluated_at_utc`. Enforce every other declared source-to-evaluation timestamp ordering applicable to that record. Missing or incomparable required timestamps fail verification.
- **TAT-02:** The verifier obtains and records its own `verified_at_utc`; it MUST NOT copy or inherit the producer's evaluation timestamp as the verification time. If a record includes a verification time, require `evaluated_at_utc <= verified_at_utc` and independently validate the verifier's own verification record.
- **TAT-03:** Checkpoint numbers are positive and monotonically consistent with authenticated snapshot and record lineage. A checkpoint cannot claim a later state while binding to an earlier or unrelated snapshot.
- **TAT-04:** Historical reconstruction validates each checkpoint against its own immutable canonical inputs. Updates append a new checkpoint/record; they do not overwrite or alter a prior record or its referenced snapshot. Missing, reordered, forked-without-authority, or mutated lineage fails closed.

## 7. Relationship semantics and proof boundary (MARS-01–MARS-07)

A relationship is a typed claim about two distinct proposition/event definitions, not a label inferred solely from observed correlation. The relationship record binds both event identities, their settlement definitions/compatibility, the checkpoint, evidence snapshot, classification, and epistemic status. Unknown, disputed, or incompatible relationships cannot be candidate-admissible.

The v0.2.1 relationship vocabulary MUST distinguish these meanings; the ambiguous `JOINTLY_REQUIRED` label is not accepted:

| Relationship type | Required semantics | Required support |
|---|---|---|
| `MUTUALLY_EXCLUSIVE` | `P(A ∩ B) = 0` under the declared event definitions | Independently verifiable logical proof |
| `LOGICALLY_EQUIVALENT` | `P(A ∩ B^c) = 0` and `P(A^c ∩ B) = 0` | Independently verifiable logical proof |
| `A_IMPLIES_B` | `P(A ∩ B^c) = 0` | Independently verifiable logical proof |
| `B_IMPLIES_A` | `P(A^c ∩ B) = 0` | Independently verifiable logical proof |
| `POSITIVE_DEPENDENCE` | Joint probability exceeds the independent product under the declared assessment and tolerance | Scoped empirical assessment and digest |
| `NEGATIVE_DEPENDENCE` | Joint probability is below the independent product under the declared assessment and tolerance | Scoped empirical assessment and digest |
| `INDEPENDENT_SUPPORTED` | The declared assessment supports independence for its stated population/window/method and uncertainty threshold | Scoped empirical assessment and digest; never a universal proof |
| `UNKNOWN` | No verified classification | No admissibility |

Acceptance gates:

- **MARS-01:** Event identities identify distinct propositions and resolve to authenticated event definitions; a record cannot relate an event to itself.
- **MARS-02:** Settlement compatibility is verified from the referenced definitions. Incompatibility forces candidate admissibility false, regardless of numeric validity.
- **MARS-03:** A mutual-exclusion claim requires a valid logical proof and the joint-distribution constraint `p_both = 0` within the declared numerical tolerance. Historical zero co-occurrence or correlation alone is insufficient.
- **MARS-04:** Discovery, classification, and evidence are separate. A statistical association cannot be promoted to a logical relationship; empirical claims require the scoped evidence qualification above. `INDEPENDENT_SUPPORTED` is scoped statistical support, not universal independence.
- **MARS-05:** `LOGICALLY_EQUIVALENT` is distinct from implication and requires both off-diagonal states (`p_only_a`, `p_only_b`) to be zero within tolerance.
- **MARS-06:** `A_IMPLIES_B` has direction-specific semantics and requires `p_only_a = 0` within tolerance; it is not equivalent to the reverse implication.
- **MARS-07:** `B_IMPLIES_A` has direction-specific semantics and requires `p_only_b = 0` within tolerance; the verifier rejects enum aliasing or classification that obscures direction.

## 8. Joint probability mathematics (SEPE-01–SEPE-08)

The four-state vector has fixed order:

`[p_both, p_only_a, p_only_b, p_neither] = [P(A ∩ B), P(A ∩ B^c), P(A^c ∩ B), P(A^c ∩ B^c)]`.

All probability inputs are numeric, finite, and in `[0, 1]`; `bool`, NaN, and infinities are invalid. `numerical_tolerance` is finite and strictly positive and is bounded by the applicable verification ruleset. The verifier recomputes all assertions from canonical inputs and does not trust a producer's validity flag.

- **SEPE-01 (conservation):** `p_both + p_only_a + p_only_b + p_neither = 1` within tolerance.
- **SEPE-02 (marginal reconstruction):** `p_a = p_both + p_only_a` and `p_b = p_both + p_only_b` within tolerance.
- **SEPE-03 (Frechet bounds):** `max(0, p_a + p_b - 1) <= p_both <= min(p_a, p_b)`, within tolerance.
- **SEPE-04 (OR):** derive `p_or = p_both + p_only_a + p_only_b` from the four-state vector.
- **SEPE-05 (XOR/NOR):** derive `p_xor = p_only_a + p_only_b` and `p_nor = p_neither` from the same vector. Derived operators are not independent producer inputs.
- **SEPE-06 (epistemic gate):** epistemic validity is checked separately from mathematical validity. Unknown or disputed evidence cannot produce a candidate-admissible result or cross the B[1] to B[2] boundary. Diagnostic numeric values may be retained only when explicitly marked non-admissible and cannot be represented as validated evidence.
- **SEPE-07 (finite/range/tolerance):** reject non-finite values before comparisons; enforce probability bounds; reject non-finite, zero, or negative tolerance. Boundary tolerance does not permit NaN/Infinity or unbounded out-of-range values.
- **SEPE-08 (conditionals and independence):** conditional probabilities are derived from the joint vector: `P(B|A) = p_both/p_a` when `p_a > 0`, and `P(B|A^c) = p_only_b/(1-p_a)` when `p_a < 1`. When the conditioning event has zero probability, the conditional is undefined (`None`), not an arbitrary number or division result. Any supplied conditional is rejected as an independent authority or must match the derived value within tolerance. For `INDEPENDENT_SUPPORTED`, verify `p_both = p_a * p_b` within tolerance and verify the referenced scoped assessment; the arithmetic equality alone does not establish epistemic support.

## 9. Governance and candidate admission (GOV-01–GOV-05)

- **GOV-01:** `UNKNOWN` or `DISPUTED` epistemic quality, an unknown relationship, unauthenticated evidence, or failed required proof prevents candidate admissibility. The gate cannot be overridden by producer metadata.
- **GOV-02:** Records and snapshots are append-only and checkpoint-bound. Revisions create new digests and preserve prior canonical bytes and lineage.
- **GOV-03:** Apply the complete recursive-immutability rules in Section 5 to every hydrated record and nested field.
- **GOV-04:** Apply the strict parsing, canonical serialization, digest recomputation, and reference-resolution rules in Section 4.
- **GOV-05:** Represent mathematical validity, epistemic validity, candidate admissibility, and evaluation status as distinct outcomes. A mathematically coherent distribution may be epistemically unsupported or settlement-inadmissible. The verifier recomputes each dimension from evidence and policy; it rejects any producer flag that conflicts with recomputation and never promotes a diagnostic result to B[2].

Candidate admission is the conjunction of all applicable verified gates, not a producer-selected boolean. Failure, missing evidence, unsupported status, or ambiguity yields non-admissibility with an explicit reason; it does not silently default to success. The verifier reports separate findings for parsing/integrity, lineage, mathematical validity, epistemic validity, settlement compatibility, and candidate admissibility.

## 10. Adversarial fixture and independent-verifier acceptance

EXP-MSE-002 MUST include positive and negative fixtures covering, at minimum:

- NaN, positive/negative infinity, negative zero, boundary and out-of-range probabilities, invalid tolerances, and conservation/marginal/Frechet violations.
- Nested mutable mappings/sequences/sets, caller-owned aliases, unsupported leaves, attempted top-level and nested mutation, and immutable reconstruction at a later checkpoint.
- Changed payload with stale digest, malformed digest, wrong record type, self-reference, dangling digest, unauthenticated genesis, and cyclic lineage.
- Naive/non-UTC timestamps, malformed/non-UTF-8 input, duplicate JSON keys, out-of-order chronology, invalid verification time, non-monotone checkpoints, and altered historical records.
- Correlation presented as logical proof, missing/invalid proof, equivalent-versus-one-way implication confusion, incorrect direction, and empirical independence without declared population/window/method/threshold.
- Zero-probability conditioning events, incorrect supplied conditionals, false independence labels, mathematically valid but disputed/unknown evidence, incompatible settlements, producer-forged admissibility/status flags, and valid diagnostic-but-inadmissible distributions.

EXP-MSE-003 is accepted only when the verifier consumes canonical bytes and external trust inputs, independently reproduces all applicable checks, rejects each invalid fixture, and produces reproducible findings for valid fixtures. A pass of schema unit tests alone is not independent-verifier acceptance. No acceptance result may be reported until the corresponding tests are actually run and recorded against a specific commit and ruleset.

## 11. Acceptance gate register

| Family | Required gates | Status at publication |
|---|---|---|
| MARS | MARS-01 through MARS-07 | Specified; tests not executed |
| SEPE | SEPE-01 through SEPE-08 | Specified; tests not executed |
| GOV | GOV-01 through GOV-05 | Specified; implementation not verified |
| TAT | TAT-01 through TAT-04 | Specified; tests not executed |

## 12. Governance disposition

Permitted in this experimental branch: schema refinement, mathematical specification, unit/property-based testing, independent-verifier development, and hostile-fixture simulation. Not authorized: production deployment, live wagering, automated wager execution, promotion of unverified probabilities, or bypassing candidate admissibility. HRC-GWI-001 C1/C1.1 are unchanged; Production HOLD remains in force.

This artifact is a fixed design reference once committed. Its existence records the required verification contract only; it is not evidence that EXP-MSE-001, EXP-MSE-002, or EXP-MSE-003 has been implemented, executed, or independently verified.