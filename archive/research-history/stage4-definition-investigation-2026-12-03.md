# Stage 4 — Definition and Taxonomy Investigation

**Investigation date:** 3 December 2026  
**Timezone:** Asia/Jakarta (UTC+7)  
**Project question:** What is a private EVM blockchain, and who offers one?  
**Status:** Operational working definition v0.1 established for provider screening. ISO 22739:2024 term-level comparison remains unresolved.  
**Scope:** Standards metadata, NISTIR 8202, and current Ethereum documentation. This is not yet a provider qualification result.

## 1. Executive result

The inspected primary sources support treating the following as separate questions:

1. **Network privacy / isolation:** Is the network reserved for a bounded group, and are its participating nodes separated from public Ethereum networks?
2. **Permissioning:** Who is authorized to maintain the ledger or publish blocks? Who may read, submit transactions, deploy contracts, administer the network, or operate nodes?
3. **EVM execution:** Does the network execute EVM bytecode according to a documented EVM implementation/specification?
4. **Transaction confidentiality:** Which transaction fields or state are visible to the public, network members, operators, validators, counterparties, and auditors?

The evidence does not support collapsing these into one label. Ethereum's documentation describes a private network as one whose nodes are not connected to public networks and expressly says that “private” means reserved or isolated, not protected or secure. NISTIR 8202 explains that permissioned networks authorize block publishers while separately allowing different read-access and transaction-submission policies. Ethereum also identifies Sepolia as a public testnet with a permissioned validator set.

## 2. Sources inspected

### S4-ISO-2024 — ISO 22739:2024 catalogue record

Official catalogue page: https://www.iso.org/standard/82208.html

Observed metadata:
- ISO 22739:2024, *Blockchain and distributed ledger technologies — Vocabulary*.
- Edition 2, published 4 January 2024.
- The catalogue lists ISO 22739:2020 as withdrawn and ISO 22739:2024 as the published edition.
- The inspected public catalogue view provides bibliographic metadata and an abstract, not the complete definitions needed to compare terminology.

**Evidence status:** VERIFIED for edition/publication/lifecycle metadata. UNKNOWN for the exact current wording of individual entries and for whether the 2024 text changed the 2020 definitions relied on by Stage 1.

### S4-ISO-AWI-2026 — ISO/AWI 22739, edition 3

Official catalogue page: https://www.iso.org/standard/93163.html

Observed metadata:
- Edition 3 is an approved work item and is listed as under development.
- The record states that it will replace ISO 22739:2024.
- The displayed stage is 20.00, within the preparatory stage.

**Evidence status:** VERIFIED for the catalogue's work-item status at access. Do not describe the third edition as a published standard.

### S4-NIST-8202 — NISTIR 8202

Official publication page: https://csrc.nist.gov/pubs/ir/8202/final  
Official PDF: https://nvlpubs.nist.gov/nistpubs/ir/2018/NIST.IR.8202.pdf  
DOI: https://doi.org/10.6028/NIST.IR.8202

Publication date: 3 October 2018. Inspected section 2, “Blockchain Categorization,” printed pages 5–6 (PDF pages 16–17 in the rendered file).

Relevant source propositions:
- NIST categorizes networks by permission model: who is authorized to maintain the blockchain / publish blocks.
- In a permissioned network, block publishers must be authorized by an authority, which may be centralized or decentralized.
- NIST explicitly states that a permissioned network may allow anyone to read it or restrict reading to authorized individuals.
- It separately states that anyone may submit transactions or that submission may be limited to authorized individuals.
- NIST describes selective disclosure in some permissioned networks: a transaction may be recorded while its contents are accessible only to involved parties.

**Evidence status:** VERIFIED as an accurate account of the inspected NISTIR 8202 text. NISTIR 8202 is a 2018 high-level overview, not a current EVM-specific standard and not a formal definition of “private EVM blockchain.”

### S4-ETH-NETWORKS — Ethereum networks documentation

Official page: https://ethereum.org/developers/docs/networks/

Relevant inspected text:
- Ethereum calls a network private when its nodes are not connected to a public network such as Mainnet or a testnet.
- The page clarifies that private means reserved or isolated, rather than protected or secure.
- It describes consortium networks as having consensus controlled by a predefined set of trusted nodes.
- It identifies Sepolia as a public testnet using a permissioned validator set controlled by client and testing teams.

**Evidence status:** VERIFIED as an account of the current page at access. Treat this as Ethereum's own usage of “private network,” not as a universal standard for every vendor's product vocabulary.

### S4-ETH-EVM — Ethereum Virtual Machine documentation

Official page: https://ethereum.org/developers/docs/evm/

Relevant inspected text:
- EVM executes smart-contract code / bytecode.
- Ethereum is described as a distributed state machine, and the EVM defines how state changes from block to block.
- The page expresses the state transition as Y(S, T) = S'.
- It states that EVM implementations must adhere to the specification described in the Ethereum Yellowpaper.

**Evidence status:** VERIFIED as an account of the current Ethereum documentation at access. This supports an operational EVM-execution test; it does not make every chain claiming “EVM-compatible” fully equivalent in all forks, opcodes, or precompiles.

## 3. Operational working definition v0.1

For this research, a **private EVM blockchain** is:

> A distinct blockchain network that executes EVM-compatible smart-contract bytecode and is reserved for use by an identified, bounded organization or participant group rather than being open to general public participation.

This label must be supported by separate evidence for:
- the existence of a distinct distributed ledger/network and its block-production or consensus process;
- EVM execution, not merely Ethereum-style RPC endpoints or Solidity tooling;
- the membership, network-isolation, or admission boundary that makes the network private;
- the roles and permissions for validators/block publishers, readers, transaction submitters, deployers, operators, and administrators.

The label **does not, by itself, claim**:
- that transactions are confidential from other members;
- that the operator, validator, or auditor cannot see transaction data;
- that the system is secure merely because it is private;
- that the network has no gateway, bridge, or other controlled interconnection to a public chain;
- that a documented product has a live production deployment.

The “bounded group / reserved use” element is a project-level screening rule informed by Ethereum's reserved/isolated explanation and the consortium context in NIST/Ethereum. It is not represented as a verbatim ISO 22739:2024 definition.

**Status:** WORKING DEFINITION v0.1 — adopted for Stage 5 candidate screening. Change only through a dated evidence-backed addendum.

## 4. Taxonomy and independent dimensions

For every candidate, record the following as independent fields:

| Dimension | Question | Evidence needed |
|---|---|---|
| Network audience / privacy | Is participation reserved to an identified group, or open to the public? | Architecture, membership rules, node connectivity, admission requirements |
| Block production / validation permission | Who can maintain the ledger or publish blocks? | Validator configuration, consensus rules, allowlists, governance |
| Read access | Who can read blocks, transactions, state, and historical records? | RPC/API access model, data distribution, access controls |
| Transaction submission | Who may submit transactions? | Admission policy, transaction gateway, account or identity authorization |
| Contract deployment / invocation | Who may deploy contracts or call functions? | Contract-level or role-level controls |
| EVM execution | Does an EVM implementation execute the contract bytecode? | Engine/implementation documentation, source code, reproducible execution evidence |
| Transaction confidentiality | Which fields and state are visible to each actor? | Cryptographic design, data availability model, node/member visibility, authorized-view/auditor model |
| Offer type | Is this a chain product, client, framework, managed platform, protocol, or execution environment? | Provider's product documentation and architecture |
| Availability | Docs only, prototype, testnet, pilot, mainnet, production, archived, or discontinued? | Release records, live network evidence, named deployment evidence |

A public network with permissioned validators must not be classified as private solely because its validator set is restricted. A permissioned network must not be assumed to hide reads or transactions: NIST explicitly treats read and transaction-submission rights as separable policies.

## 5. EVM evidence standard for candidate screening

Evidence strength should be recorded rather than inferred from branding:

**Strong evidence**
- Official technical documentation identifies the EVM execution engine or implementation and explains the supported execution model.
- An official repository identifies and configures an EVM execution engine; record exact revision and relevant source paths.
- A reproducible test demonstrates deployment and execution of EVM bytecode on the candidate network, with network and software versions recorded.

**Supporting but insufficient on its own**
- Solidity support, Hardhat/Remix support, MetaMask compatibility, Ethereum JSON-RPC methods, or a chain ID.
- A provider statement saying only “EVM compatible” without technical explanation.
- A bridge to Ethereum or an Ethereum-facing API.

Record deviations from Ethereum fork support, opcode behavior, precompiles, gas rules, and state semantics when the evidence reveals them. “EVM-compatible” may be partial or version-specific.

## 6. Provider-type boundary for Stage 5

Do not merge these offer types:
1. Direct private EVM blockchain product / network offer.
2. Client or execution software that can be used to run a private network.
3. Framework / SDK / chain-building toolkit.
4. Managed blockchain / BaaS platform.
5. Public chain with an application-level privacy protocol.
6. Confidential execution environment without its own blockchain ledger.
7. Privacy protocol / application that does not create a distinct chain.

A client or framework may be technically capable of enabling a private EVM network without itself being a turnkey private blockchain product. Product availability and named production deployment are separate fields.

## 7. Known gaps and unresolved points

| ID | Unresolved point | Current status | What would resolve it |
|---|---|---|---|
| S4-U1 | Did ISO 22739:2024 change the 2020 definitions of private DLT and permissioned DLT? | UNKNOWN | Inspect the authorized full 2024 text or an authorized standards excerpt and compare exact entries |
| S4-U2 | Does ISO 22739:2024 contain the exact term “private EVM blockchain”? | UNKNOWN | Inspect the full authorized standard text; do not infer from its catalogue abstract |
| S4-U3 | What specific EVM execution/fork level should count as sufficient compatibility for each candidate? | OPEN | Define a minimum execution test and record fork/opcode/precompile deviations |
| S4-U4 | How should a private ledger with controlled public-chain gateways be classified? | OPEN | Inspect each architecture and keep consensus membership separate from bridge/gateway connectivity |
| S4-U5 | Whether each candidate's privacy is only network isolation or also transaction confidentiality | OPEN | Candidate-specific docs, source code, node/data-flow inspection, and controlled read-only checks where possible |

The Stage 1 report's ISO 22739:2020 definitions came through a secondary glossary. Since the official ISO catalogue now lists 2020 as withdrawn and 2024 as published, do not silently reuse the 2020 wording as if it were verified against the current edition.

## 8. Stage 4 decision and next step

The working definition v0.1 and screening dimensions above are sufficiently explicit to begin Stage 5, provided they are treated as operational criteria rather than formal ISO definitions.

Stage 4 is therefore **COMPLETE WITH OPEN STANDARD-TEXT LIMITATION** for the purpose of starting the provider matrix. The ISO 2024 wording question remains UNKNOWN and must remain visible in the evidence ledger. No provider has been qualified by this stage.

**Next:** Stage 5 — create the Provider Qualification Matrix using the dimensions in section 4. Stage 6 will fill it through fresh official-documentation and source-code checks.

## 9. Research references

- ISO 22739:2024 catalogue: https://www.iso.org/standard/82208.html
- ISO/AWI 22739 catalogue: https://www.iso.org/standard/93163.html
- NISTIR 8202 official record: https://csrc.nist.gov/pubs/ir/8202/final
- NISTIR 8202 PDF, section 2, printed pages 5–6: https://nvlpubs.nist.gov/nistpubs/ir/2018/NIST.IR.8202.pdf
- Ethereum Networks: https://ethereum.org/developers/docs/networks/
- Ethereum Virtual Machine: https://ethereum.org/developers/docs/evm/
