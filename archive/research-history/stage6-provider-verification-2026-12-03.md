# Stage 6 — Provider Documentation and Source Verification

**Research date:** 3 December 2026  
**Branch:** `stage6-provider-verification-2026-12-03`  
**Parent stage:** Stage 5 provider screening  
**Scope:** Read-only inspection of primary documentation and official source repositories.  
**Status:** Partial provider verification — not a runtime audit, security audit, or deployment survey.

## 1. Scope and method

Stage 6 tests the Stage 5 candidate classifications against current official product documentation, repository ownership, repository state, and selected implementation files. Source-code reading is distinguished from executing or testing that code.

For GitHub repositories, record the canonical owner/repository, visibility, default branch, archive state, inspected ref/commit, and exact file or blob where available. Repositories linked from the vendor's official documentation or official organization profile are treated as official-source leads; that provenance is not a security endorsement.

Evidence labels follow the project methodology:

- `OFFICIAL_CLAIM`: the provider's own documentation or product material states the proposition.
- `OBSERVED`: content was directly inspected in an official source repository or source file. This does not mean the code was built, run, or behaviorally tested.
- `VERIFIED`: a directly inspected and reproducible fact within the stated scope.
- `UNKNOWN`: the inspected evidence does not establish the proposition.
- `INFERENCE`: a reasoned interpretation, not a source statement.

No live network was deployed, no transaction was sent, and no provider software was built or executed in this stage.

## 2. Findings by candidate

### 2.1 Rayls Sovereign — direct-product candidate; source implementation observed

**Official product description.** Rayls describes Sovereign as an EVM-compatible chain operated by one institution and installed inside that institution's environment. The same documentation presents external access as restricted by the institution's perimeter. These are vendor architecture claims, not independently measured properties of a named customer deployment.

**Separate network layers.** Rayls Private Network is described as multiple Sovereign chains connected through a central Hyperledger Besu Hub. The documentation assigns operational roles across the Hub, institutional Sovereign/Privacy Nodes, relayers, key services, and network operator. Therefore, do not call the multi-institution Private Network one single Sovereign ledger; record the institution-level ledger and the connecting network as separate architectural levels.

**Implementation evidence.** The official `raylsnetwork/axyl` repository is public and not archived. Its README describes Axyl as the Rayls Network protocol client, combining EVM execution built on Reth with DAG-based BFT consensus (Narwhal + Bullshark). The inspected EVM crate documentation says the crate wraps Reth and builds execution from consensus output. The workspace manifest includes Reth EVM/revm dependencies and pins the Rayls Reth fork to `v1.11.0-rayls.1`. This is direct source inspection supporting the implementation architecture; it is not a bytecode execution test and does not establish parity with every current Ethereum fork.

The Axyl hardfork schedule has distinct devnet, testnet, mainnet, and local schedules. That is further evidence that EVM behavior is network-profile/fork-schedule dependent. A separate full fork/opcode/precompile comparison remains open.

**CLI deployment qualification.** The official Sovereign CLI describes itself as provisioning a local demo environment. Its current README says bare `rayls init` starts one local Sovereign/Axyl node bridged to a public chain; `--full` adds a local multi-participant Private Network Hub and related services. This is evidence about the CLI's local demo defaults, not proof that a production Sovereign deployment must be Hub-less or that a standalone production mode is supported. The Axyl `dev` subcommand documentation separately calls its one-validator dev mode non-production and describes it as 1-of-1 with no Byzantine fault tolerance. Do not conflate the CLI's `local` hardfork profile with the separately documented `dev` subcommand unless code establishes that mapping.

**Stage 6 conclusion.** Keep Rayls Sovereign as the leading direct private-EVM product candidate. EVM implementation is `OBSERVED` in the official Axyl source, while the private perimeter and access controls remain `OFFICIAL_CLAIM` pending a concrete configuration check. Named current production deployments and independent confirmation of a specific private deployment remain `UNKNOWN`.

### 2.2 ZKsync Prividium — direct-product candidate; product-specific EVM runtime unresolved

**Official product architecture.** Prividium documentation describes a licensed private, permissioned ZKsync chain/Validium with its own sequencer and prover, an off-chain database, role-based access control, and state commitments/proofs anchored to Ethereum. Deployment documentation separates public-facing proxy/RPC components from sequencer/prover and state database components in private subnets. The features documentation describes granular permissions for contract deployment and invocation, with OIDC or Sign-In with Ethereum authentication.

**EVM qualification caveat.** The generic ZKsync platform documentation is not sufficient to assert which execution VM/version is used by every Prividium deployment. ZKsync Era documentation describes the EraVM environment and an EVM interpreter that can execute unmodified EVM bytecode, while also documenting differences and opcode/gas limitations. Separate ZKsync OS Developer Preview documentation describes a newer fully EVM-equivalent execution environment targeting Cancun, with some precompile limitations noted in the preview material. The inspected Prividium product architecture does not identify, for a particular product release or deployment, whether it is running EraVM with its EVM interpreter, ZKsync OS, or another specific version/configuration.

**Stage 6 conclusion.** Keep Prividium as a direct private-chain product candidate, but leave the strict Gate B result `UNKNOWN / DEPLOYMENT VERSION NOT ESTABLISHED`. Do not state that all Prividium instances are fully EVM-equivalent. Product licensing/availability is documented; a named production deployment was not independently verified in this stage.

### 2.3 Polygon CDK — framework; privacy and execution depend on configuration

Polygon's 12 May 2026 article describes a privacy spectrum rather than one uniform CDK chain. The inspected article distinguishes:

1. a permissioned-access profile in which RPC/Explorer access is gated but transaction data may remain visible to authorized users; and
2. a confidential Validium profile that keeps raw data in institution-operated data availability infrastructure while publishing commitments to Ethereum.

The article describes a specific stack using OP Stack in OP-Succinct Validium mode, Succinct SP1 Hypercube proving, and institution-operated AltDA. This is a vendor-described configuration, not independent proof of a running deployment. It does not justify labelling every Polygon CDK chain confidential or private. The exact deployed chain, CDK version, execution client/fork and current operations must be tied together before Gate B and deployment status can be closed.

**Stage 6 conclusion.** Classify Polygon CDK as a chain framework/enabling toolkit with configuration-dependent private-chain potential, not a single direct private EVM network. No named current private deployment was established from the inspected source.

### 2.4 Avalanche L1 — framework; private visibility is an explicit configuration

Avalanche describes an L1 as a sovereign network with its own membership and validator set. Its documentation says L1s are public by default. The `validatorOnly` setting must be enabled by every validator to create the documented full-private-subnet visibility behavior; its documented effect is to stop validators from exposing chain contents to non-validator nodes through P2P. That setting is not a universal default and must not be assumed for every L1.

Avalanche's compliance documentation separately describes controls for approved deployers, approved transaction wallets, and permissioned validators. These are distinct access-control surfaces; do not infer one from another.

**Repository lifecycle nuance.** The standalone `ava-labs/subnet-evm` repository is archived and its work was moved into AvalancheGo. That does not mean Avalanche's EVM implementation is discontinued. The official AvalancheGo repository is active; its current source tree contains EVM-related code under `graft/`, and the inspected `graft/evm/go.mod` at tag `v1.15.3` identifies an AvalancheGo EVM module and a pinned `libevm` dependency. AvalancheGo v1.15.3 release material includes Subnet-EVM binary artifacts. Record the standalone repository as archived, while recording the integrated EVM implementation as current source. Do not treat the archive banner of the old repository as proof that EVM L1 support ended.

**Stage 6 conclusion.** Avalanche L1 remains a configurable framework, not one private chain product. A specific L1 can only qualify after checking its VM, validator membership, whether all validators set `validatorOnly`, reader access, transaction/deployment permissions, and governance. No named private EVM L1 deployment was independently verified here.

### 2.5 Hyperledger Besu — active EVM client, not a network product

Besu's documentation describes private networks as isolated from Ethereum Mainnet and public testnets, commonly using a distinct chain ID and permissioned proof-of-authority consensus such as QBFT or IBFT 2.0. Besu is an Ethereum execution client used to construct and operate networks; it is not itself a deployed private blockchain.

Besu documentation describes node permissioning and account permissioning. It also warns that local permissioning applies only to the local node and does not force other operators to enforce the same rules on blocks they produce. Therefore, local policy must not be represented as network-wide governance or universal admission control.

The official GitHub repository is `besu-eth/besu`, with an active main branch at the time inspected. The repository README identifies Besu as an Apache-2.0, Mainnet-compatible Ethereum client.

**Stage 6 conclusion.** Classify Besu as `CLIENT_SOFTWARE` / enabling infrastructure. A private network built using Besu may meet the private-EVM definition, but qualification belongs to that concrete network and configuration, not to the client binary alone.

### 2.6 Kaleido — managed platform, EVM support limited to its Besu option

Kaleido's product page advertises managed permissioned networks, member/governance controls and deployment choices across cloud, hybrid and self-hosted environments. It lists Besu, Fabric, Corda and Quorum as supported protocols. Only the Besu path is an EVM-relevant candidate in this research. The platform is not itself one blockchain network, and a customer list does not prove that a named institution operates a private EVM network on Kaleido.

**Stage 6 conclusion.** Classify Kaleido as `MANAGED_PLATFORM`; keep actual customer-network architecture and deployment status unknown until independently evidenced.

### 2.7 Adjacent and historical candidates

- **Oasis Sapphire:** the inspected official documentation describes a confidential EVM-compatible ParaTime, confidential state and end-to-end encryption. It does not establish a private participant-membership boundary. Retain as adjacent confidential execution, not a qualified private EVM chain.
- **TEN Protocol:** Stage 5's official repository lead describes TEE-based confidential EVM execution on an Ethereum L2. Stage 6 did not establish a bounded private network membership model or a complete current deployment state. Retain as adjacent/unresolved, not a qualified private EVM chain.
- **Energy Web Chain (EWC):** the official transition material describes legacy EWC as a public permissioned PoA chain. Restricted block production does not make a public network private.
- **Energy Web X (EWX):** the official transition material describes EWX as a public permissionless NPoS parachain with EVM-compatible execution. It does not meet the current private-boundary criterion.
- **GoQuorum:** official archived documentation says it is no longer actively maintained or supported; historical client only.
- **Polygon Edge:** official repository is archived/read-only; historical framework only.

## 3. Cross-candidate result

| Candidate | Stage 6 evidence result | Current classification |
|---|---|---|
| Rayls Sovereign | Axyl EVM implementation observed; private boundary remains vendor claim; no named private deployment independently verified | Leading direct-product candidate; not yet fully qualified |
| ZKsync Prividium | Private Validium/access architecture documented; VM/runtime per Prividium version not identified | Direct-product candidate; strict EVM gate unresolved |
| Polygon CDK | Multiple materially different privacy profiles documented; specific configuration not tied to a named live chain | Framework; configuration-dependent |
| Avalanche L1 | Membership and `validatorOnly` controls documented; integrated EVM implementation observed in AvalancheGo | Framework; configuration-dependent |
| Hyperledger Besu | Active Ethereum client and private-network capabilities documented | Client software |
| Kaleido | Managed permissioned-network platform with Besu option | Managed platform |
| Oasis Sapphire | Confidential EVM ParaTime documented; private membership not established | Adjacent confidential execution |
| TEN Protocol | TEE-based encrypted EVM L2 source lead; private membership not established | Adjacent / unresolved |
| EWC | Public permissioned chain documented | Does not meet private-boundary criterion |
| EWX | Public permissionless EVM-compatible network documented | Does not meet private-boundary criterion |
| GoQuorum | Archived and unsupported | Historical client |
| Polygon Edge | Archived and read-only | Historical framework |

**No candidate is assigned `NAMED_PRODUCTION_DEPLOYMENT` from this stage's evidence.** Product descriptions, source-code presence, testnet/mainnet chain specs in a binary, commercial availability, and a working local demo are not interchangeable forms of deployment evidence.

## 4. Open questions carried forward

1. For Rayls, what exact production configuration, node admission, P2P peering, gateways, read permissions and operator privileges implement the claimed institution perimeter?
2. Which Axyl network profile and fork schedule correspond to a named independently inspectable Sovereign deployment? What EVM opcodes, precompiles and fork semantics differ from upstream Ethereum?
3. Which runtime/VM and version does a current Prividium instance actually use? What data are held off-chain, which party operates DA/database infrastructure, and what can each role read?
4. Which Polygon CDK private configuration has a named operational instance, what exact EVM execution client/fork is used, and who operates the sequencer and DA?
5. For a concrete Avalanche L1, are all validators configured with `validatorOnly`? What other mechanisms prevent non-members from reading blocks or submitting/deploying transactions?
6. For Kaleido, is there an independently inspectable current customer deployment using Besu, and what is its actual network access model?

## 5. Next actions in the agreed workflow

- Complete the remaining source/release inspection for the shortlisted providers and capture exact versions/commits.
- Build configuration-specific access and visibility tables rather than relying on a broad product label.
- Preserve vendor claims separately from code observations and independent deployment evidence.
- Do not start the Rayls no-Hub/auditor investigation yet; that remains Stage 8 after Stage 7 architecture work.
- Do not run any CLI that can deploy infrastructure, request wallet keys, or submit transactions as part of this read-only source inspection.

## 6. Stage 6 files

- `research/stage6-provider-verification-2026-12-03.md`
- `research/provider-qualification-matrix-stage6-2026-12-03.csv`
- `sources/source-register-stage6-2026-12-03.csv`
- `analysis/claim-ledger-stage6-2026-12-03.csv`

These are additive stage records. Stage 4, Stage 5, and the original discovery matrix are not overwritten.


---

## 7. Dated follow-up — Prividium operating layer and Rayls identifier discrepancy

**Follow-up access date:** 3 December 2026  
**Method:** read-only inspection of current vendor documentation and official source repositories. No containers were launched, no software was built, and no transaction was sent.

### 7.1 Prividium is not only one ZKsync-chain configuration

The current Prividium documentation describes the product as a private blockchain operating layer. It says Prividium Commander applies role-based and argument-aware policies to contract deployment, contract calls, explorers and operational tooling on either the Prividium Ledger **or a supported existing private EVM chain**.

The official `matter-labs/prividium-core` source repository contains an EVM target registry with exactly two supported target types: `zksync-os` and `besu`. Its environment configuration defaults `TARGET_CHAIN_TYPE` to `zksync-os`. The local Prividium reference Compose file also explicitly sets `TARGET_CHAIN_TYPE=zksync-os` and directs the API to a local ZKsync OS sequencer.

This evidence supports a two-mode product description:

1. **Prividium Ledger mode:** a private ledger stack using the ZKsync OS target in the inspected local reference configuration.
2. **Existing private EVM mode:** Prividium Core/Commander operating over a supported existing private EVM backend, with Besu explicitly listed in the Core source.

Do not merge these modes into a single claim that every Prividium deployment creates its own chain. Conversely, do not reduce the full product to a mere RPC proxy: the vendor documentation describes the Prividium Ledger as part of the product.

### 7.2 Besu adapter does not provide the same feature set as ZKsync OS

The Core source maps ZKsync system contracts, L1 settlement, sequencer callbacks and disclosure methods to the `zksync-os` adapter. Those capabilities are set to false for the `besu` adapter. The Core source also checks for incompatible settings and rejects unsupported configuration at startup.

Therefore, the existence of a Besu adapter does not establish feature parity with a Prividium Ledger deployment using ZKsync OS. The exact privacy, selective-disclosure and settlement capabilities must be attributed to the selected target chain and enabled modules.

### 7.3 ZKsync OS compatibility statement

Current ZKsync OS documentation says it is fully EVM equivalent, initially targeting Cancun, while listing Blake2f and KZG point-evaluation precompiles as not yet supported. This is a provider statement in Developer Preview documentation, not an independent conformance test. The local Prividium Compose stack is also explicitly a local development environment and is not deployment evidence for a named production customer.

Older generic EraVM/EVM-interpreter material must not be used to infer the VM in a specific Prividium deployment. The current local reference uses ZKsync OS; for any production Prividium instance, record the configured target chain and exact runtime/image separately.

### 7.4 Rayls chain identifier discrepancy — unresolved

The current Rayls Sovereign architecture page lists:
- Mainnet: `487`
- Testnet: `2017`

The inspected Axyl source at commit `580419b6394b083f55bbd32c1ae2396c4a459d65` maps:
- Mainnet: `72957`
- Testnet: `7295799`
- Devnet: `503`
- Local: `487`

The Axyl source includes code and unit-test assertions for its mapping. These sources conflict. The finding is recorded as `SOURCE_DISCREPANCY`, not resolved as a documentation mistake or a network migration. No live RPC `eth_chainId` request was made as part of this follow-up.

**Resolution required:** map the architecture page to a dated product release, the exact Axyl node version and the matching RPC endpoint; then compare the RPC-returned chain ID with the source mapping for that node version. Until then, do not publish either table as the definitive current production mapping.

### 7.5 Stage 6 impact

- **Rayls Sovereign:** EVM implementation evidence is strengthened by the current architecture document's Reth and Homestead-through-Prague description, and by inspected Reth/revm source. The chain identifier discrepancy is now an explicit open issue.
- **ZKsync Prividium:** Gate B now has source evidence for its supported `zksync-os` and `besu` adapters; the local reference profile selects `zksync-os`. Runtime/version mapping for a named production deployment remains unknown. Classify the offer as a private-chain stack plus an operating/control layer, not as one invariant VM configuration.
- **Deployment status:** no named customer production deployment has been independently verified in this follow-up.
