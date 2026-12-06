# Rayls Deep Answer — Week 1 Research

**Research question:** What is a private EVM blockchain, and who offers one?  
**Research review date:** 6 December 2026 (Asia/Jakarta)  
**Repository:** `akira01111/rayls-week1-private-evm-research`  
**Research status:** Findings adjudicated for the reviewed source set; deployment-specific and market-coverage limitations remain open.

---

## 1. About this research

This repository contains an evidence-led investigation of private EVM blockchains and the organizations or projects that offer products, frameworks, infrastructure, or software relevant to building them.

The goal is not to collect every project that uses the words *private*, *permissioned*, or *EVM*. The goal is to determine what each offer actually provides and classify it correctly. In particular, the research separates:

- a product or stack intended to provide a private blockchain;
- a framework that can be configured to build one;
- an EVM framework for another blockchain architecture;
- deployment and orchestration tooling;
- an EVM execution client; and
- a managed blockchain infrastructure platform.

These categories are not interchangeable. A tool that deploys private Ethereum nodes is not itself a blockchain network. An execution client is not, by itself, a complete private network. A smart-contract allowlist does not establish private network membership. A privacy protocol running on a public chain does not turn that public chain into a private blockchain.

The active repository is organized around the adjudicated findings and their supporting evidence. Historical stage reports and working material remain in `archive/` so that the research trail is preserved without presenting every intermediate note as a current conclusion.

## 2. Research question and scope

The exact question addressed is:

> **What is a private EVM blockchain, and who offers one?**

The investigation focuses on three questions:

1. What minimum properties should a network have before this research classifies it as a private EVM blockchain?
2. Which reviewed offers satisfy those criteria at the product or architecture level?
3. Which other projects are relevant but belong to a different category, such as a framework, EVM client, deployment tool, or managed platform?

This is a bounded research comparison, not an exhaustive global market census. The provider list reflects the sources and repositories inspected for this research. A project not listed here should not be assumed to be absent from the market.

This repository addresses the private-EVM-chain question. It is not a continuation of the separate research question about how financial institutions can make private transactions on a public blockchain. Those two questions have different technical scopes and must not be merged.

## 3. Operational definition used in this research

For this investigation, a **private EVM blockchain** is:

> A distinct distributed blockchain ledger that executes EVM-compatible smart-contract bytecode and whose network membership or peer participation is restricted to an identified organization or bounded group, rather than being open to arbitrary public participation.

This is an operational screening definition adopted for this project. It is not presented as a verbatim definition from ISO 22739:2024. The full term-level wording of that standard was not inspected.

A direct candidate is assessed against three gates:

| Gate | What must be established | What is not sufficient by itself |
|---|---|---|
| **Distinct ledger** | A blockchain ledger with blocks and a validation or block-production process | An application, API, bridge, privacy protocol, execution library, or confidential-compute environment |
| **EVM execution** | EVM-compatible smart-contract bytecode is executed through an identifiable engine or execution environment | Solidity support, Ethereum JSON-RPC, MetaMask compatibility, a chain ID, or a bridge alone |
| **Bounded network participation** | Network admission, peer participation, or validator participation is controlled for an identified organization or bounded group | A contract-address allowlist or permissioned validator set on an otherwise public network |

Passing these gates at the product or architecture level does not automatically prove that a named customer deployment is operating correctly. A named deployment needs its own evidence: the actual network identity, runtime, access configuration, and relevant operational controls.

### Properties that must stay separate

The word *private* is not a complete description of a blockchain's security or visibility model. This research treats the following as separate questions:

- **Network membership:** who can join, peer with, validate, or operate the ledger?
- **Block production:** who is allowed to propose or validate blocks?
- **Read visibility:** who can inspect blocks, state, transaction records, and APIs?
- **Transaction submission:** who can send transactions?
- **Contract permissions:** who can deploy contracts or call selected functions?
- **EVM execution:** which runtime, fork, opcodes, precompiles, and gas behavior are supported?
- **Transaction confidentiality:** which fields can be seen by public users, members, validators, operators, counterparties, and auditors?

Restricting one of these actions does not establish the others. A private network may still expose transaction contents to every admitted member or to its operator. Conversely, a privacy protocol may hide selected transaction fields while the underlying blockchain remains public.

## 4. Main findings

The evidence reviewed supports two leading direct private-chain product/stack candidates:

| Candidate | Research classification | Main qualification |
|---|---|---|
| **Rayls Sovereign** | Leading direct private-EVM product candidate | Rayls describes an institution-operated EVM-compatible ledger. Its current architecture documentation identifies Axyl consensus and a Reth execution layer. This is provider documentation supported by source observations, not an independent audit of a named customer deployment or full EVM conformance test. |
| **ZKsync Prividium** | Direct private-chain / Validium stack candidate | Its documented architecture describes a private ZKsync Chain with its own sequencer and prover, off-chain state and transaction data, and a Proxy RPC authorization layer. The exact target and runtime of a named instance remain unresolved. |

Other reviewed offers belong to different categories:

| Offer | Classification | Why it is not counted as the same type of direct product |
|---|---|---|
| **Polygon CDK** | Chain-building framework with an announced institution-private Validium configuration | The announcement is an official provider claim. The exact maintained implementation and a named deployment were not verified. The reviewed OP Succinct AltDA documentation describes its feature as experimental / under active development. |
| **Avalanche L1** | Sovereign L1 framework; private behavior is configuration-dependent | The documented `validatorOnly` setting is node-specific and defaults to false. Full private P2P visibility requires the relevant setting on every validator; transaction and contract-deployer controls are separate. |
| **Cosmos EVM** | EVM framework for Cosmos SDK chains | Documented address-level controls govern selected contract calls and creation. They do not establish private network membership or private ledger visibility. |
| **Kotal Operator** | Ethereum deployment tooling | It can help deploy private Ethereum networks, but it is not itself a managed blockchain network. Current maintenance and production-support status remain unknown. |
| **Hyperledger Besu** | EVM execution client | Besu can be used in private networks, but its local permissioning settings do not automatically impose a common policy on all other nodes. |
| **Kaleido** | Managed blockchain platform with a Besu option | It can provision and operate permissioned networks, but it is not one specific EVM ledger. |

The full qualification reasoning, evidence class, publication treatment, and remaining limitations are in [the provider adjudication report](findings/provider-adjudication.md) and [the provider adjudication matrix](findings/provider-adjudication.csv).

### Important Rayls distinctions

The following Rayls components must not be collapsed into one another:

- **Rayls Sovereign** is the institution-operated ledger.
- **Rayls Private Network** is a permissioned multi-institution architecture connecting participant Sovereign ledgers through a shared Hub. It is not one single Sovereign ledger.
- **Rayls Public Chain** is a separate permissionless public EVM Layer 1. It is not a private chain.
- **Enygma** is a privacy protocol/framework used in Rayls environments, not a separate blockchain product. **Enygma Public** is described as a testnet pilot on the Public Chain, not as a separate private-EVM network.

The documented operator privacy boundary also matters. For cross-Hub activity in the Rayls Private Network, current provider documentation describes operator governance services holding an operator view secret and a Governance Listener decrypting cross-Hub traffic. The Auditor Explorer reads data already decrypted by the Governance Listener; it is not itself the decryption component. The Explorer documentation says it has no built-in login or roles. Deployment-specific API authentication, network ACLs, key custody, and process isolation were not independently checked for a named customer environment.

For the exact access categories and their evidence boundaries, see the [Rayls access-visibility matrix](findings/rayls-access-visibility-matrix.csv).

## 5. Chain ID evidence: Sovereign is not Public Chain

Chain IDs are especially easy to misattribute when multiple networks share a project name. This repository keeps documentation claims separate from runtime observations.

| Rayls environment | Chain ID | Evidence status |
|---|---:|---|
| Sovereign Production Mainnet | `487` | Listed in Sovereign configuration documentation; not runtime-verified against a Sovereign Mainnet node |
| Sovereign default Devnet | `2017` | Listed in Sovereign configuration documentation; not runtime-verified against a Sovereign Devnet node |
| Local CLI `--privacy-node-only` Axyl node | `12,345` | Returned by a direct local RPC check on 6 December 2026; applies only to this local CLI profile |
| Public Mainnet | `72,957` | Returned by the preserved Public Mainnet RPC check |
| Public Testnet | `7,295,799` | Returned by the preserved Public Testnet RPC check |

A separate local run of the pinned Rayls CLI using `--privacy-node-only` returned chain ID `12,345` from a single Axyl node at `127.0.0.1:8545`. This is a direct runtime observation of that local CLI profile, not a check of Sovereign Mainnet `487`, default Devnet `2017`, or a named customer deployment.

An older Axyl `test-and-attest.sh` script paired `rpc.testnet.rayls` with chain ID `2017`, but the current Axyl repository documentation says that the attestation script is retained for historical reference and is no longer part of the active build/release flow. It is not proof of a currently operating Sovereign Testnet endpoint. A DNS failure for that historical hostname is also not proof that a network does not exist.

The full distinction, source links, and limitations are recorded in [Rayls chain ID findings](findings/rayls-chain-identifiers.md).

## 6. How evidence is classified

Each material claim should be read together with its source, review scope, and limitation. The labels mean:

| Label | Meaning |
|---|---|
| **OFFICIAL CLAIM** | A provider or project source states the proposition. This establishes what the provider says, not necessarily what a live deployment does. |
| **SOURCE OBSERVATION** | A repository, documentation page, source revision, or configuration was directly inspected. |
| **OBSERVED** | A runtime, RPC response, interface, or reproducible check was directly observed. The precise environment and method must be stated. |
| **INFERENCE** | An analytical conclusion derived from identified evidence. It must not be presented as a direct source statement. |
| **UNKNOWN** | The reviewed evidence does not establish the proposition. |
| **NOT FOUND** | The item was not located within a stated search scope. This does not prove non-existence. |

A provider's product page, a pinned source-code revision, an RPC response from a public endpoint, and a customer's configured production deployment are different evidence types. They cannot be substituted for one another.

### Personally checked item

The repository preserves a read-only RPC check dated 3 December 2026 against Rayls Public Mainnet and Public Testnet. The check called:

- `eth_chainId`
- `web3_clientVersion`
- `eth_blockNumber`

The captured responses support the identity of the two **Public Chain** endpoints at the time and scope of the check. They do not test a private Sovereign node, private network membership, validator access, or transaction confidentiality. The exact UTC execution time and original request bodies were not preserved.

See the [RPC verification report](findings/rayls-public-chain-rpc-verification.md), [raw response record](findings/rayls-public-chain-rpc-check.json), and [RPC verification ledger](findings/rayls-public-chain-rpc-ledger.csv).

### Personally checked local Sovereign runtime

On 6 December 2026, a single Axyl node was started locally with the pinned Rayls CLI source commit `c356f9211b168c643d8f25d26df709af7dc4dd92` and the `--privacy-node-only` mode. Its container reached `healthy`, the init container exited with code `0`, and the local RPC returned:

| JSON-RPC method | Result |
|---|---|
| `eth_chainId` | `0x3039` = `12345` |
| `web3_clientVersion` | `1.2.2 (d2f372990fb102c7d0725925b4b36087bd3c87f2)` |
| `eth_blockNumber` | `0x343` = `835` |

The Axyl image used was pinned by the pulled digest `sha256:375b0f88a3bdcdcaeed130b369c8f5ab618a737ddbb4525693b95c7440d8f1e6`. This observation establishes that the specific local CLI mode started and answered these RPC calls. It does not establish Mainnet or Devnet runtime identity, customer deployment configuration, privacy controls, or production readiness.

See the [full local runtime verification record](findings/rayls-sovereign-local-runtime-verification-2026-12-06.md) for software provenance, environment, raw responses, reproduction commands, and limitations.

## 7. What this research does not establish

The following are limitations, not findings that a feature or control is absent:

- No named customer production deployment for the direct private-chain candidates was independently audited.
- Rayls named-deployment key custody, governance process isolation, network/API ACLs, and access to decrypted cross-Hub data remain unknown.
- The exact Rayls `/docs/auditing` route/version discrepancy remains unresolved.
- The local CLI `--privacy-node-only` profile returned chain ID `12345`; this does not verify Sovereign Mainnet `487`, default Devnet `2017`, or any named customer deployment. Those two documented environment values remain unverified by runtime RPC.
- The target/runtime and configuration of a named Prividium deployment remain unresolved, including Proxy RPC exposure, forced L1-to-L2 transaction filtering, and data-availability/database configuration.
- Polygon's exact maintained private Validium implementation/release and a named deployment remain unverified.
- No named Avalanche EVM L1 and complete validator configuration were inspected.
- Full EVM fork/opcode/precompile conformance was not tested for every candidate.
- The provider list is not an exhaustive market census.
- The full ISO 22739:2024 term-level wording was not reviewed.

These limits should remain visible in any later article, video, or external explanation. Do not upgrade a vendor claim into an independently verified deployment claim without new evidence.

## 7. Experiments

This repository records two experiments relevant to the private-EVM research question. Their evidence types must remain distinct.

| Experiment | Type | Status | Scope |
|---|---|---|---|
| **Experiment 1 — Rayls Sovereign EVM local runtime** | Direct local runtime observation | Completed | A single Axyl `--privacy-node-only` node was initialized and checked through JSON-RPC. See [the local runtime verification record](findings/rayls-sovereign-local-runtime-verification-2026-12-06.md). |
| **Experiment 2 — Enygma Public Testnet historical transaction and governance analysis** | Historical on-chain evidence analysis (read-only) | Main investigation complete within defined scope; limitations remain open | A 21 November 2026 historical transaction receipt, current SharedVault source comparison, proxy chronology, and scoped OwnerMultisig role review. See [Experiment 2 summary](experiments/experiment-2-enygma-historical-analysis-2026-11-28.md) and its [original source report](https://github.com/akira01111/rayls-private-transactions-research/blob/main/analysis/rayls-enygma/enygma-findings-summary-2026-11-28.md). |

**Experiment 2 is not a new deployment or a live two-participant Private Network test.** Enygma Public is described by the source report as a testnet pilot on Rayls Public Chain, not a separate private-EVM blockchain. The historical analysis is included as a bounded technical case study of public observability and encrypted transaction artifacts; it must not be presented as proof of a private EVM network or production readiness.

### Excluded deployment attempt — retained as recovery archive

The attempted local two-participant Enygma Private Network stack did not complete its deployment or functional transfer, settlement, and auditor-visibility checks. It is **not counted as a completed experiment** in the two-experiment plan. Its failure analysis and user-authorized cleanup records remain preserved for provenance:

- [Two-participant stack failure and recovery analysis](findings/rayls-enygma-two-participant-stack-recovery-analysis-2026-12-06.md)
- [Container/network cleanup transcript](evidence/raw/experiment-2/container-network-cleanup-2026-12-06.log)
- [Post-cleanup storage preflight transcript](evidence/raw/experiment-2/post-cleanup-storage-preflight-2026-12-06.log)
- [Approved volume cleanup transcript](evidence/raw/experiment-2/approved-volume-cleanup-2026-12-06.log)

The failed deployment attempt is retained as project history only; it is not represented as a successful result.

## 8. Repository map

The active area is intentionally compact and findings-oriented:

| Path | Purpose |
|---|---|
| `README.md` | Project overview, research approach, key conclusions, evidence labels, limitations, and navigation |
| `FINDINGS.md` | Concise consolidated findings for the Week 1 question |
| `findings/provider-adjudication.md` | Detailed reasoning behind provider classification and publication-safe treatment |
| `findings/zksync-prividium-l1-to-l2-filtering.md` | Pinned source-code review of Bridgehub-to-Mailbox L1-to-L2 filtering, filterer controls, and separate priority-operation paths |
| `findings/provider-adjudication.csv` | Structured provider comparison matrix |
| `findings/claim-source-map.csv` | Mapping between planned claims and their supporting sources |
| `findings/rayls-access-visibility-matrix.csv` | Rayls access and visibility observations, including their limits |
| `findings/rayls-chain-identifiers.md` | Sovereign and Public Chain ID evidence kept separate |
| `findings/rayls-sovereign-local-runtime-verification-2026-12-06.md` | Pinned CLI and Axyl image provenance, local node initialization, three JSON-RPC results, and test limitations |
| `findings/rayls-enygma-two-participant-stack-recovery-analysis-2026-12-06.md` | Failure analysis for the two-participant Enygma stack, verified runtime configuration, approved cleanup, storage limits, and the source-supported external Testnet recovery candidate |
| `evidence/raw/experiment-2/container-network-cleanup-2026-12-06.log` | User-provided terminal-output transcript documenting removal of old Experiment 2 containers/network and post-cleanup preservation checks for all six Experiment 2 volumes and the Experiment 1 volume |
| `evidence/raw/experiment-2/post-cleanup-storage-preflight-2026-12-06.log` | User-provided terminal-output transcript confirming backup checksums, absence of old containers/network, all seven volumes and their sizes, Docker/VM capacity, and retained image IDs |
| `evidence/raw/experiment-2/approved-volume-cleanup-2026-12-06.log` | User-provided terminal-output transcript confirming revalidation of all six backups, exact six-volume deletion, preservation of Experiment 1, and post-deletion Docker capacity |
| `findings/rayls-public-chain-rpc-verification.md` | Method and interpretation of the Public Chain RPC check |
| `findings/rayls-public-chain-rpc-check.json` | Preserved RPC responses |
| `findings/rayls-public-chain-rpc-ledger.csv` | Structured record of the RPC check |
| `findings/stage7-approved-source-observations.csv` | Reviewed Rayls source observations carried forward from Stage 7 |
| `sources/` | Source registers supporting the adjudicated findings and historical review stages |
| `sources/source-register-zksync-prividium-2026-12-06.csv` | Pinned era-contracts source paths, inspected locations, access status, and local SHA-256 fingerprints |
| `archive/` | Historical research notes, stage reports, earlier matrices, templates, working publication files, and supporting records retained for provenance |

### How to navigate the research

For a fast understanding, read `FINDINGS.md` first. To understand why a provider was included or assigned a different category, read the provider adjudication report and its CSV matrix. To trace individual article-level statements, use the claim-to-source map. For the Rayls privacy boundary or chain identity questions, open their dedicated matrices and reports. The source registers contain the source-level provenance needed to trace findings back to primary material.

## 9. Archive and change policy

The archive is retained so intermediate conclusions, corrections, and source records remain auditable. Archived material is not automatically a current conclusion. Where an archived report differs from a later adjudication, use the later findings document for the current Week 1 classification while preserving the historical record.

Empty or preliminary CSV scaffolds are retained under `archive/templates/` rather than being presented as current datasets. The unpublished Medium working copy is retained in the archive and must not be treated as finalized, published, or approved for submission.

Future changes to a material finding should:
1. identify the exact claim being changed;
2. record the new source, version/revision, and review date;
3. separate a direct observation from a provider claim or inference;
4. state what the new evidence does and does not prove; and
5. update the relevant finding, matrix, and source map together.

Do not silently rewrite historical evidence records or remove unresolved limitations. Do not deploy, submit transactions, change permissions, publish, or submit external work as part of repository maintenance.

---

**Current conclusion:** the reviewed evidence supports Rayls Sovereign and ZKsync Prividium as the two leading direct private-EVM product/stack candidates in this bounded source set. Polygon CDK and Avalanche L1 are configurable frameworks; Cosmos EVM, Kotal, Besu, and Kaleido belong to different infrastructure categories. Network privacy and transaction confidentiality remain separate questions, and no named customer production deployment was independently audited in this research.

## 10. Supplemental Prividium source evidence

The ZKsync Prividium L1-to-L2 filterer investigation has a supplemental source review covering public getters, access modifiers, Priority Mode state, and activation/deactivation conditions. Start here:

- Detailed findings and updated U01–U07 tracker: [`findings/zksync-prividium-l1-to-l2-filtering.md`](findings/zksync-prividium-l1-to-l2-filtering.md), Section 9.
- Source register: [`sources/source-register-zksync-prividium-2026-12-06.csv`](sources/source-register-zksync-prividium-2026-12-06.csv).
- Six pinned source snapshots: [`sources/source-snapshots/zksync-prividium/`](sources/source-snapshots/zksync-prividium/).

The supplement remains source-level evidence. Do not infer live deployment configuration, role identities, active Priority Mode, or bytecode provenance from these source files alone.
