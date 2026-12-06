# Stage 8.4 — Medium Draft v1 Fact-Check and Editorial QA

**Review date:** 6 December 2026 (Asia/Jakarta)  
**Repository:** `akira01111/rayls-week1-private-evm-research`  
**Branch:** `stage7-correction-integration-2026-12-04`  
**Stage 7:** CLOSED at documentation/source-review scope  
**Stage 8:** IN_PROGRESS  
**Stage 8.4 status:** Draft v1 created; internal source QA PASS WITH LIMITATIONS; user editorial review pending

## 1. Draft identity

- **Exact title:** What is a private EVM blockchain, and who offers one?
- **Draft path:** `publication/medium/what-is-a-private-evm-blockchain-and-who-offers-one-draft-2026-12-06.md`
- **Claim-source map:** `publication/medium/claim-source-map-stage8-2026-12-06.csv`
- **Draft length:** approximately 1,914 words at this review.
- **Links:** 46 inline Markdown links, including provider documentation, pinned source revisions, and the selected-sources section.
- **Opening:** the first sentence defines the private-EVM network; the second names the two leading direct product/stack candidates and distinguishes the other offer types.

This is a working draft for user review, not a published article or a submission-ready package.

## 2. Structural and editorial checks

| Check | Result | Notes |
|---|---|---|
| Exact title | PASS | Matches the locked Week 1 title exactly |
| Opening answer | PASS | First two sentences answer both “what is it?” and “who offers it?” |
| Operational definition | PASS | Uses the Stage 8 definition; does not claim to quote ISO |
| Provider taxonomy | PASS | Direct candidates, frameworks, EVM framework, deployment tooling, client and managed platform are separated |
| Claim source map | PASS | 28 claim-source rows, 7 columns, consistent CSV widths, unique source IDs |
| Inline primary-source links | PASS | Material provider claims have inline sources and a source list |
| First-hand check | PASS WITH LIMITATION | Existing 3 December Public Chain RPC observation is explicitly limited to Public Mainnet/Testnet |
| Rayls audit boundary | PASS AFTER CORRECTION | Explorer has no built-in login/roles according to docs; API is described as returning the same decrypted data to those who can reach it, without asserting the API has no authentication of its own |
| Enygma Public status | PASS | Explicitly described as a testnet pilot on the Rayls Public Chain, not a mainnet or separate private-EVM chain |
| Production deployment claims | PASS | No named customer production deployment is presented as independently audited |
| Quest restrictions | PASS | No anonymity/untraceability/mixer claims, token price, yield/APY, airdrop, or roadmap-as-live claims detected |
| Publication status | PASS | No external publishing or quest submission occurred |

## 3. Claim-level review summary

### Definition and taxonomy

The definition is presented as the project's operational rule, not a formal ISO 22739:2024 definition. The article separates network membership, read visibility, transaction submission, contract permissions, EVM execution and transaction confidentiality. The bridge/gateway point is labelled as inference in the source map and retains the caveat that gateway access and exposed data need separate assessment.

### Rayls

The draft distinguishes:
- Rayls Sovereign as the single-institution ledger;
- Rayls Private Network as the shared Hub connecting multiple Sovereign ledgers;
- Rayls Public Chain as a separate permissionless EVM Layer 1; and
- Enygma as a privacy protocol with Sovereign and Public editions.

Current Rayls architecture documentation supports the Axyl/Reth description and July 2026 transition statement. Current operating documentation supports the operator view-key and Hub-crossing decryption description. Current Auditor Explorer documentation says the Explorer has no login or roles, reads data decrypted by the Governance Listener, and that anyone able to reach the Explorer or underlying Governance API can see the decrypted cross-chain view. The draft deliberately does **not** state that the API itself has no authentication/roles; it says the operator must protect both services at deployment level.

The draft does not imply that a read-only view key grants spending authority. It does not claim the named deployment's API/ingress/key custody/process isolation was inspected.

### Prividium

The draft uses official Prividium architecture documentation for the private Validium, sequencer/prover, off-chain data/state, Proxy RPC and Ethereum settlement description. It uses the pinned Prividium Core source only to establish that `zksync-os` and `besu` target types exist. It does not assign either target to a named customer deployment. ZKsync OS and EraVM interpreter statements are kept distinct.

### Polygon and Avalanche

Polygon's May 2026 private Validium announcement is attributed to Polygon. The OP Succinct AltDA document is described separately as experimental/under active development; its separate server boundary and inspected commitment limitations are not represented as proof that it is the exact deployed Polygon profile.

Avalanche privacy controls are described conditionally and per-node. The article does not say all Avalanche L1s are private by default. Validator visibility, transaction submission and contract-deployment permissioning remain separate controls.

### Other offers and adjacent projects

Cosmos EVM is classified as a framework, Kotal as deployment tooling, Besu as an execution client, and Kaleido as a managed platform. Stratus, Indy-Besu and ev-reth are excluded from the direct-product list for the evidence-specific reasons recorded in the provider matrix and source map. The market comparison is explicitly not exhaustive.

### Personally checked RPC observation

The article reuses the existing user-performed, read-only Public Chain RPC observation dated 3 December 2026. The draft explicitly states that it does not verify a private Sovereign node, its runtime chain ID, membership or confidentiality. It does not reconstruct the missing UTC timestamp or request bodies.

## 4. Remaining limitations and release gates

1. The exact current quest page/form, deadline, content length/format and submission requirements remain **UNVERIFIED**. This is a P0 submission gate; the supplied handoff deadline must not be assumed current.
2. ST7-R16, ST7-R17, ST7-P05 and ST7-PC05 remain residual UNKNOWNs and are disclosed/scoped.
3. The draft is awaiting user editorial review. Any new material claim introduced in revisions must be added to the source map and checked before release.
4. External publication, social posting and quest submission have not been performed and require separate explicit user approval.

## 5. Disposition

**Internal source QA: PASS WITH LIMITATIONS.**  
**Medium draft v1: READY FOR USER EDITORIAL REVIEW.**  
**Stage 8.4: DRAFT V1 CREATED; USER REVIEW PENDING.**  
**Stage 8.5: NOT STARTED; hold until the Medium draft/evidence review is completed.**

No evidence status has been upgraded by this editorial review. No production deployment was tested, no state-changing operation was performed, and nothing was published or submitted.
