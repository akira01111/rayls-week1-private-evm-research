# Stage 8.1 — Final Research Adjudication

**Review date:** 6 December 2026 (Asia/Jakarta)  
**Project:** Rayls Deep Answer — Week 1  
**Repository:** `akira01111/rayls-week1-private-evm-research`  
**Branch:** `stage7-correction-integration-2026-12-04`  
**Review baseline:** `5c0e2b2598391622505e0c812aab9f7e3d34b06f`  
**Research question:** **What is a private EVM blockchain, and who offers one?**  
**Stage 8.1 disposition:** COMPLETE — operational definition and provider taxonomy adjudicated for Week 1 publication, subject to the scope limitations below.

## 1. Executive finding

The reviewed evidence supports a clear distinction between **a private EVM chain product**, **a configurable chain-building framework**, **an EVM framework**, **deployment tooling**, **an execution client**, and **a managed blockchain platform**. These are different offers and should not be counted as interchangeable providers.

For the current evidence set:

- **Rayls Sovereign** is the strongest direct private-EVM product candidate. Rayls describes it as a sovereign EVM-compatible ledger operated by one institution inside that institution's perimeter. Official architecture documentation identifies Axyl consensus with a Reth execution layer. This remains a provider claim and source-supported architecture, not an independent audit of a named customer deployment or a full EVM conformance test.
- **ZKsync Prividium** is a direct private-chain/Validium stack candidate. Its architecture describes a private ZKsync Chain with its own sequencer and prover, off-chain transaction/state data, and a Proxy RPC authorization layer. Its exact execution target and runtime for any named Prividium instance remain unestablished. ZKsync's current documents describe both ZKsync OS and the older EraVM EVM interpreter; their compatibility properties are not interchangeable.
- **Polygon CDK** is a chain-building framework with an officially announced institution-private Validium configuration. The exact maintained implementation and named deployment are not verified; the OP Succinct AltDA documentation inspected for this review labels the feature experimental/under active development and places the separately operated AltDA server outside the repository's scope.
- **Avalanche L1** is a sovereign L1 framework. Its private visibility depends on per-validator configuration and separate transaction/deployer controls. A named EVM L1 and all validator configurations were not inspected.
- **Cosmos EVM** is an EVM framework for Cosmos SDK chains, not a direct private-EVM chain product. Its documented address allow/deny controls apply to contract calls and creation, not by themselves to network membership.
- **Kotal Operator** is Kubernetes-based Ethereum deployment tooling, not a managed chain offer. Its current maintenance/support status is not established.
- **Hyperledger Besu** is an EVM execution client capable of participating in private networks. Besu itself is not a ready-made private network product; its local permissioning rules do not automatically enforce a common policy across all other nodes.
- **Kaleido** is a managed blockchain platform that supports Besu among other protocols. It can provision permissioned networks, but it is not one specific blockchain.

The provider discovery is bounded, not an exhaustive market census. The classification above is the defensible answer from the inspected material; it must not be presented as a complete list of every provider in the market.

## 2. Operational definition v0.2 for this research

The Stage 4 working definition v0.1 is retained as the historical basis. For the Week 1 final answer, Stage 8.1 adopts this clarified operational version:

> **A private EVM blockchain is a distinct distributed blockchain ledger that executes EVM-compatible smart-contract bytecode and whose network membership or peer participation is restricted to an identified organization or bounded group, rather than being open to arbitrary public participation.**

This is a project screening rule informed by the reviewed technical sources. It is **not** represented as a verbatim ISO definition or as a formal industry-wide standard.

### 2.1 Three qualification gates

A candidate is classified as a direct private-EVM product/stack only when the evidence supports all three gates at the offer/architecture level:

1. **Distinct ledger:** the offer provides or instantiates a blockchain ledger with blocks and a validation/block-production process. An application, API, privacy protocol, confidential-compute environment, bridge, or execution library alone is not a blockchain ledger.
2. **EVM execution:** the ledger executes EVM-compatible smart-contract bytecode through an identified EVM engine or execution environment. Solidity support, Ethereum JSON-RPC, MetaMask compatibility, a chain ID, or a bridge alone is insufficient. Record target, version, fork level, opcode, precompile, gas, and system differences where known.
3. **Bounded network participation:** the ledger/network is reserved for an identified organization or bounded participant group, with admission/peer/validator participation controlled at the network layer. A public chain does not become a private chain merely because it has a restricted validator set or a contract-address allowlist.

A framework can be capable of producing a qualifying private EVM network when configured correctly without the framework itself being a direct private-chain product. A named deployment can only be called verified when that specific deployment and its configuration have been independently inspected.

### 2.2 Independent properties that must not be collapsed

| Property | What it asks | What it does not establish by itself |
|---|---|---|
| Private network membership | Who may join, peer, validate, or operate the ledger | That all transaction contents are secret |
| Permissioned block production | Who may publish/validate blocks | That the network is private or read access is restricted |
| Read visibility | Who can read blocks, state, APIs, and transaction records | Who may validate or submit transactions |
| Transaction submission | Who may send transactions | Who may deploy contracts or read ledger data |
| Contract permissions | Who may deploy contracts or call functions | Network membership or network-wide confidentiality |
| EVM execution | Whether EVM bytecode is executed and to what compatibility level | Private membership or confidentiality |
| Transaction confidentiality | Which fields are visible to public users, members, validators, operators, counterparties, and auditors | A private network boundary |

Ethereum's documentation describes a private network as one whose nodes are not connected to a public network and expressly clarifies that “private” means reserved or isolated, not protected or secure. NISTIR 8202 separately describes permissioned block publishing and notes that read and transaction-submission policies can differ. Therefore, a public network with permissioned validators is not enough to meet this project's private-network test.

A controlled bridge or relayer to a public chain does not, by itself, make the private ledger's membership public. The gateway and the data exposed through it must instead be assessed as separate interfaces and disclosure paths.

### 2.3 What the definition does not promise

The label “private EVM blockchain” does not promise:
- confidentiality from other admitted members, validators, operators, auditors, or service providers;
- anonymity, untraceability, or mixer-like functionality;
- cryptographic correctness or security merely because the network is private;
- identical behavior to every Ethereum fork, opcode, precompile, gas schedule, or system contract;
- production readiness or a named production deployment;
- independent confirmation of vendor claims.

## 3. Final provider adjudication

The companion file `research/stage8-provider-adjudication-matrix-2026-12-06.csv` contains the candidate-by-candidate gates, evidence type, publication treatment, and open limitations. This section records the reasoning that must be preserved in the final article.

### 3.1 Direct private-chain product/stack candidates

#### Rayls Sovereign — strongest direct product candidate

Rayls documentation describes Sovereign as a sovereign EVM-compatible chain operated by one institution, installed inside that institution's perimeter. Current architecture documentation identifies Axyl as the v3.0 ledger, with Narwhal/Bullshark consensus and a Reth execution layer. Rayls states the migration from Geth/Clique to Reth/Axyl occurred in July 2026. These are current provider statements supported by architecture/source observations; they are not independent runtime or conformance tests.

Keep the layers distinct:
- **Rayls Sovereign** is the institution-operated ledger.
- **Rayls Private Network** is the permissioned multi-institution architecture connecting participant Sovereign chains through a shared Hub. It is not one single Sovereign ledger.
- **Rayls Public Chain** is a separate permissionless EVM Layer 1 and is not a private chain.
- **Enygma** is a privacy framework/protocol used in Rayls environments, not a separate blockchain product to count as another private EVM network. Enygma Public must be described as a testnet pilot where relevant.

**Critical access-boundary correction for publication:** current Rayls operating documentation states that the Private Network operator's governance services hold the operator view secret key. When an institution joins, its view private key is encrypted to the operator. The governance listener decrypts cross-Hub traffic, including Enygma transfers, DvP terms, and arbitrary inter-chain message payloads. Activity that remains inside a single Sovereign ledger does not cross the Hub and is outside this documented operator audit path. The operator's view is read-only with respect to spending; spend authority remains with each institution's own spend key.

The current Auditor Explorer documentation also says:
- the Explorer itself has no keys and performs no decryption; it reads already-decrypted governance API data;
- the Explorer and API have no built-in login/roles in the documented implementation;
- anyone who can reach them can see all decrypted cross-chain transactions, not only a scoped subset;
- access control is the operator's deployment responsibility.

Do not write that a separate auditor alone receives a scoped key or that the Explorer itself decrypts transactions. Current documentation says the operator is the auditor at this layer; an auditor/regulator granted access sees the same full cross-chain view. Deployment-level authentication, network ACLs, key custody, and process isolation remain unverified (ST7-R17).

Rayls' public website states that four Sovereign chains are in production with financial institutions. That is an **attributed vendor claim**, not an independently verified named-deployment finding. The reviewed research has not inspected the configuration of a named customer production deployment. Keep those two statements distinct.

**Publication-safe classification:** direct private-EVM product candidate; institutional privacy boundary is described by the provider and the EVM architecture is supported by source/documentation review. Do not imply independent deployment verification or a full EVM conformance audit.

#### ZKsync Prividium — direct private-chain stack candidate; runtime is target-dependent

Prividium documentation describes a permissioned Validium chain with a private ZKsync Chain, its own sequencer and prover, off-chain state/transaction data, an authorization Proxy RPC, and state commitments/proofs anchored to Ethereum. Its documentation describes authentication and role/function-level access policies. The docs recommend keeping the standard RPC private and filtering user interaction through the Proxy RPC.

Prividium Core source at pinned commit `657c40ca4ad5ec57e3e19eb1d02027d7448681c7` declares `zksync-os` and `besu` target types with different feature/capability maps. This establishes that the operating layer can target more than one execution environment; it does not establish which target/version any named customer deployment uses.

Current ZKsync documentation says ZKsync OS is fully EVM-equivalent and initially targets Cancun, while noting some precompiles are not supported and additional L2-specific behavior exists. Separate EraVM EVM-interpreter documentation expressly lists unsupported opcodes and gas differences and says it is not 100% EVM-compatible. Do not generalize ZKsync OS properties to every Prividium deployment or to an EraVM interpreter target.

**Publication-safe classification:** direct private-chain/Validium stack candidate with an EVM-capable execution path; the exact target/runtime/version remains unknown for a named instance. Do not claim that every Prividium deployment is fully EVM-equivalent or production-configured in the same way.

### 3.2 Chain-building and sovereign-L1 frameworks

#### Polygon CDK — framework with announced institution-private Validium configuration

Polygon's 12 May 2026 announcement describes a private Validium configuration powered by Succinct, designed for transaction data to remain in an institution-operated data-availability environment while commitments and proofs settle to Ethereum. This is an official product/configuration claim, not independent proof of a maintained implementation or named deployment.

The OP Succinct AltDA documentation reviewed on 6 December 2026 labels the feature experimental/under active development, says the AltDA server is operated separately and outside the repository's scope, and lists Keccak256 as supported while generic commitment type is not supported in the inspected release. The DA server's storage, replication, and availability guarantees are explicitly outside that implementation scope.

The legacy Polygon CDK node/Validium stack must not be conflated with the announced 2026 privacy profile or treated as the current implementation. The inspected evidence does not map the announced private configuration to an exact maintained release and named production deployment (ST7-PC05).

**Publication-safe classification:** chain-building framework with an announced private Validium configuration; the specific stack/version/DA operator must be established per deployment.

#### Avalanche L1 — sovereign framework; private behavior depends on configuration

Avalanche describes L1s as sovereign networks with their own membership and validator rules. Its official configuration documentation states that Avalanche Subnets are public by default, `validatorOnly` defaults to false, and the setting is node-specific. Every validator must enable the setting to create the documented full private subnet; `allowedNodes` can explicitly permit named non-validator NodeIDs to sync.

Transaction submission and contract deployment are separate controls: the Transaction AllowList and Contract Deployer AllowList are distinct precompiles/configurations. Neither should be inferred from `validatorOnly`.

An EVM L1 candidate additionally requires evidence of the specific VM/plugin and its version. No named Avalanche EVM L1 and complete set of validator configurations were inspected in this research.

**Publication-safe classification:** sovereign L1 framework; an individual Avalanche L1 may qualify only after the EVM runtime, membership, all validator visibility settings, allowed peers, transaction policy, deployer policy, and read/API surface are inspected.

### 3.3 EVM framework, deployment tooling, client, and managed platform

#### Cosmos EVM — EVM framework for Cosmos SDK chains

The official repository describes Cosmos EVM as an EVM integration for existing or new Cosmos SDK chains, with Solidity execution and Ethereum JSON-RPC. Its documented “Permissioned EVM” option allows address-level allow/deny controls for calling and creating contracts. These rules are not proof of private validator membership, network admission, or private ledger visibility. The inspected repository says it remains in v0.x while audit, testing, stability work, and benchmarking continue.

**Classification:** EVM framework, not a direct private-EVM chain offer.

#### Kotal Operator — Kubernetes deployment tooling

Kotal documents deployment of private and public Ethereum networks and supports Ethereum clients such as Besu, Geth, and Nethermind. Its Ethereum custom-resource API is labelled alpha/`v1alpha1` in the pinned documentation. The latest commit returned by the reviewed GitHub commits endpoint was dated 4 May 2024; repository metadata also showed activity later in 2026, so commit age alone is not proof that the project is abandoned. Current maintenance, security support, release compatibility, and production readiness remain UNKNOWN.

**Classification:** deployment automation/tooling, not a managed chain product.

#### Hyperledger Besu — EVM execution client

Besu is an active Ethereum execution client with documentation for private networks, node permissioning, and account permissioning. Its documentation stresses that peer-to-peer permissioning requires participants to cooperate. Local permissioning applies to the operator's own node and does not force other nodes to apply the same rule to blocks they produce. A real private network therefore depends on coordinated peer configuration, consensus, governance, and network controls.

**Classification:** EVM client/enabling software, not a standalone private-chain product. Besu can be used inside a private network; the network is the deployment formed by its operators.

#### Kaleido — managed blockchain platform

Kaleido markets a managed platform for provisioning and governing permissioned blockchain networks and lists Besu among supported protocols. This makes it relevant to institutions seeking managed infrastructure for a Besu-based EVM network. Kaleido remains a platform/provider category, not one specific EVM blockchain ledger.

**Classification:** managed blockchain platform with an EVM/Besu option.

### 3.4 Adjacent systems not counted as direct private-EVM offers

- **CloudWalk Stratus:** the inspected README describes an EVM-compatible ledger but explicitly states that the project is not aiming to be a blockchain. It fails the distinct-ledger/blockchain test used here.
- **Hyperledger Indy-Besu:** the inspected README calls its intended network public permissioned and EVM-compatible. Permissioned is not synonymous with private under this project's criteria.
- **ev-reth:** a specialized Reth/Evolve integration. The inspected contract-deployment allowlist does not establish network membership or a private peer/validator boundary.
- **Enygma:** a privacy framework/protocol within Rayls environments, not a separate blockchain offer.
- **Rayls Public Chain:** a separate permissionless public EVM network, not a private chain.
- **Legacy Polygon CDK node/Validium:** historical/retired stack; do not treat it as evidence of the current 2026 private Validium implementation.

## 4. Residual unknowns and publication treatment

| Item | Status | Publication treatment |
|---|---|---|
| ISO 22739:2024 exact terminology | UNKNOWN; full term-level text was not inspected | Call the definition an operational research rule, not an ISO definition |
| EVM fork/opcode/precompile conformance for each candidate | PARTIAL / target-dependent | Say “EVM-compatible” only at the supported, sourced scope; avoid blanket equivalence |
| Rayls named-deployment key custody, process isolation, network/API ACLs and decrypted-data access | ST7-R17 UNKNOWN | Describe documented architecture as provider documentation/source observations; do not infer customer configuration |
| Rayls `/docs/auditing` route/version discrepancy | ST7-R16 UNKNOWN | Do not call either route stale without evidence |
| Prividium named target/runtime/version and deployed proxy/DA configuration | ST7-P05 UNKNOWN | Keep runtime target per-instance unresolved |
| Polygon exact maintained private Validium implementation and named deployment | ST7-PC05 UNKNOWN | Attribute 2026 configuration announcement; distinguish it from retired legacy stack and experimental AltDA details |
| Avalanche named EVM L1 and all validator/allowlist configs | UNKNOWN | Discuss framework controls conditionally, not as universal defaults |
| Kotal maintenance/support status | UNKNOWN | Mention the observed old commit date only with the repository-not-archived caveat, or omit from concise article |
| Complete provider-market coverage | NOT ESTABLISHED | Describe the list as a bounded evidence-based comparison, not exhaustive |

These limitations do not automatically block an article if the relevant claims are scoped and disclosed. They must not be silently promoted to PASS or described as vulnerabilities.

## 5. Publication-safe answer

The answer to the Week 1 question should be framed as follows:

A private EVM blockchain is a distinct ledger that executes EVM bytecode and restricts network participation to a defined organization or group. The private boundary is separate from who can read transaction data, submit transactions, deploy contracts, or audit activity.

In the reviewed evidence set, **Rayls Sovereign** and **ZKsync Prividium** are the two leading direct private-chain product/stack candidates. Polygon CDK and Avalanche L1 are frameworks that can support private configurations; Cosmos EVM is an EVM framework; Kotal is deployment tooling; Besu is an execution client; and Kaleido is a managed platform. The research has not independently audited a named customer production deployment for these candidates, and confidentiality must be assessed separately from network privacy.

This paragraph is a research conclusion, not the final Medium manuscript. It can be tightened during the editorial stage without broadening the claims.

## 6. Primary source register for this adjudication

Accessed/reviewed on 6 December 2026 unless an immutable historical revision is specified.

### Definition and taxonomy
- [Ethereum.org — Networks / Private networks](https://ethereum.org/developers/docs/networks/)
- [Ethereum.org — Ethereum Virtual Machine](https://ethereum.org/developers/docs/evm/)
- [NISTIR 8202 — Blockchain Technology Overview (2018)](https://csrc.nist.gov/pubs/ir/8202/final)
- [ISO 22739:2024 catalogue record](https://www.iso.org/standard/82208.html) — metadata only; full wording not inspected.

### Rayls
- [Rayls Docs — Rayls Sovereign](https://docs.rayls.com/docs/a-warm-introduction-rayls-sovereign)
- [Rayls Docs — Sovereign architecture and components](https://docs.rayls.com/docs/rayls-sovereign-architecture)
- [Rayls Docs — Operating a Rayls Private Network](https://docs.rayls.com/docs/operating-a-rayls-private-network)
- [Rayls Docs — Private Network Auditor Explorer](https://docs.rayls.com/docs/private-network-auditor-explorer)
- [Rayls website — What is Rayls?](https://www.rayls.com/what-is-rayls) — attributed provider statement; not independent deployment verification.

### ZKsync Prividium and EVM runtime
- [Prividium — Architecture](https://docs.zksync.io/zk-stack/prividium/architecture)
- [Prividium — Proxy RPC API](https://docs.zksync.io/zk-stack/prividium/proxy)
- [ZKsync OS — FAQ](https://docs.zksync.io/zksync-network/zksync-os/faqs)
- [EraVM EVM Interpreter — FAQ](https://docs.zksync.io/zksync-protocol/era-vm/evm-interpreter/faq)
- [EraVM EVM Interpreter — Differences from Ethereum](https://docs.zksync.io/zksync-protocol/era-vm/evm-interpreter/evm-differences)
- [Prividium Core — pinned target-chain source](https://github.com/matter-labs/prividium-core/blob/657c40ca4ad5ec57e3e19eb1d02027d7448681c7/apps/permissions-api/src/utils/target-chain.ts)
- [Prividium Core — pinned supported-settings source](https://github.com/matter-labs/prividium-core/blob/657c40ca4ad5ec57e3e19eb1d02027d7448681c7/apps/permissions-api/src/chains/supported-settings.ts)

### Polygon and Avalanche
- [Polygon — Private CDK privacy upgrade, 12 May 2026](https://polygon.technology/blog/build-a-private-blockchain-for-your-institution-with-privacy-upgrade-to-polygon-cdk)
- [OP Succinct — Alt-DA Server (experimental documentation)](https://succinctlabs.github.io/op-succinct/validity/experimental/altda.html)
- [Avalanche — L1 configuration / validatorOnly and allowedNodes](https://build.avax.network/docs/nodes/chain-configs/avalanche-l1s/avalanche-l1-configs)
- [Avalanche — Transaction and Contract Deployer AllowList precompiles](https://build.avax.network/academy/avalanche-l1/access-restriction/02-genesis-activation/01-permissioning-precompiles)

### Other provider types
- [Cosmos EVM — official repository README](https://github.com/cosmos/evm/blob/main/README.md)
- [Besu — Permissioning documentation](https://docs.besu-eth.org/private-networks/concepts/permissioning)
- [Besu — Releases](https://github.com/besu-eth/besu/releases)
- [Kaleido — Permissioned Chains](https://www.kaleido.io/product/permissioned-chains)
- [Kotal — pinned README](https://github.com/kotalco/kotal/blob/74f7bc5a94b58b31fc9c6776f599f76ea433dfeb/README.md)
- [CloudWalk Stratus — pinned README](https://github.com/cloudwalk/stratus/blob/bae42d486176fdff3046e48de1dab2eef2da1045/README.md)
- [Hyperledger Indy-Besu — pinned README](https://github.com/hyperledger-indy/indy-besu/blob/543ec573921a236e8e9e8a6e850dd650c19b0522/README.md)
- [ev-reth — pinned README](https://github.com/evstack/ev-reth/blob/155538ed6c2e7af937cd1054755ac7976c6e0a2b/README.md)

## 7. Stage 8.1 disposition and next step

**Stage 8.1 is COMPLETE for the Week 1 operational definition and provider taxonomy.** The companion CSV is the normalized comparison record. The historical Stage 4–7 records remain unchanged; this adjudication is an additive Stage 8 determination.

The next step is **Stage 8.2 — Publication-blocker review and personally checked item**:
1. classify each unresolved point as P0 publication blocker, disclosed limitation, or out of scope;
2. choose a relevant personally checked technical item based on accessible, authorized test evidence;
3. record its exact method, timestamp, artifact, result, and limitation;
4. avoid state-changing or production testing unless separately authorized.

**No Medium draft, video production, external publication, or quest submission is performed by closing Stage 8.1.**
