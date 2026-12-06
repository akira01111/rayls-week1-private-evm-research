# Stage 5 — Provider Qualification Matrix: Initial Screening

**Research date:** 3 December 2026
**Repository stage:** Stage 5 of the Week 1 research sequence
**Basis:** Stage 4 operational criteria v0.1; official provider documentation inspected on 3 December 2026
**Status:** Preliminary screening only — not final qualification and not an independent technical audit.

## Purpose

This stage separates products explicitly offered as private EVM chains from software, frameworks, managed platforms, confidential execution systems, public chains with permissioned validators, and historical tooling. It does not establish that a particular configuration meets every Gate A–F criterion.

The source records are provider documentation and official repositories. Vendor statements are recorded as **OFFICIAL_CLAIM**, not as independently verified facts about production deployments. No product is labelled as having a named production deployment solely because its documentation exists or because the vendor lists institutional customers.

## Current candidate grouping

### Direct private-chain product candidates — priority for Stage 6

- **Rayls Sovereign:** official documentation describes a sovereign EVM-compatible chain operated by one institution and installed inside that institution's environment. Rayls Private Network is a separate composition of multiple Sovereign chains connected through a Hyperledger Besu Private Network Hub; it must not be conflated with one Sovereign ledger.
- **ZKsync Prividium:** official documentation describes a private, permissioned ZKsync chain / Validium with its own sequencer and prover, role-based access, off-chain transaction data, and state commitments/proofs anchored to Ethereum. Stage 6 must independently validate exact EVM compatibility, the data-availability trust model, and deployment claims.

### Chain frameworks or enabling platforms — assess by concrete configuration

- **Polygon CDK:** a toolkit/framework, not one standard network. Polygon's May 2026 documentation describes multiple privacy configurations, including ordinary permissioned access and an institution-operated confidential Validium configuration. Do not assign one privacy or availability label to every CDK chain. The exact EVM implementation of the relevant private configuration and named deployments require Stage 6 checks.
- **Avalanche L1:** a sovereign network framework with configurable membership and validator rules. EVM execution is configuration-dependent. Avalanche documentation describes a `validatorOnly` setting for limiting block-content visibility to approved validators; inspect the exact VM, validator, and visibility settings of any concrete L1 before qualification.
- **Hyperledger Besu:** EVM client software for creating and operating private networks; it is not itself a distinct ready-made private blockchain product.
- **Kaleido Permissioned Chains:** a managed platform that provisions and operates permissioned networks and lists Besu support. Classify the managed service separately from the Besu client and from each resulting customer network.

### Adjacent privacy / confidential execution — not automatically private chains

- **Oasis Sapphire:** documented as a confidential EVM-compatible ParaTime. The inspected page establishes confidential execution features, not a private membership boundary under this research definition.
- **TEN Protocol:** its official implementation repository describes a TEE-based confidential execution architecture for an Ethereum Layer 2. The inspected evidence does not establish a private network membership boundary, and it does not justify forcing TEN into the private-chain-product or generic privacy-protocol bucket; retain its offer type as unresolved pending Stage 6.

### Does not meet the current private-network criterion on the evidence inspected

- **Energy Web Chain (EWC):** Energy Web describes EWC as a public, permissioned PoA EVM chain. Permissioned block producers do not make a publicly accessible chain private.
- **Energy Web X (EWX):** Energy Web describes EWX as a public, permissionless NPoS parachain with EVM-compatible execution. It is not a private EVM chain under the current definition.

### Historical / archived tooling

- **GoQuorum:** historically relevant Ethereum client for permissioned networks, but the official documentation repository says it is no longer actively maintained or supported and is archived.
- **Polygon Edge:** historically an Ethereum-compatible blockchain framework; its official repository is archived and read-only. It is not treated as a current provider offer.

## Important interpretation controls

1. **Private is not synonymous with permissioned.** A public network can restrict who validates or produces blocks while remaining public to readers or users.
2. **Confidential execution is not a private network boundary.** TEE, encrypted state, confidential ParaTimes, and privacy protocols must be evaluated separately from node admission and ledger access.
3. **Framework is not deployment.** A toolkit that can create a private EVM chain is not itself evidence that a specific private chain exists or is operating.
4. **Product availability is not production deployment.** Keep product documentation, testnet/pilot, mainnet operation, and named customer deployment as separate evidence fields.
5. **Vendor documentation is not independent verification.** The matrix uses `OFFICIAL_CLAIM` where the only evidence is provider documentation. Use `UNKNOWN` where evidence was not established.
6. **Configuration-specific qualification is mandatory.** This applies especially to Polygon CDK and Avalanche L1.

## Required Stage 6 work

- Confirm official ownership/provenance of each source repository and documentation site.
- Inspect current release, repository, implementation, and supported EVM fork/bytecode execution for each priority candidate.
- Establish private membership, node admission, block production, read access, transaction submission, contract permissions, and governance separately.
- Identify verifiable current network instances and named production deployments without treating a press release or customer logo as proof of live deployment.
- Inspect data-availability and confidentiality boundaries, including what public observers, members, operators, counterparties, and auditors can see.
- Resolve configuration-specific questions for Polygon CDK and Avalanche L1.
- Preserve unresolved items as `UNKNOWN`; do not fill gaps by inference.

## Files added in this stage

- `research/provider-qualification-matrix-stage5-2026-12-03.csv`
- `sources/source-register-stage5-2026-12-03.csv`
- `analysis/claim-ledger-stage5-2026-12-03.csv`

The Stage 4 files and original discovery matrix remain untouched. These Stage 5 records are added on branch `stage5-provider-screening-2026-12-03`; `main` remains unchanged and no pull request or merge has been created.