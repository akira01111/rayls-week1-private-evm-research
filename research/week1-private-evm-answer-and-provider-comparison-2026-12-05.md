# What is a private EVM blockchain, and who offers one?

**Research synthesis date:** 5 December 2026  
**Project:** Rayls Deep Answer — Week 1  
**Evidence basis:** Stage 4 definition investigation; Stage 5 provider screening; Stage 6 provider documentation/source verification and follow-ups; Stage 7 architecture/access-boundary review and correction integration.  
**Status:** Research synthesis for the Week 1 answer. This is not a named-deployment survey, production audit, security audit, or final Medium article.

## 1. Direct answer

A **private EVM blockchain** is a distinct blockchain network that executes EVM-compatible smart-contract bytecode and is reserved for a bounded organization or participant group rather than open to general public participation. The phrase is an operational description, not one standardized product category; “private,” “permissioned,” “EVM-compatible,” and “transaction-confidential” describe different properties and must be assessed separately.

The most direct product/stack candidates in this review are **Rayls Sovereign** and **ZKsync Prividium Ledger**. **Polygon CDK** and **Avalanche L1** are frameworks through which a provider or institution can configure a private EVM network. **Hyperledger Besu** is EVM client software used to build and operate networks, not a private blockchain product by itself. **Kaleido** is a managed blockchain platform with a Besu-based EVM option, rather than one specific blockchain.

That is the central answer: direct private-chain product/stack offers, chain-building frameworks, client software, and managed platforms exist, but they are not interchangeable.

## 2. What “private EVM blockchain” means in this research

### 2.1 Three qualification tests

A candidate qualifies for the core comparison only when evidence supports three separate propositions:

1. **A blockchain ledger exists.** There must be a distinct distributed ledger with blocks, participating nodes, and a validation or block-production process. An application, RPC endpoint, privacy protocol, or compute enclave alone is not a blockchain.
2. **The ledger executes EVM bytecode.** Solidity support, Ethereum-style JSON-RPC, wallet compatibility, or a bridge is not sufficient by itself. Evidence should identify an EVM execution implementation or a specific runtime that executes EVM-compatible bytecode.
3. **The network has a bounded participation boundary.** The architecture must reserve the network for an identified organization/group or restrict general public participation. A public chain with permissioned validators is not automatically a private chain.

These are the project's operational screening criteria, not a verbatim ISO definition. Stage 4 inspected the ISO 22739:2024 catalogue record but did not obtain the full standard text needed to verify the exact current wording of individual entries. The older ISO 22739:2020 wording cited in the Stage 1 discovery report must not be represented as verified wording of the current 2024 edition.

**Primary references**
- [Ethereum — Networks](https://ethereum.org/developers/docs/networks/): describes a private Ethereum network as one whose nodes are not connected to public networks, and clarifies that “private” means reserved or isolated, not necessarily protected or secure.
- [Ethereum — Ethereum Virtual Machine](https://ethereum.org/developers/docs/evm/): describes EVM execution of smart-contract code.
- [NISTIR 8202 — Blockchain Technology Overview](https://csrc.nist.gov/pubs/ir/8202/final): separates permission to publish blocks from read access and transaction-submission policy, and discusses selective disclosure in some permissioned networks.
- [ISO 22739:2024 catalogue record](https://www.iso.org/standard/82208.html): confirms current edition metadata only; the full term-level text was not inspected.

### 2.2 Keep four dimensions separate

| Dimension | What it answers | What it does not prove |
|---|---|---|
| **Private / public network** | Who the network is reserved for; whether it is isolated from public networks | That transactions are encrypted from members or operators |
| **Permissioned / permissionless actions** | Who may validate, publish blocks, submit transactions, deploy contracts, invoke functions, or administer the network | That read access is restricted |
| **EVM execution** | Whether the network executes EVM-compatible bytecode, and which fork/opcodes/precompiles it supports | That it is connected to Ethereum Mainnet or inherits Ethereum security |
| **Transaction confidentiality** | Which fields/state are visible to public users, participants, validators, operators, counterparties, and auditors | That the network itself is private or permissioned |

A network can be private but expose transaction data to every member. A network can be public while restricting who validates blocks. Permissioning one action does not automatically permission every other action.

### 2.3 Confidentiality is a separate qualification

The word “private” must not be used as shorthand for encrypted transactions. For every candidate, ask separately:
- Who can read blocks, transactions, and state?
- Are transaction contents visible to all validators or members?
- Does the operator have a separate decryption or audit capability?
- Is confidentiality provided by the chain architecture, a data-availability arrangement, a cryptographic privacy protocol, or a confidential-compute environment?

This distinction is material to Rayls. Rayls Private Network documentation describes multiple participant-operated Sovereign chains connected through a shared Besu Hub. Its documented operator governance services have a separate view/decryption capability for traffic crossing the Hub. The Enygma visibility table distinguishes the Hub validator/member view from the operator's view. A 5 December Reddit clarification attributed to a Rayls team/moderator says an individual Hub validator cannot decrypt Private Network traffic merely by participating in consensus; the account identity was not independently authenticated. Pinned governance/relayer code is recorded only as source observation, not runtime proof. Deployment-specific key custody, process isolation, network/API ACLs, and access to governance services or decrypted data remain unknown (ST7-R15 and ST7-R17).

## 3. Provider comparison

“Direct product/stack” does not mean that a named production deployment was independently verified.

| Provider / offer | Offer type | What the reviewed evidence supports | Important qualification |
|---|---|---|---|
| **Rayls Sovereign** | Direct private-chain product candidate | Rayls describes Sovereign as an EVM-compatible chain operated by one institution in that institution's environment. Official Axyl source inspection shows a Reth/revm-based EVM implementation. | The private perimeter and access model remain vendor claims until checked against a named deployment. No named private production deployment was independently verified. Do not conflate one Sovereign ledger with the wider Rayls Private Network, which connects multiple Sovereign chains through a shared Hub. Axyl source evidence is implementation-architecture evidence only; it does not establish bytecode conformance or full parity with every Ethereum fork. |
| **ZKsync Prividium** | Direct private-chain stack (Prividium Ledger) plus operating/control layer (Core/Commander) | Product documentation describes a permissioned Validium architecture with a sequencer, prover, off-chain data/state components, and Ethereum-anchored state commitments/proofs. Commander/Core can also work with a supported existing private EVM chain. | The exact execution target/runtime is configuration- and version-dependent. Prividium Core source lists zksync-os and besu targets with materially different capability maps. The reviewed evidence does not tie a specific target/version to a named production deployment. |
| **Polygon CDK** | Chain-building framework; private configuration is configuration-dependent | Polygon documentation describes a privacy spectrum and an institution-oriented OP Stack private Validium profile using OP-Succinct, SP1 Hypercube proving, and AltDA. It also describes a distinct CDK Besu Sovereign mode. | Do not treat all CDK chains as private or confidential. The legacy CDK node/Validium stack is retired; reviewed sources do not map the announced 2026 private Validium profile to an exact maintained release or named production deployment. The documented OP-Succinct AltDA integration is marked experimental and has specific availability/implementation limits. |
| **Avalanche L1** | Sovereign L1 framework; privacy depends on configuration | Avalanche documents validator and network controls. validatorOnly=true limits a validator's P2P exposure of chain contents to non-validator peers; the default is false and every validator must enable it for the documented full-private behavior. Separate Transaction AllowList and Contract Deployer AllowList controls govern transaction submission and contract deployment. | These controls are distinct and configuration-specific. allowedNodes can permit named non-validator peers to sync. The inspected Subnet-EVM README describes a separate VM plugin process and Cancun support, not Pectra. No named private EVM L1 deployment or actual validator configuration was independently verified. |
| **Hyperledger Besu** | EVM client / enabling software | Besu is an active Ethereum execution client with documented private-network, node-permissioning, and account-permissioning capabilities. | Besu is not itself a ready-made private blockchain. Local permissioning applies to the local node and does not automatically force other operators to enforce the same policy. A concrete Besu network must be assessed as its own deployment. |
| **Kaleido** | Managed blockchain platform | Kaleido advertises managed permissioned networks and lists Besu among supported protocols; the Besu route is the EVM-relevant option in this review. | Kaleido is a platform for provisioning/operating customer networks, not one blockchain. A customer list or product page does not prove a named current EVM deployment or its privacy configuration. |

### 3.1 Direct product/stack candidates

**Rayls Sovereign.** The vendor describes an institution-operated EVM-compatible chain. The official Axyl repository inspection supports the EVM implementation architecture (Reth/revm and a network-specific fork schedule), but it is not a bytecode conformance test. The private perimeter and access controls remain official claims, and no named customer production deployment was independently inspected. The wider Rayls Private Network is a composition of multiple Sovereign chains connected through a shared Hyperledger Besu Hub; it is not one single Sovereign ledger. Enygma is a privacy protocol/environment in the Rayls ecosystem, not a separate blockchain to count as another private EVM chain.

**ZKsync Prividium.** The offer has two related but distinct modes: Prividium Ledger as a private chain/Validium stack, and Prividium Core/Commander as an operating/control layer that can also work over a supported existing private EVM chain. Source inspection lists zksync-os and besu target types; several ZKsync-specific capabilities are not available on the Besu adapter. A statement about one mode must not be generalized to the other. The precise EVM runtime/version and data/DA operator for a named production instance remain unknown.

### 3.2 Frameworks and enabling software

**Polygon CDK.** CDK is not one uniform chain. The 2026 institution-private profile is a vendor-announced configuration, not proof that all CDK deployments are private. Keep the OP Stack private Validium profile separate from CDK Besu Sovereign mode and from the retired legacy CDK node/Validium stack. The current AltDA documentation identifies experimental status and warns that data availability depends on the operator/server; a missing commitment can prevent proof production, with no documented recovery path past the missing data. Do not imply that cryptographic integrity checks guarantee data availability.

**Avalanche L1.** Avalanche offers a framework for sovereign L1s; an individual L1 qualifies for this EVM comparison only if its selected VM actually provides EVM execution. Private visibility is not automatic: the documented setting is node-specific, defaults to false, and must be enabled by every validator for the stated full-private behavior. Transaction submission and contract deployment are separate permissioning surfaces. A private L1 claim requires inspection of a concrete chain's VM, every validator's configuration, allowed nodes, transaction rules, deployer rules, and governance.

**Hyperledger Besu.** Besu is the execution client used to construct and operate an Ethereum-compatible network. The network's actual privacy and permissioning depend on how all participating nodes are configured and coordinated. Besu's local permissioning must not be described as network-wide enforcement unless every operator applies and enforces the relevant policy.

**Kaleido.** Include Kaleido when discussing managed services that help institutions provision and operate permissioned networks. Do not list it as if Kaleido itself were one private EVM chain; the EVM-specific path identified in this research is its Besu option.

## 4. Candidates not counted as private EVM blockchain offers

These systems are relevant adjacent technologies, but the reviewed evidence does not establish the required bounded private-network boundary:

- **Oasis Sapphire:** documented as a confidential EVM-compatible ParaTime. Confidential execution is not, by itself, evidence of a private participant-membership boundary.
- **TEN Protocol:** the reviewed source lead describes TEE-based confidential EVM execution on an Ethereum L2; a bounded private-network membership model was not established.
- **Energy Web Chain:** described in the reviewed material as a public permissioned PoA chain. Permissioned block production alone does not make a network private.
- **Energy Web X:** described as a public permissionless EVM-compatible network, so it does not meet the current private-network criterion.
- **GoQuorum:** historical client; the reviewed official documentation/repository is archived and says it is no longer actively maintained or supported.
- **Polygon Edge:** historical framework; the reviewed official repository is archived/read-only.

These exclusions are bounded to the evidence reviewed in Stages 5–6. They are not universal claims that no future version or different configuration could qualify.

## 5. What the evidence allows us to conclude

1. **There is no single standard product category called “private EVM blockchain.”** Use an operational definition and evaluate the ledger, EVM execution, network boundary, permissions, confidentiality, offer type, and availability separately.
2. **The clearest direct product/stack candidates in this evidence set are Rayls Sovereign and ZKsync Prividium Ledger.** Their EVM and privacy qualifications still have version/deployment boundaries; neither is backed here by an independently inspected named customer production deployment.
3. **Polygon CDK and Avalanche L1 are enabling frameworks, not one invariant private chain.** Their privacy properties depend on the selected architecture and configuration.
4. **Besu is client software.** It can be used to build a private network, but the client itself is not the network.
5. **Kaleido is a managed platform.** Its Besu option is relevant to private EVM network provisioning, but a platform offer is not the same as a specific deployed chain.
6. **Private does not mean transaction-confidential.** A private membership boundary, validator permissioning, read access, transaction submission, and operator/auditor visibility are separate questions.
7. **No named private production deployment was independently verified for the candidates in this review.** Product documentation, source code, test/development environments, and named production operation are different evidence classes.

## 6. Evidence map and primary references

### Definition and taxonomy
- [Ethereum Networks](https://ethereum.org/developers/docs/networks/) — private/public network framing and consortium networks.
- [Ethereum Virtual Machine](https://ethereum.org/developers/docs/evm/) — EVM execution concept.
- [NISTIR 8202](https://csrc.nist.gov/pubs/ir/8202/final) — permission model, read access, transaction submission, and selective disclosure.
- [ISO 22739:2024 catalogue](https://www.iso.org/standard/82208.html) — current edition metadata only; full term-level definitions were not inspected.

### Rayls
- [Private Network roles](https://docs.rayls.com/docs/private-network-roles) — parties, operator view key, governance services, and roles. Claim IDs: ST7-R02–ST7-R09, ST7-R15, ST7-R17.
- [Operating a Rayls Private Network](https://docs.rayls.com/docs/operating-a-rayls-private-network) — operator services, governance listener, and participant view-key flow. Claim IDs: ST7-R01–ST7-R05, ST7-R10–ST7-R12, ST7-R15–ST7-R17.
- [Enygma privacy and auditing](https://docs.rayls.com/docs/enygma-privacy-and-auditing) — validator/member versus operator visibility. Claim IDs: ST7-R04, ST7-R05, ST7-R11, ST7-R14–ST7-R16.
- [Axyl protocol client README at pinned commit](https://github.com/raylsnetwork/axyl/blob/580419b6394b083f55bbd32c1ae2396c4a459d65/README.md) and [Axyl EVM crate documentation](https://github.com/raylsnetwork/axyl/blob/580419b6394b083f55bbd32c1ae2396c4a459d65/doc/crates/execution/evm.md) — Reth/revm implementation architecture observations; no runtime conformance test.
- [Rayls PNH governance decryptor at pinned commit](https://github.com/raylsnetwork/rayls-sovereign-pnh-governance/blob/2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3/cmd/listener/adapters/crypto/decryptor.go) — source observation only.
- [Rayls Sovereign relayer encryption at pinned commit](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/service/encrypt.go) — source observation only.
- [Reddit clarification attributed to a Rayls team/moderator](https://www.reddit.com/r/Rayls/s/vbxqtfZSni) — account identity not independently authenticated.

### ZKsync Prividium
- [Prividium architecture](https://docs.zksync.io/zk-stack/prividium/architecture) — private Validium architecture. Claim IDs: ST7-P01, ST7-P05.
- [Prividium Proxy RPC](https://docs.zksync.io/zk-stack/prividium/proxy) — proxy permission model and forced L1-to-L2 bypass. Claim IDs: ST7-P02, ST7-P03, ST7-P05.
- [Prividium Core target types](https://github.com/matter-labs/prividium-core/blob/657c40ca4ad5ec57e3e19eb1d02027d7448681c7/apps/permissions-api/src/utils/target-chain.ts) and [supported settings](https://github.com/matter-labs/prividium-core/blob/657c40ca4ad5ec57e3e19eb1d02027d7448681c7/apps/permissions-api/src/chains/supported-settings.ts) — source observations; target feature maps differ. Claim IDs: ST7-P04, ST7-P05.

### Polygon CDK
- [CDK overview](https://docs.polygon.technology/chain-development/cdk) — modes and execution-stack distinctions. Claim IDs: ST7-PC01, ST7-PC03, ST7-PC05.
- [CDK privacy configuration](https://docs.polygon.technology/chain-development/cdk/privacy) — OP Stack private Validium, AltDA trust model, limitations, and deployment options. Claim IDs: ST7-PC02–ST7-PC09.
- [Legacy CDK repository](https://github.com/0xPolygon/cdk) — archived/retired legacy node stack; not evidence that historical deployments ceased operating.
- [Current cdk-op-reth runbook](https://github.com/0xPolygon/cdk-op-reth) — inspected separately; not proven to be the exact maintained implementation of the announced private Validium profile.

### Avalanche L1
- [Avalanche L1 configuration](https://academy.avax.network/docs/nodes/chain-configs/avalanche-l1s/avalanche-l1-configs) — validatorOnly and allowedNodes. Claim IDs: ST7-A01, ST7-A02.
- [Permissioning precompiles](https://build.avax.network/academy/avalanche-l1/access-restriction/02-genesis-activation/01-permissioning-precompiles) — transaction and deployer controls. Claim IDs: ST7-A03, ST7-A04.
- [Subnet-EVM README at inspected AvalancheGo commit](https://github.com/ava-labs/avalanchego/blob/6a38cfc220d22754ac3b2503d988c7a206ae5a5c/graft/subnet-evm/README.md) — EVM implementation/fork and separate-process observation. Claim ID: ST7-A05.
- Pinned transaction/deployer allowlist source observations are recorded in the Stage 7 source register. Claim ID: ST7-A06.

### Hyperledger Besu and Kaleido
- [Besu permissioning documentation](https://docs.besu-eth.org/private-networks/concepts/permissioning) — node/account permissioning and local-policy limitation. Claim IDs: ST7-B01, ST7-B02.
- [Besu README, release 26.11.3](https://github.com/besu-eth/besu/tree/26.11.3) — client classification. Claim ID: ST7-B03.
- [Kaleido Permissioned Chains](https://www.kaleido.io/product/permissioned-chains) — managed platform offer and Besu option (S6-KALEIDO); the reviewed material does not establish a named customer deployment.

## 7. Evidence limitations and publication guardrails

- The Stage 4–7 records are principally documentation and source inspections. They do not constitute production deployment audits, cryptographic audits, or independent security assessments.
- No named current private production deployment was independently identified and inspected for the provider candidates in this comparison.
- Rayls ST7-R15 is an architecture-level OFFICIAL_CLAIM based on a clarification attributed to a team/moderator in a supplied Reddit thread; the account identity was not independently authenticated. ST7-R17 remains UNKNOWN for deployment-specific key custody, process isolation, network/API ACLs, and access to governance services or decrypted data.
- The Rayls /docs/auditing route/version discrepancy remains ST7-R16 UNKNOWN; do not call that route stale.
- Prividium's exact execution target and runtime must be tied to a specific release/deployment. The Besu adapter does not have the same feature map as the ZKsync OS target.
- Polygon's announced private Validium profile must not be equated with the retired legacy CDK node/Validium stack or assumed to map to the current cdk-op-reth runbook. The documented OP-Succinct AltDA integration is experimental and has material availability limits.
- Avalanche's validatorOnly, allowedNodes, transaction allowlist, and deployer allowlist controls must be evaluated independently on every relevant node/chain.
- Besu's local permissioning is not network-wide enforcement unless operators coordinate and enforce the same policy.
- Do not state a named customer deployment, production configuration, runtime behavior, or security guarantee unless new evidence directly establishes it.
- Do not frame privacy as anonymity, untraceability, or mixer functionality. Do not introduce token-price, yield/APY, airdrop, or roadmap-as-live claims.

## 8. Relation to existing repository evidence

This synthesis is additive. It does not replace or rewrite the underlying records. Use the following as detailed evidence sources:

- research/stage4-definition-investigation-2026-12-03.md
- research/stage5-provider-screening-2026-12-03.md
- research/stage6-provider-verification-2026-12-03.md
- research/stage6-follow-up-polygon-avalanche-2026-12-03.md
- research/corrections/stage7-review-correction-2026-12-04/research/stage7-architecture-access-boundary-review-2026-12-03.md
- research/corrections/stage7-review-correction-2026-12-04/analysis/claim-ledger-stage7-2026-12-03.csv
- research/corrections/stage7-review-correction-2026-12-04/analysis/access-visibility-matrix-stage7-2026-12-03.csv
- research/corrections/stage7-review-correction-2026-12-04/sources/source-register-stage7-2026-12-03.csv

**Next publication step:** adapt this synthesis into the Medium article using the exact required title, with the first two sentences directly answering the question. Keep the article shorter than this research record and retain source links for material factual claims.
