# Findings — Rayls Deep Answer Week 1

**Review date:** 6 December 2026 (Asia/Jakarta)  
**Question:** What is a private EVM blockchain, and who offers one?

## 1. Operational definition

For this research, a **private EVM blockchain** is:

> A distinct distributed blockchain ledger that executes EVM-compatible smart-contract bytecode and whose network membership or peer participation is restricted to an identified organization or bounded group, rather than being open to arbitrary public participation.

This is an operational screening rule adopted for this research. It is not presented as a verbatim ISO definition. The exact term-level wording of ISO 22739:2024 was not inspected.

A direct candidate must pass three gates:

1. **Distinct ledger:** it provides or instantiates a blockchain ledger with blocks and a validation or block-production process.
2. **EVM execution:** it executes EVM-compatible smart-contract bytecode through an identifiable execution environment. Solidity support, JSON-RPC compatibility, a chain ID, or a bridge alone is insufficient.
3. **Bounded network participation:** admission, peer participation, or validator participation is restricted to an identified organization or bounded group at the network layer.

These properties must remain distinct: private membership does not by itself prove confidential transactions; validator permissioning does not prove private read access; a contract allowlist does not create a private network; and EVM compatibility does not imply identical behavior across all forks, opcodes, precompiles, gas schedules, or system contracts.

## 2. Provider findings

| Offer | Finding | What the evidence supports |
|---|---|---|
| **Rayls Sovereign** | Leading direct private-EVM product candidate | Rayls describes an institution-operated EVM-compatible ledger. Current architecture documentation identifies Axyl consensus and a Reth execution layer. This is provider documentation supported by source observations, not an independent audit of a named customer deployment or a full EVM conformance test. |
| **ZKsync Prividium** | Direct private-chain / Validium stack candidate | The documented architecture describes a private ZKsync Chain with its own sequencer and prover, off-chain state/transaction data, and a Proxy RPC authorization layer. The execution target and runtime for a named instance remain unresolved. |
| **Polygon CDK** | Chain-building framework with an announced institution-private Validium configuration | The announcement is an official provider claim. The exact maintained implementation, AltDA server operation, and a named deployment were not verified. The reviewed OP Succinct AltDA documentation describes the feature as experimental / under active development. |
| **Avalanche L1** | Sovereign L1 framework; private behavior is configuration-dependent | The documented `validatorOnly` setting is node-specific and defaults to false; full private P2P visibility requires the relevant setting on every validator. Transaction-submission and contract-deployer controls are separate. No named EVM L1 configuration was inspected. |
| **Cosmos EVM** | EVM framework for Cosmos SDK chains | Documented address allow/deny controls govern selected contract calls and creation; they do not establish private validator membership or network-wide read privacy. |
| **Kotal Operator** | Ethereum deployment tooling | It can help deploy private Ethereum networks; it is not itself a managed private-chain product. Current maintenance and production-support status remain unknown. |
| **Hyperledger Besu** | EVM execution client | Besu can participate in private networks. Its local permissioning rules do not automatically impose a shared policy on every other operator. |
| **Kaleido** | Managed blockchain platform with a Besu option | It can provision and operate permissioned networks, but it is not one specific EVM ledger. |

The reviewed evidence set therefore supports **Rayls Sovereign** and **ZKsync Prividium** as the leading direct product/stack candidates. The remaining offers belong to different categories and must not be counted as interchangeable direct private-chain products.

The provider search is bounded. It must not be described as an exhaustive market census.

## 3. Rayls architecture and privacy boundary

The following Rayls components are distinct:

- **Rayls Sovereign:** the institution-operated ledger.
- **Rayls Private Network:** a permissioned, multi-institution architecture connecting participant Sovereign ledgers through a shared Hub; it is not one single Sovereign ledger.
- **Rayls Public Chain:** a separate permissionless public EVM Layer 1, not a private chain.
- **Enygma:** a privacy protocol/framework used in Rayls environments, not a separate blockchain product. **Enygma Public** is described as a testnet pilot on the Public Chain, not a separate private-EVM chain.

For cross-Hub activity in the Rayls Private Network, current provider documentation describes an operator-side view capability: the operator's governance services hold the operator view secret and the Governance Listener decrypts cross-Hub traffic, including Enygma transfers, DvP terms, and inter-chain message payloads. Activity confined to one Sovereign ledger does not cross the Hub and is outside this documented cross-Hub audit path.

The Auditor Explorer is documented as a reader of data already decrypted by the Governance Listener; it does not perform the decryption itself. The Explorer documentation says it has no built-in login or roles. The documentation also says that anyone able to reach the Explorer or underlying Governance API can see the decrypted cross-chain view. Do **not** broaden this into a claim that the Governance API itself has no authentication mechanism in every deployment: API authentication and deployment ingress were not independently verified for a named customer environment.

The operator's view capability is read-only with respect to spending; it does not provide the institution's spend key or spending authority. Named-deployment key custody, process isolation, network/API ACLs, and access to governance services or decrypted data remain **UNKNOWN**.

## 4. Rayls chain identity: do not conflate Sovereign and Public Chain

The chain ID evidence is summarized in [Rayls chain ID distinctions](findings/rayls-chain-identifiers.md).

The key distinction is:

- Rayls Sovereign documentation lists **487** for Production Mainnet and **2017** for the default Devnet configuration. These remain documentation declarations; neither value has been runtime-verified against the corresponding Mainnet or Devnet environment.
- A separate local run of the pinned Rayls CLI using `--privacy-node-only` returned chain ID **12,345** from a single Axyl node at `127.0.0.1:8545`. This verifies that local CLI profile only. It does not verify Mainnet `487`, Devnet `2017`, or a named customer deployment.
- The old Axyl `test-and-attest.sh` script paired `rpc.testnet.rayls` with `2017`, but the current Axyl repository documentation says the on-chain attestation script is retained for historical reference and is no longer part of the active build/release flow. It is not proof of a currently operating Sovereign Testnet endpoint.
- The observed Rayls **Public Testnet** RPC endpoint `https://testnet-rpc.rayls.com` returns chain ID **7,295,799**. The previously captured Public Mainnet RPC check returned **72,957**. These public-chain observations do not verify Sovereign Mainnet or Devnet runtime identity.

A DNS failure for the historical `rpc.testnet.rayls` hostname is not proof that a network does not exist or that another endpoint is unavailable.

## 5. Personally checked public-chain RPC result

A read-only RPC check dated 3 December 2026 called `eth_chainId`, `web3_clientVersion`, and `eth_blockNumber` against Rayls Public Mainnet and Public Testnet endpoints. The preserved record shows:

| Endpoint | Chain ID (decimal) | Scope |
|---|---:|---|
| `https://mainnet-rpc.rayls.com/` | 72,957 | Rayls Public Mainnet |
| `https://testnet-rpc.rayls.com/` | 7,295,799 | Rayls Public Testnet |

This verifies those two public endpoints at the time and scope of the observation. It does not test private Sovereign membership, privacy, validator access, or runtime configuration. The exact UTC execution time and original request bodies were not preserved.

## 6. Residual limitations

The following remain unresolved and must not be relabelled as verified:

- **Rayls:** named-deployment key custody, governance process isolation, network/API ACLs, and access to decrypted cross-Hub data.
- **Rayls documentation:** exact `/docs/auditing` route/version discrepancy.
- **Rayls Sovereign:** the local CLI `--privacy-node-only` profile returned chain ID `12345` in a single-node runtime check. Mainnet `487` and default Devnet `2017` remain documentation-level claims; the local result does not verify either environment or a named customer deployment.
- **ZKsync Prividium:** a pinned source review confirms conditional filtering on the standard Bridgehub-to-Mailbox L1-to-L2 request path. The actual filterer address and runtime state, owner/admin/governance identities, Priority Mode runtime state, named deployment target/runtime/version, Proxy RPC exposure, and data-availability/database configuration remain UNKNOWN. See the [Prividium source review](findings/zksync-prividium-l1-to-l2-filtering.md).
- **Polygon CDK:** exact maintained private Validium implementation/release and named deployment.
- **Avalanche L1:** named EVM chain, VM version, all validator visibility settings, allowed peers, transaction/deployer controls, and read/API exposure.
- **EVM compatibility:** complete fork/opcode/precompile conformance for each offer.
- **Provider coverage:** exhaustive market completeness.
- **ISO terminology:** full ISO 22739:2024 definitions.


### ZKsync Prividium source-code review

A source review pinned to `matter-labs/era-contracts` commit
`dff4535dec9f92c5f8a98208641f65823aee1ef1` confirms that standard
Bridgehub L1-to-L2 requests reach a conditional Mailbox transaction-filter
check. The check is skipped when the configured filterer address is zero.
The reviewed Prividium filterer permits arbitrary transactions from
whitelisted senders and applies specific deposit conditions to other senders.

The review also identifies separate Gateway and service priority-operation
paths that use `_requestL2TransactionFree()` rather than the standard
filter-check helper. Those paths have their own source-level access
restrictions; their existence is not evidence of a permissionless user
bypass. Priority Mode configuration and its actual runtime state must also
be kept separate.

This is source-code evidence only. It does not establish the active
filterer address, deployment configuration, role-holder identities,
or runtime state of a named Prividium deployment. See the detailed
[Prividium source review](findings/zksync-prividium-l1-to-l2-filtering.md)
and its [source register](sources/source-register-zksync-prividium-2026-12-06.csv).


These are evidence limitations, not proof that a provider lacks a feature, that a control is absent, or that a vulnerability exists.

## 7. Canonical evidence records

- [Full provider adjudication](findings/provider-adjudication.md)
- [ZKsync Prividium L1-to-L2 filterer source review](findings/zksync-prividium-l1-to-l2-filtering.md)
- [ZKsync Prividium source register](sources/source-register-zksync-prividium-2026-12-06.csv)
- [Provider adjudication matrix](findings/provider-adjudication.csv)
- [Claim-to-source map](findings/claim-source-map.csv)
- [Rayls access-visibility matrix](findings/rayls-access-visibility-matrix.csv)
- [Rayls source observations](findings/stage7-approved-source-observations.csv)
- [Rayls Public Chain RPC report](findings/rayls-public-chain-rpc-verification.md)
- [Rayls Sovereign local runtime verification](findings/rayls-sovereign-local-runtime-verification-2026-12-06.md)
- [Preserved RPC responses](findings/rayls-public-chain-rpc-check.json)
- [RPC verification ledger](findings/rayls-public-chain-rpc-ledger.csv)
- [Source registers](sources/)

No named customer production deployment was independently audited, and no production security audit or penetration test was performed.

### Supplemental Prividium source review — 6 December 2026

Six additional files from `matter-labs/era-contracts` were preserved and line-inspected at pinned commit `dff4535dec9f92c5f8a98208641f65823aee1ef1`. The snapshots and SHA-256 fingerprints are in [`sources/source-snapshots/zksync-prividium/`](sources/source-snapshots/zksync-prividium/) and [`sources/source-register-zksync-prividium-2026-12-06.csv`](sources/source-register-zksync-prividium-2026-12-06.csv). The detailed supplement is in [`findings/zksync-prividium-l1-to-l2-filtering.md`](findings/zksync-prividium-l1-to-l2-filtering.md), Section 9.

The additional source review identifies getter functions for the chain ID, admin, Bridgehub, ChainTypeManager, transaction filterer, and settlement-layer fields; separates Priority Mode permission (`canBeActivated`) from active state (`activated`); and documents its source-level activation prerequisites, including a four-day priority-transaction expiry. It also maps the relevant access modifiers and ChainTypeManager deactivation forwarding path.

**Evidence boundary:** these are source-level findings only. No named deployment, live getter value, live role holder, active Priority Mode state, or deployed-bytecode match has been established. U01, U03, and U04 are partially advanced, not closed. See report Section 9.7 for the updated tracker.


## 7. Experiment status and evidence classification

The current research plan records two experiments, with different evidence types:

| Experiment | Type | Status |
|---|---|---|
| **1 — Rayls Sovereign EVM local runtime** | Direct local runtime observation on a single Axyl `--privacy-node-only` node | Completed within the recorded local scope |
| **2 — Enygma Public Testnet historical transaction and governance analysis** | Read-only analysis of a historical transaction receipt, current source comparison, proxy chronology, and scoped OwnerMultisig records | Main investigation complete within defined scope; historical-state and attribution limitations remain open |

Experiment 2 is a retrospective case study, not a fresh deployment, fresh transaction, or two-participant Private Network test. Its underlying evidence remains in the separate [rayls-private-transactions-research source report](https://github.com/akira01111/rayls-private-transactions-research/blob/main/analysis/rayls-enygma/enygma-findings-summary-2026-11-28.md). A concise project-level summary is in [Experiment 2](experiments/experiment-2-enygma-historical-analysis-2026-11-28.md).

The Enygma Public testnet pilot is on Rayls Public Chain. It is not a separate private-EVM blockchain and must not be classified as one. The historical receipt demonstrates public verification of emitted artifacts (one Nullifier, three Commitments, and three EncryptedNote events) without exposing plaintext payment contents to ordinary observers. The statement Nullifier and commitment values match their corresponding events. The receipt alone does not reveal plaintext sender, recipient, amount, token identity, or output-note ownership.

The SharedVault chronology and scoped role review support `0xad966...` as the best-supported implementation reconstruction for the 21 November 2026 transaction. This is not a direct historical storage-slot observation. Historical state at the target block was reported as pruned, and the review does not exclude every indirect or non-multisig administrative path.

Unresolved items include historical EIP-1967 implementation-slot value, indirect upgrade paths, historical verifier key/circuit, token identity/denomination/decimals, the meaning of statement[8], third output-note ownership, and independent auditor-key decryption. Do not upgrade any of these into verified claims.

### Excluded local deployment attempt — archive only

The attempted two-participant local Enygma Private Network stack did not complete. Transfer, settlement, and auditor-visibility workflows were not verified. This attempt is not counted as a successful experiment and is retained only in the recovery analysis and raw cleanup transcripts:

- [Failure and recovery analysis](findings/rayls-enygma-two-participant-stack-recovery-analysis-2026-12-06.md)
- [Container/network cleanup](evidence/raw/experiment-2/container-network-cleanup-2026-12-06.log)
- [Storage preflight](evidence/raw/experiment-2/post-cleanup-storage-preflight-2026-12-06.log)
- [Approved volume cleanup](evidence/raw/experiment-2/approved-volume-cleanup-2026-12-06.log)

## 8. Supplemental Rayls Enygma two-participant stack recovery review

The failed stack's read-only inspection confirmed these runtime facts:

- The Contracts container used image digest `sha256:2d11c35434cbea4e5ae606c04f91fbe7518b71c5c65973a429d466291a3b879d` and reported `PUBLIC_CHAIN_ENABLED=false`.
- Both participant configurations lacked `PRIVACY_NODE_DEPLOYMENT_PROXY_REGISTRY` and `PUBLIC_CHAIN_DEPLOYMENT_PROXY_REGISTRY`, while `PNH_DEPLOYMENT_PROXY_REGISTRY` was set.
- The governance DSN identified user `governance`, host `postgres`, and database `governance`; its redacted password did not match the stopped PostgreSQL container's configured `POSTGRES_PASSWORD`.
- The registry dependency chain is strongly supported by pinned Contracts source, but the causal link has not been independently proven.
- The exact database-role password stored in the old PostgreSQL data directory and the image-to-source provenance remain unknown.

The user approved removal of old Experiment 2 containers/network and then separately approved deletion of exactly six old Experiment 2 volumes. All six archives passed SHA-256 verification before and after deletion. The Experiment 1 volume remains preserved with its two exited containers; no Docker images were deleted.

After volume deletion, Docker reported one remaining volume (Experiment 1, 5.372 GB), 13 images using 6.871 GB, and 12 GB filesystem headroom. The filesystem-level free-space result was 12 GB both immediately before and after volume deletion, so the Docker-reported logical sizes of deleted volumes must not be represented as equivalent physical space recovered.

A source-supported lower-storage candidate exists: the pinned CLI provides an explicit `--public-chain rayls-testnet` preset for the full two-participant pulled-image stack. This uses the external Rayls Testnet (RPC `https://testnet-rpc.rayls.com/`, chain ID `7295799`) and does not add a third local Axyl node/data volume. It requires a user-funded deployer key held only in the stack's mode-0600 `.env` file and approximately 7 USDr for a fresh two-participant deployment according to the pinned CLI balance check. This is a configuration candidate, not a successful deployment. The official docs list the testnet RPC, chain ID and faucet.

The Governance/PostgreSQL password mismatch remains to be reconciled before starting services. Current Docker storage headroom also needs a physical-allocation check before deployment. Experiment 2 remains NOT COMPLETE.

See [the detailed Enygma recovery analysis](findings/rayls-enygma-two-participant-stack-recovery-analysis-2026-12-06.md), [old-container cleanup output](evidence/raw/experiment-2/container-network-cleanup-2026-12-06.log), [post-cleanup storage preflight](evidence/raw/experiment-2/post-cleanup-storage-preflight-2026-12-06.log), and [approved volume deletion output](evidence/raw/experiment-2/approved-volume-cleanup-2026-12-06.log).
