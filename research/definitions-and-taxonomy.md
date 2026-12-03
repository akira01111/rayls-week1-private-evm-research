# Definitions and Discovery Taxonomy

**Status:** Working area only. No formal definition is locked.

## Two axes to keep separate

### Private / public

Investigate whether the network is reserved or isolated for a defined organization/group, or open to public participation/visibility. Establish what “private” means in the applicable standard and product documentation.

Questions: Who can access the network? Who can operate nodes? Is it externally reachable or publicly observable? What information is visible to participants and non-participants?

### Permissioned / permissionless

Investigate whether authorization is required for particular actions, such as validating, operating nodes, submitting transactions, deploying contracts, or invoking functions.

Questions: Which actions are permissioned? Who grants permissions? Does membership control also restrict ledger visibility?

Do not use “private” and “permissioned” as synonyms.

## Candidate working definition — not locked

The handoff proposes this as a hypothesis only:

> A private EVM blockchain is an EVM-compatible ledger network reserved for a defined organization or group, with network access or participation restricted by explicit operating and governance rules. This description does not, by itself, imply that transactions are confidential from other network participants; transaction confidentiality must be assessed separately.

Before adopting any wording, inspect the exact relevant source text and terminology for private DLT, permissioned DLT, EVM-compatible, private network, and consortium. The working definition may need to distinguish a strictly isolated network from a permissioned network that remains publicly observable or reachable.

## Five-category discovery taxonomy

Keep these categories in the internal research map so unlike systems are not merged:

1. **Private EVM blockchain** — an EVM-capable ledger network reserved for a defined organization or group.
2. **Permissioned EVM network** — an EVM network where specified actions or roles require authorization; it may be private or public depending on design.
3. **Public EVM chain with privacy features** — the base chain remains public while a protocol or application hides selected activity or fields.
4. **Private execution environment** — a confidential computation context that may be client-side, TEE-based, or distributed, and may not have its own ledger or consensus.
5. **Privacy layer / protocol** — a protocol or smart-contract system that adds privacy to an existing chain rather than creating a new blockchain.

The final article may simplify the reader-facing grouping after the provider matrix is evidence-backed. Software clients and frameworks must remain distinguishable from ready-made chain products.

## Technical cautions to test

- Private does not automatically mean secure, confidential, tamper-proof, or compliant.
- Permissioning does not automatically hide transactions from other network members.
- A privacy protocol does not make its underlying public chain private.
- A private execution environment may not be a blockchain.
- EVM-compatible does not automatically mean connected to Ethereum Mainnet or inheriting Ethereum's security/decentralization assumptions.
- An auditor role does not specify by itself what data can be seen, decrypted, exported, or acted upon.

## Standards and primary sources to inspect

The handoff identifies ISO 22739, NISTIR 8202, and ethereum.org as source leads. Verify the exact text, edition/version, publication date, and relevant definitions before using formal definitions in publication. This file does not claim those sources have been freshly verified.
