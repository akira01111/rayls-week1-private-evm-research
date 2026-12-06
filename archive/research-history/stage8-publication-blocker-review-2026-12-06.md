# Stage 8.2 — Publication-Blocker Review and Personally Checked Evidence

**Review date:** 6 December 2026 (Asia/Jakarta)
**Repository:** `akira01111/rayls-week1-private-evm-research`
**Branch:** `stage7-correction-integration-2026-12-04`
**Research question:** **What is a private EVM blockchain, and who offers one?**
**Stage 8.2 disposition:** COMPLETE for publication-risk classification and identification of a relevant first-hand check. Live quest-rule verification remains a submission gate.

## 1. P0 / P1 / P2 decision

A residual UNKNOWN is not automatically a publication blocker. The decision depends on whether the article can state the central point accurately without pretending the unknown is resolved.

### P0 — must be resolved before the affected action

| ID | Blocker | Scope | Required treatment |
|---|---|---|---|
| P0-SUBMIT-01 | Live quest deadline, article/video format, length, and submission mechanism not verified against an active official quest page/form | Submission blocker, not a blocker to preparing a research draft | Do not submit or assume the handoff deadline is current. Obtain and inspect the exact live quest URL or authorized dashboard instructions before final release. |

**P0 content blockers for a carefully qualified Week 1 research draft:** none identified after Stage 8.1. The central answer can be presented as an operational definition and evidence-based provider taxonomy. Candidate status, official claims, and unresolved deployment limits must remain explicit.

### P1 — must be disclosed and scoped in the article

| Item | Status | Safe treatment |
|---|---|---|
| ST7-R16 — Rayls `/docs/auditing` route/version discrepancy | UNKNOWN | Do not call a route stale or infer which crawler/browser view represents every deployment. |
| ST7-R17 — Rayls named-deployment key custody, process isolation, API/network ACLs and access to decrypted data | UNKNOWN | Describe current public architecture docs and pinned source observations, not customer deployment configuration. |
| ST7-P05 — Prividium target/runtime, proxy exposure, forced L1 transaction filtering, DA/database config | UNKNOWN | State that Prividium is a private stack candidate but target/version and instance configuration are not established. |
| ST7-PC05 — Polygon current private Validium implementation/release and named deployment | UNKNOWN | Attribute the announced configuration and distinguish it from experimental AltDA implementation details and the retired legacy stack. |
| Avalanche named EVM L1 configuration | UNKNOWN | Explain controls conditionally; do not say all Avalanche L1s are private. |
| EVM fork/opcode/precompile differences | PARTIAL / target-dependent | Avoid claiming universal full Ethereum equivalence. |
| ISO 22739:2024 term-level wording | UNKNOWN | Call v0.2 an operational research definition, not an ISO definition. |
| Kotal current maintenance/support | UNKNOWN | Describe the tooling and dated repository evidence; do not call the project abandoned or production-supported. |
| Market completeness | NOT ESTABLISHED | Present providers as the reviewed set, not an exhaustive census. |
| Rayls claim of four Sovereign production chains | OFFICIAL CLAIM only | Omit from the central answer or attribute explicitly to Rayls; do not present as an independently verified deployment count. |

### P2 — outside the Week 1 publication scope

A complete global provider census, a full cryptographic audit, comprehensive EVM fork conformance testing for every candidate, and named-customer production deployment/security audits are outside the agreed Week 1 scope. They are not silently treated as complete.

## 2. Personally checked item selected for the Week 1 requirement

The project already contains a user-performed, read-only RPC check from the user's Codespaces terminal on **3 December 2026**. It is relevant to the Week 1 question because it confirms the identity of the **Rayls Public Chain** endpoints and prevents those public-chain observations from being incorrectly assigned to Rayls Sovereign or the Private Network.

### Method

Three read-only JSON-RPC methods were called against each endpoint:
- `eth_chainId`
- `web3_clientVersion`
- `eth_blockNumber`

No transaction, wallet, signing, deployment, or mutating method was used.

### Directly captured results

| Endpoint scope | Endpoint | `eth_chainId` | `web3_clientVersion` | `eth_blockNumber` |
|---|---|---:|---|---:|
| Rayls Public Testnet | `https://testnet-rpc.rayls.com/` | `0x6f5337` = 7,295,799 | `1.5.2 (08d5f4442b633a88e96ee80dca78d00613e4e943)` | `0x19837aa` = 26,752,938 |
| Rayls Public Mainnet | `https://mainnet-rpc.rayls.com/` | `0x11cfd` = 72,957 | `1.5.3 (6611b476d571e09b10b7e580a82e218cd68696b0)` | `0xefc178` = 15,712,632 |

The returned public-chain chain IDs match the corresponding Mainnet/Testnet IDs in the inspected Axyl source mapping. This is a first-hand runtime observation for those two **public** endpoints.

### Evidence locations

- Detailed method, raw responses, status matrix and limitations: `research/corrections/stage7-review-correction-2026-12-04/research/rayls-public-chain-rpc-verification-2026-12-03.md`
- Raw response-preservation record: `research/corrections/stage7-review-correction-2026-12-04/evidence/explorer-rpc/rayls-public-chain-rpc-check-2026-12-03.json`
- Companion ledger: `research/corrections/stage7-review-correction-2026-12-04/analysis/rayls-public-chain-rpc-verification-ledger-2026-12-03.csv`
- Axyl source mapping: [network.rs at pinned commit `580419b6394b083f55bbd32c1ae2396c4a459d65`](https://github.com/raylsnetwork/axyl/blob/580419b6394b083f55bbd32c1ae2396c4a459d65/crates/infrastructure/types/src/network.rs)

### Limitations — do not overstate the result

- The exact UTC execution time was not captured.
- The request bodies were assembled in the user's shell loop but not printed/saved in the supplied terminal output.
- No block hash or block contents were requested.
- The observations concern Rayls **Public Chain** endpoints only. They do not verify the runtime chain ID, VM configuration, privacy boundary, or access controls of a private Sovereign deployment.
- Sovereign Mainnet `487` and Sovereign Testnet `2017` remain documentation/source declarations, not RPC-measured values in this check. A candidate Sovereign Testnet hostname failed DNS resolution from the user's environment; that is not proof that the network or endpoint does not exist.

**Assessment:** This is a valid personally checked item for the Week 1 comparison at the limited scope of distinguishing Rayls Public Chain from private Sovereign/Private Network architecture. It is not a test of private-chain execution or transaction confidentiality. If the live quest instructions explicitly require a hands-on check of a private chain itself, this item alone will not satisfy that additional rule; that requirement is currently unverified.

## 3. Safe publication implications

The article may:
- use the personal RPC observation to explain that Rayls Public Mainnet/Testnet are distinct from the institution-operated Sovereign ledger;
- report the exact chain IDs and reported client versions with date and scope;
- explain that the public endpoints did not resolve the Sovereign runtime-ID question;
- describe Rayls' Sovereign architecture as provider documentation and Axyl/Reth implementation as source observation.

The article must not:
- present Public Chain RPC data as evidence that a private Sovereign node is running the same chain profile;
- imply that the public RPC check tested private membership or confidentiality;
- state the Sovereign chain ID as runtime-verified;
- describe DNS failure as proof of endpoint or network unavailability.

## 4. Stage 8.2 disposition and remaining dependency

**Stage 8.2 is COMPLETE** for blocker classification and selection of the first-hand item. The existing RPC check is adopted as the bounded personal observation for Week 1, with the limits above.

**Unresolved external dependency:** the exact live quest page/form and its rules have not been verified. This remains P0 for submission, but not for preparing a draft. Recheck it before 8.6 and do not rely on the supplied handoff deadline as current.
