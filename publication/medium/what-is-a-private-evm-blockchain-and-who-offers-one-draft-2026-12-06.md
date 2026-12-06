# What is a private EVM blockchain, and who offers one?

A private EVM blockchain is a distinct distributed ledger that executes EVM-compatible smart-contract bytecode while restricting network membership to an identified organization or bounded participant group. In the evidence reviewed here, **Rayls Sovereign** and **ZKsync Prividium** are the two leading direct product/stack candidates; **Polygon CDK** and **Avalanche L1** are configurable frameworks, while **Cosmos EVM**, **Kotal**, **Besu** and **Kaleido** are an EVM framework, deployment tooling, an execution client and a managed platform, respectively.

That distinction matters because "private", "permissioned", "EVM-compatible" and "confidential" are often used as though they describe the same feature. They do not.

For this comparison, a candidate must pass three tests. It must provide a distinct blockchain ledger, execute EVM bytecode through an identifiable runtime, and restrict network participation to a bounded group rather than opening participation to the public. This is an operational research definition, not a quoted ISO standard. The full term-level wording of ISO 22739:2024 was not available in the evidence reviewed.

[Ethereum's own explanation](https://ethereum.org/developers/docs/networks/) describes a private network as reserved or isolated from public networks, while noting that "private" does not mean protected or secure. [NIST's blockchain overview](https://csrc.nist.gov/pubs/ir/8202/final) also separates who may publish blocks from who may read the ledger or submit transactions. A public chain with a permissioned validator set is therefore not automatically a private chain. A controlled bridge or relayer to a public network does not by itself make the private ledger's membership public, but the gateway and the data it reveals still need to be assessed.

## What should count as private?

There are several independent questions behind the word.

- **Network membership:** who may join, peer with the network or operate a validator?
- **Read access:** who can inspect blocks, account state, transaction data and APIs?
- **Transaction submission:** who may send a transaction?
- **Contract permissions:** who may deploy a contract or call a particular function?
- **EVM execution:** which EVM runtime, fork, opcodes and precompiles does the chain actually support?
- **Confidentiality:** which fields are visible to public users, members, validators, operators, counterparties and auditors?

Restricting one action does not answer the others. An address allowlist may control who can call a contract without making the ledger private. A private network may also expose transaction data to every admitted member or to its operator. Privacy of network membership is not the same as confidentiality of transaction contents.

## The direct product candidates

In the sources reviewed for this research, two offers stand out as direct private-chain product or stack candidates: **Rayls Sovereign** and **ZKsync Prividium**. They approach the problem differently, and the evidence has different limits for each.

### Rayls Sovereign: one institutional ledger, with a separate shared network layer

Rayls describes [**Rayls Sovereign**](https://docs.rayls.com/docs/a-warm-introduction-rayls-sovereign) as an EVM-compatible chain operated by a single institution and installed inside that institution's own environment. Its [current architecture documentation](https://docs.rayls.com/docs/rayls-high-level-architecture) identifies Axyl as the ledger's consensus layer and Reth as its execution layer. Rayls says the move from Geth and Clique to Reth and Axyl took place in July 2026.

It is important not to collapse the different parts of Rayls into one chain. **Rayls Sovereign** is the institution-operated ledger. The [**Rayls Private Network**](https://docs.rayls.com/docs/operating-a-rayls-private-network) connects multiple institutions' Sovereign ledgers through a shared Hub, while the [**Rayls Public Chain**](https://docs.rayls.com/docs/rayls-high-level-architecture) is a separate permissionless EVM network. **Enygma** is [Rayls' privacy protocol](https://docs.rayls.com/docs/rayls-high-level-architecture) with two editions: Enygma Sovereign for institutional Private Networks, and [**Enygma Public**](https://docs.rayls.com/docs/enygma-public), which is currently a testnet pilot on the Public Chain, not a separate blockchain product.

The privacy boundary also has an important operator dimension. Rayls' [current Private Network documentation](https://docs.rayls.com/docs/operating-a-rayls-private-network) says the operator's governance services hold the operator view secret. When a participant joins, its view private key is encrypted to the operator. The governance listener can then decrypt traffic that crosses the Hub, including Enygma transfers, delivery-versus-payment terms and arbitrary inter-chain messages. Activity that stays inside one Sovereign ledger does not cross the Hub and is outside this documented audit path.

The [Auditor Explorer](https://docs.rayls.com/docs/private-network-auditor-explorer) is not the component doing the decryption. It reads data that the governance listener has already decrypted. The current documentation says the Explorer itself has no login or roles. Anyone who can reach the Explorer, or the governance API behind it, can see the full decrypted cross-chain view. The operator must protect both services through the access controls in its deployment. The operator can read the cross-chain activity, but the view capability does not grant the institution's spending key or the ability to spend its funds.

That is a more precise way to describe Rayls' model than saying the data is simply "invisible" to everyone outside the sender and recipient. It also leaves a deployment question open: this research did not inspect a named customer's key custody, process isolation, network ACLs or API authentication configuration.

### ZKsync Prividium: a permissioned Validium stack

[**ZKsync Prividium**](https://docs.zksync.io/zk-stack/prividium/architecture) is described as a private instance of the ZKsync Chain, with its own sequencer and prover. Its architecture uses a Validium design: transaction data and state are stored off-chain, while state roots and zero-knowledge proofs are submitted to Ethereum. A Proxy RPC layer acts as the access-control entry point, applying identity and permission rules before requests reach the sequencer.

That makes Prividium a direct private-chain stack candidate, but its exact EVM execution target matters. Pinned Prividium Core source declares both zksync-os and besu target types, with different capability maps. [Current ZKsync documentation](https://docs.zksync.io/zksync-network/zksync-os/faqs) describes ZKsync OS as EVM-equivalent, initially targeting Cancun, while noting specific precompile limitations. Separate documentation for the EraVM EVM interpreter lists unsupported opcodes and gas differences and explicitly says that interpreter is not 100% EVM-compatible.

Those statements should not be mixed together. The reviewed source does not establish which execution target and version a named Prividium customer instance uses. It is safer to describe Prividium as an EVM-capable private stack whose exact target and runtime must be checked per deployment, rather than claim every Prividium instance has identical EVM equivalence.

## Frameworks that can support private configurations

Some providers offer the components or frameworks from which an institution can build a private EVM network. That is useful, but it is a different category from a direct private-chain product.

### Polygon CDK

Polygon announced an institution-private Validium configuration for [**Polygon CDK**](https://polygon.technology/blog/build-a-private-blockchain-for-your-institution-with-privacy-upgrade-to-polygon-cdk) in May 2026. The announced design uses an institution-operated data-availability environment and sends commitments and proofs to Ethereum, rather than publishing raw transaction data to a public network.

The implementation boundary still matters. The [OP Succinct documentation](https://succinctlabs.github.io/op-succinct/validity/experimental/altda.html) reviewed for this article labels its generic AltDA feature as under active development and says the AltDA server is operated separately from the proving repository. The inspected release supports Keccak256 commitments but not the generic commitment type. The sources reviewed do not establish the exact maintained release and named production deployment corresponding to Polygon's announced private configuration.

The accurate classification is therefore a chain-building framework with an announced private Validium profile, not a claim that every Polygon CDK chain is private.

### Avalanche L1

[**Avalanche L1**](https://build.avax.network/docs/nodes/chain-configs/avalanche-l1s/avalanche-l1-configs) is a sovereign network framework whose individual chains define their own membership and operating rules. Privacy is not automatic. Avalanche's configuration documentation says subnets are public by default and that validatorOnly defaults to false. The setting is node-specific, and every validator must enable it for the documented full-private P2P visibility behavior. The allowedNodes option can also permit specified non-validator nodes to sync.

Transaction submission and contract deployment are separate controls again. Avalanche documents a Transaction AllowList and a Contract Deployer AllowList as distinct precompiles. Neither should be confused with validator visibility. To qualify a particular Avalanche L1 as a private EVM chain, the selected EVM runtime, every validator's configuration, allowed peers, transaction rules, deployer rules and RPC/read surfaces need to be checked for that chain.

## Other names that belong in the comparison, but in different categories

[**Cosmos EVM**](https://github.com/cosmos/evm) adds EVM execution to Cosmos SDK chains. Its documented permissioned-EVM feature can allow or deny individual addresses for contract calls and contract creation. That is contract-level permissioning, not proof of private validator membership or private ledger visibility. It is an EVM framework, not a direct private-chain product.

[**Kotal Operator**](https://github.com/kotalco/kotal) is Kubernetes-based Ethereum deployment tooling. Its documentation describes deploying private and public Ethereum networks, but the tool is not itself a managed blockchain. The reviewed Ethereum custom-resource API is labelled alpha and v1alpha1; current maintenance and production-support status remain unknown.

[**Hyperledger Besu**](https://docs.besu-eth.org/private-networks/concepts/permissioning) is an Ethereum execution client that can be used to build a private network. Besu's own permissioning documentation warns that local rules affect the node controlled by that operator and are not automatically enforced by every other participant. A private Besu network therefore depends on coordinated configuration, consensus, governance and node admission across the operators.

[**Kaleido**](https://www.kaleido.io/product/permissioned-chains) is a managed blockchain platform that lists Besu among its supported protocols. It can help provision and operate permissioned networks, but it is a platform rather than one specific EVM ledger.

Some adjacent technologies should not be counted as direct private-EVM offers under the criteria used here. The inspected [CloudWalk Stratus README](https://github.com/cloudwalk/stratus/blob/bae42d486176fdff3046e48de1dab2eef2da1045/README.md) describes an EVM-compatible ledger but says the project is not aiming to be a blockchain. [Hyperledger Indy-Besu's README](https://github.com/hyperledger-indy/indy-besu/blob/543ec573921a236e8e9e8a6e850dd650c19b0522/README.md) describes a public permissioned EVM-compatible network. The [ev-reth integration](https://github.com/evstack/ev-reth/blob/155538ed6c2e7af937cd1054755ac7976c6e0a2b/README.md)'s contract-deployment allowlist does not establish a bounded network-membership boundary.

## One first-hand check, and what it does not prove

A read-only check performed from my Codespaces terminal on 3 December 2026 called eth_chainId, web3_clientVersion and eth_blockNumber on Rayls Public Mainnet and Public Testnet. The returned chain IDs were 72,957 for Public Mainnet and 7,295,799 for Public Testnet. These values matched the corresponding Mainnet and Testnet entries in the inspected Axyl network-profile source.

That check is useful for one specific reason: it distinguishes the public-chain endpoints from the institution-operated Sovereign ledger. It did **not** verify a private Sovereign node, its runtime chain ID, its network membership or its confidentiality controls. The exact UTC execution time and raw request bodies were not preserved, and no block hash was requested. The observation should not be stretched beyond that scope.

## So, who offers a private EVM blockchain?

The answer depends on what "offers" means. **Rayls Sovereign** and **ZKsync Prividium** are the two leading direct private-chain product/stack candidates in the evidence reviewed here. **Polygon CDK** and **Avalanche L1** are frameworks that can support private configurations. **Cosmos EVM** is an EVM framework; **Kotal** is deployment tooling; **Besu** is an execution client; and **Kaleido** is a managed platform with a Besu option.

This is a bounded evidence-based comparison, not an exhaustive market census. The research did not independently audit a named customer production deployment for these candidates. The practical questions remain the same for any institution evaluating them: who is allowed onto the network, who can read its data, which runtime actually executes the contracts, and which operator or auditor can see beyond the institution's own ledger?

A network can be private without every transaction being confidential. The architecture and the operator's access boundary are what determine the difference.

## Selected sources

- [Ethereum — Networks](https://ethereum.org/developers/docs/networks/) and [Ethereum Virtual Machine](https://ethereum.org/developers/docs/evm/)
- [NISTIR 8202 — Blockchain Technology Overview](https://csrc.nist.gov/pubs/ir/8202/final)
- [Rayls' three-layer architecture](https://docs.rayls.com/docs/rayls-high-level-architecture), [Rayls Sovereign](https://docs.rayls.com/docs/a-warm-introduction-rayls-sovereign), [Operating a Private Network](https://docs.rayls.com/docs/operating-a-rayls-private-network), [Auditor Explorer](https://docs.rayls.com/docs/private-network-auditor-explorer), and [Enygma Public](https://docs.rayls.com/docs/enygma-public)
- [ZKsync Prividium architecture](https://docs.zksync.io/zk-stack/prividium/architecture), [Proxy RPC](https://docs.zksync.io/zk-stack/prividium/proxy), [Prividium Core target-chain source at pinned commit](https://github.com/matter-labs/prividium-core/blob/657c40ca4ad5ec57e3e19eb1d02027d7448681c7/apps/permissions-api/src/utils/target-chain.ts), [ZKsync OS FAQ](https://docs.zksync.io/zksync-network/zksync-os/faqs), and [EraVM EVM interpreter limitations](https://docs.zksync.io/zksync-protocol/era-vm/evm-interpreter/faq)
- [Polygon CDK privacy announcement](https://polygon.technology/blog/build-a-private-blockchain-for-your-institution-with-privacy-upgrade-to-polygon-cdk) and [OP Succinct AltDA documentation](https://succinctlabs.github.io/op-succinct/validity/experimental/altda.html)
- [Avalanche L1 configuration](https://build.avax.network/docs/nodes/chain-configs/avalanche-l1s/avalanche-l1-configs) and [permissioning precompiles](https://build.avax.network/academy/avalanche-l1/access-restriction/02-genesis-activation/01-permissioning-precompiles)
- [Cosmos EVM](https://github.com/cosmos/evm), [Besu permissioning](https://docs.besu-eth.org/private-networks/concepts/permissioning), [Kaleido Permissioned Chains](https://www.kaleido.io/product/permissioned-chains), and [Kotal README at pinned commit](https://github.com/kotalco/kotal/blob/74f7bc5a94b58b31fc9c6776f599f76ea433dfeb/README.md)
- Adjacent-project references: [CloudWalk Stratus](https://github.com/cloudwalk/stratus/blob/bae42d486176fdff3046e48de1dab2eef2da1045/README.md), [Hyperledger Indy-Besu](https://github.com/hyperledger-indy/indy-besu/blob/543ec573921a236e8e9e8a6e850dd650c19b0522/README.md), and [ev-reth](https://github.com/evstack/ev-reth/blob/155538ed6c2e7af937cd1054755ac7976c6e0a2b/README.md)
