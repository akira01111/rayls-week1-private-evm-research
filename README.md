# Rayls Deep Answer — Week 1 Research

**Research question:** What is a private EVM blockchain, and who offers one?

**Repository:** `akira01111/rayls-week1-private-evm-research`  
**Research handoff date:** 3 December 2026 (Asia/Jakarta)  
**Status:** Repository scaffold initialized; independent verification has not yet started.

## Purpose

This repository records the methodology, source provenance, provider qualification work, Rayls architecture investigation, technical observations, and publication materials for Rayls Deep Answer Week 1.

The work must answer two linked questions:

1. What qualifies as a private EVM blockchain?
2. Which providers offer a qualifying product, and which instead provide clients, frameworks, platforms, privacy protocols, or confidential-compute environments?

## Scope boundaries

- This is Week 1 research. Do not merge it with the earlier question, “How can financial institutions make private transactions on a public blockchain?”
- Do not repurpose or modify the earlier repository: [rayls-private-transactions-research](https://github.com/akira01111/rayls-private-transactions-research).
- Keep Rayls Sovereign, Rayls Private Network, Rayls Public Chain, Enygma Sovereign, and Enygma Public technically distinct.
- Treat the Stage 1 report as discovery material, not as independent verification.
- Do not present vendor claims, testnet demonstrations, search snippets, or code-string matches as stronger evidence than they support.

## Evidence status vocabulary

Use these labels consistently:

- **VERIFIED** — supported by evidence directly inspected within a stated scope.
- **OFFICIAL CLAIM** — stated by a provider or project source but not independently verified.
- **OBSERVED** — directly observed in a repository, interface, explorer, runtime, or repeatable check.
- **INFERENCE** — analytical interpretation based on cited evidence.
- **UNKNOWN** — not established.
- **NOT FOUND** — not located within the explicitly described search scope; not proof of non-existence.

Where useful, retain the more specific handoff outcomes **NOT LOCATED IN REVIEWED SCOPE**, **INCONCLUSIVE**, **CONTRADICTED**, and **NOT APPLICABLE**.

## Repository map

| Path | Purpose |
|---|---|
| `METHODOLOGY.md` | Evidence rules, source handling, reproducibility, and safety boundaries |
| `research/` | Research brief, definitions, qualification matrix, Rayls architecture, open questions |
| `sources/` | Source register and provenance metadata |
| `evidence/` | Direct observations, code inspection, and explorer/RPC records |
| `analysis/` | Claim ledger and documented discrepancies |
| `publication/` | Medium and YouTube deliverables after research review |

## Current stage

- [x] Week 1 question and handoff context recorded.
- [ ] Definition and provider qualification rules independently verified.
- [ ] Provider qualification matrix completed.
- [ ] Rayls architecture and auditor documentation investigated.
- [ ] Relevant technical check selected and performed, if justified.
- [ ] Evidence ledger reviewed.
- [ ] Article and video prepared after evidence review.

## Research integrity

Every material claim must be traceable to a source, exact file/section/line/commit/block/transaction where applicable, access date, method, and stated limitation. Preserve conflicting evidence. Do not silently overwrite earlier research records; corrections should be additive and explained.

No deployment, transaction, wallet action, permission change, commit, push, publication, or other state-changing operation should occur without the user's explicit approval.
