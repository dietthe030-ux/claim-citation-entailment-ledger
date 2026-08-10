# ClaimCitationEntailmentLedger

A standalone GenLayer Intelligent Contract that stores an immutable, versioned graph of whether bounded public citations support, contradict, contextualize, or cannot resolve an exact factual claim.

## Live Deployment

| Field | Value |
| --- | --- |
| Network | GenLayer Studionet (Chain ID `61999`) |
| Contract | [`0xB67f719F0d2B7D86cF674cf2283Cb79931e59189`](https://explorer-studio.genlayer.com/address/0xB67f719F0d2B7D86cF674cf2283Cb79931e59189) |
| Deployer | `0x5B6465eD6Ec0F2F7944b8279E8872123bf9b545a` |
| Deploy transaction | [`0xbedbb8367545038c4d4177b27688be35d5cc6d906f8cc772394975b2661f37a2`](https://explorer-studio.genlayer.com/tx/0xbedbb8367545038c4d4177b27688be35d5cc6d906f8cc772394975b2661f37a2) |
| Deployed source SHA-256 | `a7647f8650eb6ed957f8bc812cf49cb99783abb8ea18443eb2b4161746550330` (exact local match) |

All transactions below reached `FINALIZED`; every listed leader execution was `SUCCESS`.

| Scenario | Registration | Consensus assessment | Finalized readback | Validator votes |
| --- | --- | --- | --- | --- |
| Supported claim (`claim_id=2`) | [`0x73a2e58f...883bf81f`](https://explorer-studio.genlayer.com/tx/0x73a2e58fa953f7d38bd93bd9ee2eb8288e54216bacba1c101710c4db883bf81f) | [`0x62ddf486...3b2a7353`](https://explorer-studio.genlayer.com/tx/0x62ddf486c665b779e222c21cd85756d4d82a5a89ec0e798c887df49b3b2a7353) | `SUPPORTED`; edge `AVAILABLE / MATCH / SUPPORTS` | 3 agree, 1 disagree, 1 idle |
| Contradicted counterclaim (`claim_id=3`) | [`0xd590c650...332df5b4`](https://explorer-studio.genlayer.com/tx/0xd590c650b6d54247e44859c88e130b145684be161db01952371fcb3a332df5b4) | [`0x2e017293...e347d916`](https://explorer-studio.genlayer.com/tx/0x2e017293b48b691bd6cde0cf60b4c204dbf48e0c99b4b0ec8bbfbf18e347d916) | `CONTRADICTED`; edge `AVAILABLE / MATCH / CONTRADICTS` | 3 agree, 2 disagree |

Both demo records use the same independently retrievable GenLayer Networks excerpt, so the opposite aggregate results come from the claim-to-citation relationship rather than source selection. The exact transaction inputs are in `samples/`.

Fail-closed behavior was also observed on-chain. An earlier `example.com` assessment (`claim_id=1`) finalized as `INSUFFICIENT` with `UNAVAILABLE / UNRESOLVED / UNRESOLVED`; a malformed JSON registration [finalized with a deterministic rollback](https://explorer-studio.genlayer.com/tx/0x3f3a51d52a87e3da93d921096622e2275bdc1bace2349e1c669fade5cb3f3b93) and did not increment the claim count.

## Problem and Why GenLayer

A URL attached to a claim is not proof that the source entails the claim. The cited material may discuss a different population or time window, provide context without support, be unavailable, or directly contradict the statement. Natural-language entailment requires judgment, while registries and downstream contracts need a shared result that does not depend on one backend or model.

GenLayer is used only for the semantic edge classification. Claim registration, evidence bounds, identity digests, policy thresholds, lifecycle, aggregate counts, and aggregate status are deterministic.

**When not to use GenLayer:** if one curator controls the evidence decision, or the relationship can be proven with deterministic structured data, a normal backend or conventional contract is simpler.

## Scope and Material Differentiation

This contract is claim-first and policy-neutral. It does not score source credibility, apply an environmental/product taxonomy, determine legal truth, search for evidence, or execute payouts. Its reusable primitive is the exact per-citation relation graph plus immutable assessment history.

Each claim uses one to three public HTTPS citations. Each citation includes a bounded locator and decisive excerpt. The contract verifies that the normalized excerpt occurs in the bounded rendered page before semantic classification.

## How It Works

```text
register claim + policy + canonical citations
        -> REGISTERED
assess_claim
        -> leader renders each public URL and evaluates the exact edge vector
        -> validators independently render and evaluate the same evidence
        -> exact decision-vector comparison
        -> deterministic counts and aggregate status
        -> ASSESSED
request materially changed evidence
        -> REASSESSMENT_DUE
assess_claim
        -> new immutable assessment version
```

## State Model and Invariants

- `REGISTERED`: version 1 is pending and no accepted assessment exists.
- `ASSESSED`: the latest pending version passed consensus and is immutable.
- `REASSESSMENT_DUE`: the creator registered a materially different evidence set; `is_supported` fails closed until it is assessed.
- Only the creator can request a new evidence version. Anyone can execute the pending assessment.
- Reordered citations are canonicalized; duplicate URLs and duplicate excerpt content are rejected.
- Old assessments and citation edges are never overwritten.
- A failed or disagreed assessment writes no assessment, edge, count, or accepted version.

Aggregate derivation:

```text
support_count = AVAILABLE + MATCH + SUPPORTS edges
contradiction_count = AVAILABLE + MATCH + CONTRADICTS edges

CONTRADICTED if contradiction_count reaches its threshold
SUPPORTED if all citations are available and support_count reaches its threshold
INSUFFICIENT otherwise
```

## Public API

Write methods:

- `register_claim(claim_text, citations_json, support_threshold, contradiction_threshold) -> u256`
- `request_reassessment(claim_id, citations_json) -> u32`
- `assess_claim(claim_id) -> str`

Oracle and audit views:

- `is_supported(claim_id, min_version) -> bool`
- `get_latest_status(claim_id) -> str`
- `get_latest_version(claim_id) -> u32`
- `get_claim(claim_id) -> str`
- `get_assessment(claim_id, version) -> str`
- `get_citation_edge(claim_id, version, index) -> str`
- `get_claim_count() -> u256`

## Consensus Design and Failure Behavior

The leader and validators independently render every URL in text mode, normalize only a bounded prefix, verify the registered excerpt is present, and ask their own LLM for the minimum ordered decision vector. Inputs are serialized as compact JSON and explicitly treated as hostile data.

The custom `run_nondet_unsafe` validator checks the leader result type before reading calldata, validates exact schema/context/invariants, reruns the web and LLM evaluation, and compares the full canonical vector. Web, LLM, VM, malformed-output, identity, ordering, or decision disagreements fail closed. State is written only after accepted consensus.

## Consensus Binding Matrix

| Field | Source | Stored? | Downstream effect | Validator check | Binding mode | Differential test |
| --- | --- | --- | --- | --- | --- | --- |
| citation index and source digest | Canonical registered evidence | Yes | Selects the exact edge and prevents reorder/substitution | Exact identity and order | Deterministic input + exact echo | Wrong index/digest is rejected |
| `relation` | Independent semantic evaluation | Yes | Support/contradiction count | Full independent rerun and exact equality | Exact consensus | One changed relation is rejected even if aggregate status is unchanged |
| `scope_match` | Independent scope comparison | Yes | Decides whether a polarity edge counts | Full independent rerun, exact equality, cross-field invariants | Exact consensus | One changed scope field is rejected |
| `source_available` | Independent bounded fetch plus excerpt-presence check | Yes | Blocks `SUPPORTED`; constrains relation/scope | Exact equality with deterministic fetch observation | Exact consensus | Availability flip is rejected |
| support and contradiction counts | Exact-bound edges | Yes | Aggregate policy | Not model supplied | Deterministic | Threshold boundary tests |
| aggregate status | Counts, availability, immutable thresholds | Yes | Oracle gate | Not model supplied | Deterministic | Same coarse vector cannot yield two statuses |
| lifecycle/version | Contract transition | Yes | Makes `is_supported` fail closed while reassessment is pending | Not model supplied | Deterministic | Failed/replayed assessment leaves state unchanged |

No confidence, score, rationale, model metadata, or display-only explanation is accepted in the consensus payload.

## Security and Edge Cases

- Claim, JSON, URL, locator, excerpt, citation count, and rendered content are bounded.
- URLs require a public HTTPS domain, default port, no credentials or fragment, and no IP-literal host. Equivalent scheme/host/default-port forms are canonicalized before duplicate checks.
- URL validation does not perform DNS resolution and cannot prevent DNS rebinding.
- Same-content mirrors do not count multiple times because duplicate excerpt digests are rejected.
- Partial or mismatched scope cannot produce a decisive support/contradiction edge.
- Unavailable evidence must be `UNRESOLVED/UNRESOLVED`.
- Prompt-shaped content remains data and cannot add keys, fields, or output instructions.
- Mutable, personalized, geo-dependent, authenticated, paywalled, or very long pages are unsupported evidence.

## Tests

The direct suite covers deterministic validation, authorization, lifecycle, aggregate derivation, malformed payloads, prompt injection, availability, scope mismatch, per-field differential disagreement, rollback, replay, and immutable reassessment history.

```bash
python3.12 -m pip install -r requirements.txt
python3.12 -m pip check
GENVM_VERSION=v0.3.0-rc7 genvm-lint check contracts/claim_citation_entailment_ledger.py
GENVM_VERSION=v0.3.0-rc7 genvm-lint typecheck contracts/claim_citation_entailment_ledger.py
python3.12 -m pytest tests/test_claim_citation_entailment_ledger.py -v
```

Verified locally on 2026-08-09 with Python 3.12.13 in WSL2:

- `48 passed` in Direct Mode.
- Lint and contract validation passed: one contract, 10 methods (7 view, 3 write).
- Typecheck passed with no errors; ABI/schema extraction passed.
- `pip check` reported no broken requirements.

The source pins runner `1jb45...`, which passes this toolchain. The linter reports newer runner `1zr6...`; `genlayer-test==0.29.2` cannot currently inject Direct Mode message context into that runner's redesigned SDK layout. On native Windows, the same Direct Mode release also raises `WinError 32` while unlinking its still-open stdin temp file before contract import; the unmodified package and exact source pass under WSL2 instead.

## Consensus Engineering Lessons

- Store the edge vector, not only the aggregate; different edges with the same status are still consequential history.
- Availability is a decision field, not an exception silently converted into support or contradiction.
- Canonical citation ordering prevents reordering from creating a fake evidence revision.
- Duplicate content must not satisfy a multi-source threshold merely because it is mirrored at several URLs.
- Aggregate status belongs in deterministic integer code, never in the LLM payload.
- A pending reassessment must make the consumer oracle fail closed even while the previous version remains auditable.

## Reusable Integrations

- Knowledge registries can require `is_supported(claim_id, min_version)` before admitting a claim.
- Governance and grant-review contracts can inspect the exact citation edges before accepting an evidence-dependent proposal.
- Research and prediction workflows can reject premises whose citations are contradictory, out of scope, or unavailable.

## Limitations

- Exact semantic equality is conservative and may produce validator disagreement for genuinely ambiguous text.
- The contract evaluates only caller-supplied sources and excerpts; it does not search for omitted or contrary evidence.
- The creator controls when a new evidence version is requested; the validator decision remains independent.
- Only the first bounded rendered-text window is checked for the excerpt.
- No appeal, token transfer, cross-contract write, frontend, archival service, or legal conclusion is provided.
- Public pages can still be unavailable to a validator renderer. The live deployment demonstrates that such evidence is stored as unresolved and produces `INSUFFICIENT`, never support or contradiction.

## Repository Structure

```text
contracts/claim_citation_entailment_ledger.py
tests/test_claim_citation_entailment_ledger.py
samples/supported_claim.json
samples/contradicted_claim.json
README.md
requirements.txt
LICENSE
.gitignore
```

## License

MIT License. See `LICENSE`.
