# Provider Qualification Criteria — v0.1

**Created:** 3 December 2026  
**Applies to:** Stage 5 Provider Qualification Matrix  
**Basis:** `research/stage4-definition-investigation-2026-12-03.md`  
**Status:** Operational screening criteria, not a formal ISO definition.

## Qualification is a multi-axis assessment

Do not assign a single “private EVM” label from a vendor marketing phrase. Assess each field independently and preserve missing evidence.

### Gate A — A blockchain / ledger network exists

Evidence must identify a distributed ledger with blocks, a validation or block-production process, and participating nodes or network operators. A smart-contract application, privacy pool, coprocessor, RPC endpoint, or compute enclave alone does not meet this gate.

A chain ID is useful identification evidence but is not sufficient on its own to establish a distinct blockchain or private membership model.

### Gate B — EVM execution exists

Required evidence should show that the candidate executes EVM-compatible contract bytecode. Prefer official technical documentation plus an official repository or reproducible execution check.

Do not accept as sole proof:
- Solidity as a supported source language;
- Ethereum JSON-RPC compatibility;
- wallet compatibility;
- an Ethereum bridge;
- a generic “EVM compatible” marketing label.

Record supported EVM fork, opcode/precompile differences, and known deviations. A candidate may be “EVM-compatible with stated limitations” rather than fully equivalent to current Ethereum execution.

### Gate C — Private network boundary exists

Require primary-source evidence that the relevant ledger network is reserved for an identified participant group or is isolated from general public network participation. Record:
- who may join the network;
- who may run nodes;
- who may validate / publish blocks;
- whether public nodes can peer with it;
- what external gateways or bridges exist.

A public chain with a permissioned validator set is not a private chain solely because validator admission is restricted.

### Gate D — Access permissions are separately described

Record at least:
1. node / validator admission;
2. block production;
3. read access;
4. transaction submission;
5. contract deployment / function invocation;
6. network administration / governance.

Do not infer read restrictions from validator permissioning. Do not infer transaction confidentiality from private membership.

### Gate E — Offer type is correctly classified

Use one primary type:
- **DIRECT_PRIVATE_CHAIN_PRODUCT** — provider explicitly offers a private EVM blockchain/network product.
- **CLIENT_SOFTWARE** — EVM client or node software used to construct/run a private network.
- **CHAIN_FRAMEWORK** — toolkit/SDK/framework for building a separate chain.
- **MANAGED_PLATFORM** — BaaS / hosted service enabling customers to build or operate networks.
- **PUBLIC_CHAIN_PRIVACY_LAYER** — public chain plus privacy protocol/application.
- **CONFIDENTIAL_EXECUTION_ENVIRONMENT** — private execution without a distinct ledger of its own.
- **PRIVACY_PROTOCOL** — protocol/application that adds privacy to another chain.
- **OTHER_OR_UNRESOLVED** — use only with explanation.

A candidate can be technically capable of a private EVM deployment and still belong in a software/framework/platform category rather than the direct product category.

### Gate F — Product availability and deployment status are separate

Use these statuses:
- DOCUMENTATION_ONLY
- PROTOTYPE
- PUBLIC_TESTNET
- PRIVATE_TESTNET_OR_PILOT
- MAINNET_LIVE
- NAMED_PRODUCTION_DEPLOYMENT
- ARCHIVED
- DISCONTINUED
- UNKNOWN

Do not infer a named production deployment from a product page, roadmap, testnet, or generic adoption count. Require independently checkable evidence for “named production deployment” where possible.

### Separate confidentiality assessment — never implied by Gates A–F

Record visibility for:
- public observers;
- network members;
- validators / node operators;
- application operators;
- counterparties;
- auditors / regulators.

For each actor, record fields visible (sender, recipient, amount, asset, calldata, state, metadata, timing) and source/method. Use UNKNOWN where evidence is absent.

## Candidate decision outputs

For each candidate, the matrix should return:
- **QUALIFIES_AS_DIRECT_PRIVATE_EVM_PRODUCT**
- **RELEVANT_ENABLING_SOFTWARE_OR_PLATFORM**
- **ADJACENT_PRIVACY_OR_CONFIDENTIAL_COMPUTE**
- **DOES_NOT_MEET_CURRENT_CRITERIA**
- **UNRESOLVED / INSUFFICIENT EVIDENCE**

A candidate is not rejected merely because evidence was not found. Record the exact search scope and use NOT FOUND / UNKNOWN as appropriate.
