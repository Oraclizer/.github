<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./oraclizer_logo.svg">
  <source media="(prefers-color-scheme: light)" srcset="./oraclizer_logo_black.svg">
  <img alt="Oraclizer" src="./oraclizer_logo_black.svg" width="320">
</picture>

### Formal, protocol, and proving foundations for cross-domain state synchronization

Oraclizer is building an oracle state machine that coordinates on-chain and
off-chain state transitions under explicit protocol, verification, and
regulatory boundaries.

[**Website**](https://oraclizer.io) ·
[**Research**](https://research.oraclizer.io) ·
[**Documentation**](https://docs.oraclizer.io) ·
[**Formal artifacts**](https://github.com/Oraclizer/formal-verification) ·
[**Prover**](https://github.com/Oraclizer/statesync-gkr) ·
[**X**](https://x.com/Oraclizer)

[System map](#system-and-research-map) ·
[Repositories](#repository-portfolio) ·
[Standards](#protocols-and-standards) ·
[Publications](#published-research) ·
[Review](#review-and-contact)

</div>

> [!IMPORTANT]
> Oraclizer's public GitHub provides research, formal artifacts, protocol
> specifications, and source-available software. Each repository defines its
> exact assurance boundary.

## Why state synchronization

Observation-oriented oracle designs move facts into a chain. Stateful assets
also require coordinated changes to ownership, restrictions, contractual
terms, and external records. Independent updates can leave participating
domains with different views of the same asset.

Oraclizer treats this as a state-machine problem. The target architecture
defines the required coupling between domains, binds related transitions,
verifies the transition against explicit rules, and records a result that can
be inspected and challenged. The work spans protocol specification, regulatory
semantics, mechanized models, and proving infrastructure.

## System and research map

<p align="center">
  <picture>
    <source media="(max-width: 900px)" srcset="./assets/oraclizer-system-map-mobile.svg">
    <img src="./assets/oraclizer-system-map.svg" alt="Oraclizer system and research map showing on-chain and off-chain systems connected through the OIP and OSS target architecture, with regulatory semantics and assurance layers" width="100%">
  </picture>
</p>

The diagram is a project map, not a deployment diagram. Its status labels are
part of the architecture: public research, published specifications, and
active development are intentionally distinguished.

## Assurance chain

<p align="center">
  <picture>
    <source media="(max-width: 900px)" srcset="./assets/org-assurance-chain-mobile.svg">
    <img src="./assets/org-assurance-chain.svg" alt="Mechanized Isabelle/HOL models feed bounded bridges that carry evidence today, and those bridges pin named implementations; a dashed band states the target of full core refinement from models to runtime, distinguished from the bounded evidence that exists now" width="100%">
  </picture>
</p>

The chain reads left to right: machine-checked models, the bounded bridges
that carry evidence today, and the pinned implementations they are meant to
land on. The dashed band is the target, full core refinement from models to
runtime, closed stepwise and published with its evidence; it is a goal
statement, not a current claim.

## Repository portfolio

### Public now

| Repository | Scope | Current status |
| --- | --- | --- |
| [**formal-verification**](https://github.com/Oraclizer/formal-verification) | Machine-checked, model-level foundations for cross-domain state preservation and regulatory action composition in Isabelle/HOL, OIP models with explicit implementation correspondence, and an independent protected-behavior obstruction companion | **Public, production-maintained research.** Reproducible sessions, integrity manifests, explicit assumptions, security reporting, contribution rules, governance, and citation metadata. It is not a production implementation or deployment. |
| [**oip-spec**](https://github.com/Oraclizer/oip-spec) | OIP v0.6.2: canonical wire format, conformance rules, Rust reference implementation, and Go bindings | **Public prototype, Apache-2.0.** Wire version 6; 33 specified operations, of which the Ed25519 reference configuration accepts 28 with both commitment operations enabled. The reference verifies single Ed25519 signatures and configured threshold signatures from the current registered group. [Machine-checked models and correspondence](https://github.com/Oraclizer/formal-verification/tree/main/Oracle_Interoperability_Protocol) have explicit scopes. Unaudited and not for production. |
| [**erc-trust**](https://github.com/Oraclizer/erc-trust) | ERC-TRUST, *Typed Regulatory Uniformity for Security Tokens*: typed, fail-closed regulatory actions and recomputable receipts for security tokens, with the proposed ERC text, a reference implementation, an SDK, and machine-checked verification evidence | **Public pre-ERC candidate.** Tagged candidate snapshots, reproducible verification evidence, structured issue forms, security reporting, and citation metadata, with the companion paper at [arXiv:2608.29134](https://arxiv.org/abs/2608.29134). Unaudited and not for production. |
| [**statesync-gkr**](https://github.com/Oraclizer/statesync-gkr) | StateSync-GKR: a Rust GKR and sumcheck engine for sparse-Merkle state transitions, with its circuit compiler and its GKR and sumcheck protocol modeled and machine-checked in Isabelle/HOL, and a conditional forward theorem relating the model to the verifier's acceptance checks | **Public, source-available under the Business Source License 1.1 (v1.2.1).** Signed immutable release, reproducible source checks, a software DOI, the [engine design and evaluation paper](https://arxiv.org/abs/2610.14849), and the [formal verification paper](https://arxiv.org/abs/2610.05335). Research and other non-production use are free; production proving requires a commercial license. Its versioned verification boundary is separate from OIP. |

## Protocols and standards

| Work | Role | Public state |
| --- | --- | --- |
| [**OIP v0.6.2**](https://github.com/Oraclizer/oip-spec) | Oracle Interoperability Protocol: versioned messages, admission, retry, responses, state commitment synchronization, and operation semantics | **Public prototype specification and reference code.** Rust and Go implementations, conformance vectors, and explicit model and implementation boundaries. The published v0.5 documentation is retained below. |
| [**OIP v0.5**](https://docs.oraclizer.io/oip-v05/oip-overview/) | Oracle Interoperability Protocol: message semantics, state transitions, routing, validation, errors, and conformance rules for state-machine implementations | **Published specification, prototype stage.** OIP is a specification; OSS, the Oracle State Synchronizer that performs synchronization under OIP rules, is a separate product in development. |
| [**RCP**](https://arxiv.org/abs/2603.29278) | Regulatory Compliance Protocol: a regulatory benchmark derived from 31 requirements across 15 global financial regulators | **Published research framework.** RCP organizes the requirements into five principles and defines a shared regulatory-action vocabulary. |
| [**ERC-8319**](https://eips.ethereum.org/EIPS/eip-8319) | Standards Track ERC for the RCP vocabulary and legal-effect semantics | **ERC standard in Draft status.** Published on the official Ethereum standards site. |
| [**ERC-TRUST**](https://github.com/Oraclizer/erc-trust) | A thin candidate extension connecting ERC-8319 semantics to typed execution, authorization, outcomes, and receipts | **Public pre-ERC candidate.** The proposed text, reference implementation, and verification evidence are public. |

## Published research

### Regulatory Compliance Protocol

**Jinwook Kim and Jonghun Hong.** *A Regulatory Compliance Protocol for Asset
Interoperability Between Traditional and Decentralized Finance in Tokenized
Capital Markets.*

[arXiv:2603.29278](https://arxiv.org/abs/2603.29278) ·
[SSRN:6538718](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6538718)

The paper presents RCP as a value-neutral benchmark for identifying which
regulatory requirements token standards cover, which they leave open, and
where supporting off-chain infrastructure remains necessary.

### Cross-Domain State Preservation

**Jinwook Kim.** *The Cross-Domain State Preservation Functor: A Mechanized
Theory of Regulatory State Synchronization in Isabelle/HOL.*

[arXiv:2604.03844](https://arxiv.org/abs/2604.03844) ·
[SSRN:6550359](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6550359) ·
[Mechanized artifacts](https://github.com/Oraclizer/formal-verification)

The paper and repository provide mechanized, model-level results under stated
definitions and assumptions. They do not establish adversarial network
liveness, implementation refinement, deployed-system correctness, or audit
status.

### Mechanizing Typed Regulatory Actions

**Jinwook Kim.** *Mechanizing Typed Regulatory Actions for Security Tokens:
Semantics, Falsification, and Bounded EVM Evidence.*

[arXiv:2608.29134](https://arxiv.org/abs/2608.29134) ·
[Artifact repository](https://github.com/Oraclizer/erc-trust)

The paper mechanizes execution semantics for typed regulatory actions on
security tokens in Isabelle/HOL, keeps applied, refused, and failed outcomes
apart, and proves an observational limit of the contract-level model. For one
implementation candidate it reports bounded, tool-by-tool evidence with the
reach of each result stated separately. It does not establish audit status,
production readiness, or deployed-system correctness.

### StateSync-GKR engine design and evaluation

**Jinwook Kim.** *StateSync-GKR: Design and Evaluation of a Reusable Sparse
GKR Engine.*

[arXiv:2610.14849](https://arxiv.org/abs/2610.14849) ·
[Measured profiles](https://github.com/Oraclizer/statesync-gkr/blob/main/docs/performance.md) ·
[Repository](https://github.com/Oraclizer/statesync-gkr)

The paper connects a reusable Rust sumcheck/GKR core and its sparse-Merkle
frontend to controlled memory, repeated-request and full-proof delivery
measurements. It separates allocation from process memory, local computation
from serving capacity, and each result from its comparison conditions.

### StateSync-GKR formal verification

**Jinwook Kim.** *Soundness of the GKR Protocol for Sparse-Merkle Updates,
with a Machine-Checked Core.*

[arXiv:2610.05335](https://arxiv.org/abs/2610.05335) ·
[Software DOI](https://doi.org/10.5281/zenodo.23280552) ·
[Repository](https://github.com/Oraclizer/statesync-gkr)

The paper proves per-input soundness for membership, non-membership and
update claims on sparse Merkle trees of every depth, covering cube gates for
the Poseidon2 S-box and challenges from KoalaBear's quartic extension.
Isabelle/HOL also checks a layer-chain bound, the exactness of the verifier's
checks on encoded witnesses in a constraint-level model and, over one field,
their composition for claims with no valid witness. In the repository, a
conditional, mechanized forward acceptance theorem and recorded proofs for
selected Rust contracts relate the model to the shipped verifier; its
formal-verification guide states the exact premises.

Both StateSync-GKR papers are presented as one argument in the Ethereum
Research post
[GKR with a Machine-Checked Core, and a Sparse Prover Made Faster with Byte-Identical Proofs](https://ethresear.ch/t/gkr-with-a-machine-checked-core-and-a-sparse-prover-made-faster-with-byte-identical-proofs/26226).

More protocol, proof, RWA, and economic research is indexed at
[research.oraclizer.io](https://research.oraclizer.io).

## Review and contact

Independent reproduction, counterexamples, assumption challenges, and scope
corrections are especially useful.

- Start with the [formal artifact catalog](https://github.com/Oraclizer/formal-verification#formal-artifact-catalog) and its [assurance boundary](https://github.com/Oraclizer/formal-verification#assurance-boundary).
- Review the [ERC-TRUST candidate repository](https://github.com/Oraclizer/erc-trust) for typed regulatory-action execution, its evidence package, and its issue forms.
- Review the [StateSync-GKR repository](https://github.com/Oraclizer/statesync-gkr) for the prover, its [formal-verification guide](https://github.com/Oraclizer/statesync-gkr/blob/main/FORMAL_VERIFICATION.md), and its reproduction steps.
- Use the repository's structured issue forms for public proof or documentation questions.
- Report sensitive vulnerabilities through the relevant repository's [security policy](https://github.com/Oraclizer/formal-verification/security/policy), never through a public issue.
- Read the [OIP v0.6 specification](https://docs.oraclizer.io/oip-v06/oip-overview/) for protocol semantics and conformance scope.
- Read [ERC-8319](https://eips.ethereum.org/EIPS/eip-8319), an ERC standard in Draft status, and join the public discussion linked from its page.

General and research inquiries: [jay@oraclizer.io](mailto:jay@oraclizer.io)
