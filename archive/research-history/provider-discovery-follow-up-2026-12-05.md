# Week 1 Supplemental Provider Discovery — 5 December 2026

**Project:** Rayls Deep Answer — Week 1  
**Research question:** What is a private EVM blockchain, and who offers one?  
**Target branch:** `stage7-correction-integration-2026-12-04`  
**Status:** Supplemental discovery and source review. This document extends the existing Stage 4–7 evidence; it does not replace the provider synthesis, the earlier screening records, or the Stage 7 correction pack.

## 1. Purpose and scope

This follow-up tests whether the initial provider map missed relevant EVM frameworks, deployment tools, or adjacent systems. The goal is to improve classification, not to inflate the number of direct private-EVM providers.

The existing operational qualification criteria remain unchanged:

1. A distinct blockchain ledger with blocks, nodes, and a validation or block-production process.
2. Actual execution of EVM-compatible smart-contract bytecode.
3. A bounded participation boundary that reserves the network for an organization or group, rather than merely restricting one action on a public chain.

A framework, client, deployment operator, managed platform, EVM ledger, and private chain are different offer types. Contract-call or contract-deployment allowlists do not by themselves establish private network membership.

## 2. Discovery method and limitations

A Bash/Python script queried the GitHub REST **repository search API** using these README-focused queries:

- `"private EVM" in:readme`
- `"permissioned EVM" in:readme`
- `"private Ethereum network" in:readme`
- `"enterprise blockchain" "Besu" in:readme`
- `"EVM-compatible" "permissioned" in:readme`

The API reported query totals of 140, 157, 726, 108, and 1,879 respectively. The script requested only the first ten results per query, sorted by stars descending, and deduplicated the returned repositories. It printed 48 unique repositories across those selected result slices.

**These totals are search-engine match counts, not reviewed provider counts.** Only five candidate repositories from the output were selected for direct README inspection. The search was a lead-generation exercise; it was not exhaustive, and noisy matches were present. No conclusion about the absence of other providers can be drawn from it.

For reproducibility, all inspected source references below are pinned to the commit reviewed. Source review is not a deployment test.

## 3. Findings

### 3.1 Cosmos EVM

**Classification:** EVM framework/library for Cosmos SDK chains.  
**Core private-EVM candidate:** No, not on the evidence reviewed.

The official `cosmos/evm` README describes Cosmos EVM as a plug-and-play solution that adds EVM compatibility and customizability to an existing Cosmos SDK chain or a chain being developed. It identifies Solidity smart-contract execution, Ethereum JSON-RPC, EVM-wallet tooling compatibility, and extensions that expose Cosmos SDK functionality to Solidity contracts.

The README's “Permissioned EVM” option supports blacklisting or whitelisting individual addresses for calling and/or creating smart contracts on the network. That is an address/action-level EVM control. It does **not** prove that the underlying chain has a private participant boundary, a restricted validator-membership model, or restricted block visibility.

The same README says the repository is making v0.x releases while code is audited and tested, and that a v1 stable status is planned only after audit, stability features, and benchmarking. Do not describe the inspected state as a stable v1 release or as a turnkey private-chain product.

**Assessment:** Add Cosmos EVM to the framework map. Do not add it to the direct private product/stack candidates.

Source: [Cosmos EVM README at commit `4a83f2780b230098aca4e2cdf493ba97c132bb18`](https://github.com/cosmos/evm/blob/4a83f2780b230098aca4e2cdf493ba97c132bb18/README.md).

### 3.2 Kotal Operator

**Classification:** Kubernetes-based Ethereum deployment tooling.  
**Core private-EVM candidate:** No, not as a managed product or a single chain.

The Kotal README describes the project as a cloud-agnostic blockchain deployer and explicitly lists deployment of private Ethereum networks. Its Ethereum custom-resource table labels the API group `ethereum.kotal.io/v1alpha1` and marks it `alpha`. The README lists Hyperledger Besu, Geth, and Nethermind as Ethereum clients supported by Kotal.

The inspected Ethereum controller defaults an omitted network value to `private`. The Ethereum Node custom-resource schema exposes custom genesis configuration, including an IBFT2 consensus configuration. Those source observations support classifying Kotal as tooling that can help deploy private Ethereum networks.

They do not establish a managed customer-facing blockchain service, a specific named customer network, or that every listed Ethereum client can be combined with every private-network consensus configuration. The repo's listed alpha API status is material. The most recent commit returned by the reviewed GitHub commit search was dated **4 May 2024**; this is a search observation, not proof of the project's current maintenance state. Current maintenance, release compatibility, security support, and production readiness remain **UNKNOWN**.

**Assessment:** Add Kotal to a distinct deployment-tooling category. Do not count it as an additional direct private-EVM product provider.

Sources:
- [Kotal README at commit `74f7bc5a94b58b31fc9c6776f599f76ea433dfeb`](https://github.com/kotalco/kotal/blob/74f7bc5a94b58b31fc9c6776f599f76ea433dfeb/README.md).
- [Ethereum node controller at the same commit](https://github.com/kotalco/kotal/blob/74f7bc5a94b58b31fc9c6776f599f76ea433dfeb/controllers/ethereum/node_controller.go).
- [Ethereum Node CRD at the same commit](https://github.com/kotalco/kotal/blob/74f7bc5a94b58b31fc9c6776f599f76ea433dfeb/config/crd/bases/ethereum.kotal.io_nodes.yaml).

### 3.3 CloudWalk Stratus

**Classification:** EVM-compatible ledger and JSON-RPC server; not a blockchain under the project's own description.  
**Core private-EVM candidate:** No.

The Stratus README calls it an EVM-compatible ledger and JSON-RPC server. It then explicitly says the project is not aiming to be a blockchain, explaining this as “no decentralization.” Its use of the phrase “private evm-compatible ledger solution” must not override that explicit distinction.

Under this research's first qualification test (distinct blockchain ledger with nodes and validation/block production), Stratus is not counted as a private EVM blockchain offer. It may be relevant as an internal EVM-compatible ledger architecture, but that is a different category.

Source: [Stratus README at commit `bae42d486176fdff3046e48de1dab2eef2da1045`](https://github.com/cloudwalk/stratus/blob/bae42d486176fdff3046e48de1dab2eef2da1045/README.md).

### 3.4 Hyperledger Indy-Besu

**Classification:** Public permissioned EVM-compatible ledger design.  
**Core private-EVM candidate:** No, based on the explicit public-permissioned description.

The Indy-Besu README states that its distributed-ledger requirement is a **Public Permissioned Blockchain**, with control over validator nodes and user permissions, and separately requires EVM compatibility.

This makes it relevant to public-permissioned EVM architecture and identity/credential infrastructure. However, permissioned validators do not automatically make a network private. The project itself labels the intended architecture public permissioned, so it is not included in the private-network core comparison.

Source: [Indy-Besu README at commit `543ec573921a236e8e9e8a6e850dd650c19b0522`](https://github.com/hyperledger-indy/indy-besu/blob/543ec573921a236e8e9e8a6e850dd650c19b0522/README.md).

### 3.5 ev-reth

**Classification:** Specialized Reth/Evolve integration and EVM client component.  
**Core private-EVM candidate:** Not established.

The ev-reth README describes a specialized integration layer that enables Reth to work with Evolve. It documents a custom payload builder, modified Engine API validation, custom consensus behavior, and EVM execution features.

The README also describes a “permissioned chain” deployment allowlist for top-level contract creation. The allowlist governs which addresses may submit top-level contract-creation transactions. It does not establish who may join the network, operate validators, or read blocks.

**Assessment:** Classify ev-reth as a custom EVM client/integration component. Do not infer a private network from a contract deployment allowlist.

Source: [ev-reth README at commit `155538ed6c2e7af937cd1054755ac7976c6e0a2b`](https://github.com/evstack/ev-reth/blob/155538ed6c2e7af937cd1054755ac7976c6e0a2b/README.md).

## 4. Updated provider and technology map

| Category | Candidate | Treatment in the Week 1 answer |
|---|---|---|
| Direct private-chain product/stack candidates | Rayls Sovereign; ZKsync Prividium Ledger | Keep as the leading direct product/stack candidates in the reviewed evidence set; no named production deployment independently verified |
| Chain-building frameworks | Polygon CDK; Avalanche L1 | Keep, clearly mark privacy as architecture/configuration-dependent |
| EVM framework for Cosmos SDK chains | Cosmos EVM | Add as a framework; contract-level allow/deny is not private membership |
| Private Ethereum deployment tooling | Kotal Operator | Add as tooling; alpha API and current maintenance/support status UNKNOWN |
| EVM client software | Hyperledger Besu | Keep as client software, not a chain product |
| Managed blockchain platform | Kaleido | Keep as a platform, not one chain |
| Adjacent / excluded | CloudWalk Stratus; Indy-Besu; ev-reth; Oasis Sapphire; TEN Protocol; Energy Web Chain / Energy Web X; historical GoQuorum and Polygon Edge | Explain the reason for exclusion; do not count as direct private-EVM products |

This taxonomy extends the existing synthesis without changing its core answer: the direct product/stack candidates remain Rayls Sovereign and ZKsync Prividium Ledger in the reviewed evidence set.

## 5. Evidence IDs and source provenance

The supplemental source register is `sources/source-register-provider-discovery-2026-12-05.csv`. It records the pinned repositories, commit identifiers, blob identifiers, exact source locations, evidence status, and limitations.

New evidence IDs:

- **W1D-001:** GitHub repository-search discovery method and bounded result subset.
- **W1D-002:** Cosmos EVM adds EVM execution to Cosmos SDK chains; README documents address-level allow/deny rules; stable v1 not yet established at the inspected revision.
- **W1D-003:** Kotal documents private Ethereum deployment; alpha Ethereum API and private-network defaults/genesis controls observed in source.
- **W1D-004:** CloudWalk Stratus explicitly says it is not aiming to be a blockchain.
- **W1D-005:** Indy-Besu explicitly describes a public permissioned EVM-compatible blockchain.
- **W1D-006:** ev-reth is a specialized Reth/Evolve integration; contract-deployment allowlisting does not prove private network membership.

Evidence status is **OBSERVED** for the inspected README/source text. The classification of each system is an **INFERENCE** applying the project's operational screening criteria to those observations. No runtime deployment tests were performed for these five repositories.

## 6. Publication guardrails

- Do not state that GitHub search discovered all private-EVM providers.
- Do not promote Cosmos EVM or Kotal to direct private-chain products.
- Do not imply Cosmos EVM's contract-address controls restrict validator membership or all ledger visibility.
- Do not imply Kotal is a currently maintained, production-supported managed service; current status remains UNKNOWN.
- Do not call Stratus a blockchain when its README explicitly disclaims that design goal.
- Do not call Indy-Besu a private network when its README says public permissioned.
- Do not infer network privacy from ev-reth's contract-deployment allowlist.
- Preserve the distinction between product/stack, framework, deployment tooling, client, managed platform, and adjacent technology.
- Keep this repository as the evidence/research log. The Medium article is a separate reader-facing narrative using only the evidence needed to answer the exact Week 1 question.

## 7. What this follow-up changes

This follow-up broadens the ecosystem map and improves the accuracy of the provider taxonomy. It does **not** change the leading direct product/stack answer, does not establish a new named production deployment, and does not close Stage 7 or authorize Stage 8.
