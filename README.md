# Rayls Deep Answer — Week 1 Research

**Research question:** What is a private EVM blockchain, and who offers one?

**Repository:** `akira01111/rayls-week1-private-evm-research`  
**Research snapshot:** 5 December 2026 (Asia/Jakarta)  
**Target branch:** `stage7-correction-integration-2026-12-04`  
**Status (6 December 2026):** Stages 4–7 research records and the Week 1 synthesis are documented. Stage 7 is **CLOSED** at documentation/source-review scope. Stage 8 is **IN_PROGRESS**; work packages 8.0–8.3 are complete, and Medium draft v1 is created and internally source-checked. User editorial review remains pending; the YouTube draft has not started. Live quest requirements remain unverified.

## Purpose

This repository is the **research and evidence log** for Rayls Deep Answer Week 1. It records the working definition, provider screening, source provenance, inspected code and documentation, technical observations, limitations, and evidence-based conclusions.

It is not the Medium article manuscript. The Medium article is a separate reader-facing narrative built from selected, relevant evidence. Do not copy the whole repository or every technical finding into the article.

The work answers two linked questions:

1. What qualifies as a private EVM blockchain?
2. Which organizations offer a qualifying product, and which instead provide frameworks, deployment tooling, clients, managed platforms, privacy protocols, or other adjacent technology?

## Current answer at a glance

For this research, a **private EVM blockchain** is a distinct blockchain network that executes EVM-compatible smart-contract bytecode and is reserved for a bounded organization or participant group rather than open to general public participation.

The direct product/stack candidates in the reviewed evidence set remain:

- **Rayls Sovereign**
- **ZKsync Prividium Ledger**

Other relevant offers must be classified by what they actually provide:

| Category | Candidates in the reviewed evidence | Qualification |
|---|---|---|
| Direct private-chain product/stack candidates | Rayls Sovereign; ZKsync Prividium Ledger | Leading direct candidates in the reviewed source set; no named production deployment independently verified |
| Chain-building frameworks | Polygon CDK; Avalanche L1 | Privacy depends on architecture and concrete configuration |
| EVM framework for Cosmos SDK chains | Cosmos EVM | Adds EVM execution to Cosmos SDK chains; documented allow/deny controls operate at contract-address level, not necessarily network membership |
| Private Ethereum deployment tooling | Kotal Operator | Documents private Ethereum network deployment; API is marked alpha and current maintenance/support status is unknown |
| EVM client software | Hyperledger Besu | Client used to build/operate a network, not a private network product by itself |
| Managed blockchain platform | Kaleido | Platform for provisioning/operating networks; not one specific blockchain |
| Adjacent or excluded technologies | CloudWalk Stratus; Hyperledger Indy-Besu; ev-reth; Oasis Sapphire; TEN Protocol; Energy Web Chain / Energy Web X; historical GoQuorum and Polygon Edge | See the synthesis and supplemental discovery note for the specific exclusion reasons |

**Important boundary:** private network membership, permissioned transaction submission, permissioned contract deployment, ledger read visibility, EVM execution, and transaction confidentiality are separate properties. A contract allowlist or permissioned validator set does not automatically prove a private network.

**Deployment caveat:** no named private production deployment was independently verified for the direct product/stack candidates in this reviewed evidence set. Vendor documentation, source-code inspection, a test/development environment, and an independently inspected customer production deployment are different evidence classes.

## Research scope and boundaries

- This is Week 1 research. Do not merge it with the earlier question, “How can financial institutions make private transactions on a public blockchain?”
- Do not repurpose or modify the earlier repository: [rayls-private-transactions-research](https://github.com/akira01111/rayls-private-transactions-research).
- Keep Rayls Sovereign, Rayls Private Network, Rayls Public Chain, Enygma Sovereign, and Enygma Public technically distinct.
- Treat discovery reports and search results as leads, not independent verification.
- Do not present vendor claims, search snippets, code-string matches, or testnet demonstrations as stronger evidence than they support.
- Do not claim the provider search is exhaustive. The 5 December GitHub repository search inspected only selected top-ten result slices.
- Do not imply that a provider has a named production deployment unless the deployment itself is identified and independently inspected.

## Evidence status vocabulary

Use these labels consistently:

- **VERIFIED** — supported by evidence directly inspected within a stated scope.
- **OFFICIAL CLAIM** — stated by a provider or project source but not independently verified.
- **OBSERVED** — directly observed in a repository, interface, explorer, runtime, or repeatable check.
- **INFERENCE** — analytical interpretation based on cited evidence.
- **UNKNOWN** — not established.
- **NOT FOUND** — not located within the explicitly described search scope; not proof of non-existence.

Where useful, retain the more specific handoff outcomes **NOT LOCATED IN REVIEWED SCOPE**, **INCONCLUSIVE**, **CONTRADICTED**, and **NOT APPLICABLE**.

For the supplemental provider discovery, README/source statements are recorded as **OBSERVED**; the classification resulting from applying the project's screening criteria is an **INFERENCE**.

## Repository map

| Path | Purpose |
|---|---|
| `METHODOLOGY.md` | Evidence rules, source handling, reproducibility, and safety boundaries |
| `research/` | Research brief, definitions, qualification work, Rayls architecture, provider comparison, and open questions |
| `research/week1-private-evm-answer-and-provider-comparison-2026-12-05.md` | Main Week 1 research synthesis and provider comparison |
| `research/provider-discovery-follow-up-2026-12-05.md` | Supplemental discovery of Cosmos EVM, Kotal, Stratus, Indy-Besu, and ev-reth |
| `sources/` | Source registers and provenance metadata |
| `sources/source-register-provider-discovery-2026-12-05.csv` | Pinned source register for the supplemental provider discovery |
| `evidence/` | Direct observations, code inspection, and explorer/RPC records |
| `analysis/` | Claim ledgers, access-visibility matrices, and documented discrepancies |
| `publication/` | Separate Medium and YouTube deliverables after research review |

The file `research/provider-qualification-matrix.csv` is an early handoff/scaffold matrix. Its blank fields and preliminary labels are not the current consolidated result. Use the dated Week 1 synthesis and supplemental discovery note for the current evidence-backed classification.

## Current research state

- [x] Week 1 question and handoff context recorded.
- [x] Operational definition and three-part private-EVM screening criteria documented.
- [x] Provider screening and documentation/source verification recorded through Stages 4–6.
- [x] Rayls architecture and access-boundary review/correction evidence recorded in Stage 7 materials.
- [x] Week 1 research synthesis and provider comparison prepared.
- [x] Supplemental GitHub discovery and pinned-source review added on 5 December 2026.
- [x] Stage 7 formally closed on 5 December 2026 at documentation/source-review scope.
- [x] Stage 8 started on 6 December 2026; work package 8.0 baseline/status reconciliation completed, with quest rules awaiting a verifiable live source.
- [x] Medium article draft v1 prepared and internally source-checked.
- [ ] Medium article reviewed and finalized.
- [ ] YouTube/video deliverable prepared.

## Publication guardrails

The required Week 1 article title is exactly:

**What is a private EVM blockchain, and who offers one?**

The first two sentences must directly answer that question. The article should be a concise, reader-facing narrative that selects the strongest relevant evidence from this repository. It should not reproduce this research log or list every technology discovered.

Keep the article's offer-type distinctions visible: direct product/stack, framework, deployment tooling, client, and managed platform are not interchangeable. Preserve the caveat that no named private production deployment was independently verified in this review.

## Research integrity

Every material claim must be traceable to a source, exact file/section/line/commit/block/transaction where applicable, access date, method, and stated limitation. Preserve conflicting evidence. Do not silently overwrite earlier research records; corrections should be additive and explained.

No deployment, transaction, wallet action, permission change, merge, publication, or other state-changing operation outside the explicitly authorized research-file updates should occur without the user's approval.
