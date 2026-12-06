# Rayls Architecture Investigation

**Status:** Open. The component descriptions below are inherited discovery leads from the Sheyra Stage 1 synthesis dated 1 December 2026. They have not been freshly verified in this repository.

## Components that must remain distinct

| Component | Preliminary role recorded in Stage 1 | Verification boundary |
|---|---|---|
| Rayls Sovereign | Described as a private EVM-compatible chain installed inside an institution's perimeter | Verify network model, deployment model, standalone/no-Hub capabilities, and production support |
| Rayls Private Network | Described as a permissioned shared network/Hub connecting multiple Sovereign ledgers | Establish Hub roles and connectivity; do not treat it as identical to one Sovereign chain |
| Rayls Public Chain | Described as a public permissionless EVM Layer 1 | Verify separately; public-chain membership does not make it private |
| Enygma | Described as a privacy protocol/framework deployed over Rayls environments | Do not classify as a blockchain without evidence of a distinct ledger/network |
| Enygma Sovereign | Described as an institutional implementation associated with the Private Network | Verify account/commitment model and Hub integration from primary technical sources |
| Enygma Public | Described as privacy application/contracts on Rayls Public Chain | Treat as a separate deployment model; handoff requires it to be called a testnet pilot when discussed |

## Priority architecture questions

1. Does Rayls Sovereign run without a Hub only in a development demonstration, or is no-Hub operation officially supported for production?
2. What does documented no-Hub mode actually deploy, and which services/features remain absent?
3. What is the relationship among Sovereign nodes, Private Network Hub, participant registry, cross-chain messaging, and Enygma?
4. Which statements are product documentation, and which have independent evidence of named production deployments?
5. Which Public Chain statements can be checked against current explorer/RPC data without conflating them with Sovereign privacy?
6. What is the exact testnet/pilot scope of Enygma Public and any DvP-related demonstration?

## Auditor documentation issue

The Stage 1 report records an apparent difference between marketing language about account/time/transaction-scoped view keys and Enygma Sovereign technical documentation stating that scoped view keys do not exist and audit access is network-wide.

Do not resolve this by assumption. Reopen both exact sources; record page/version/access date; determine whether terms refer to cryptographic key scope, deployment isolation, or report/export filtering; inspect official public code where available. If relevant implementation is not public or not located, state the exact reviewed scope and keep the issue unresolved.

## Source leads from the handoff — not yet reverified

- https://rayls.com/what-is-rayls
- https://docs.rayls.com/docs/enygma-privacy-and-auditing
- https://docs.rayls.com/

No entry in this file is a fresh independent confirmation of architecture or deployment.
