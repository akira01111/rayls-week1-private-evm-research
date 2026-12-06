# Stage 7 — Approved Source-Code Observation Addendum

**Review date:** 4 December 2026  
**Repository:** `akira01111/rayls-week1-private-evm-research`  
**Branch:** `stage7-correction-integration-2026-12-04`  
**Parent baseline:** `b611b437d7556e5cfacffffc6b3d42d40771c3cb`  
**Scope:** Eight user-approved source-code observations across Rayls, ZKsync Prividium and Avalanche L1.  
**Disposition at review date (4 December 2026):** Additive evidence record only. Stage 7 was OPEN and Stage 8 was HELD at the time this addendum was prepared. **Status update (6 December 2026):** Stage 7 was formally CLOSED on 5 December 2026 at documentation/source-review scope; Stage 8 is now DEFINED_NOT_STARTED under the Stage 8 plan dated 6 December 2026. No technical finding in this addendum is changed by this status note.

## 1. Purpose and review standard

This addendum records eight source observations approved for inclusion after review of the Stage 7 correction pack. It supplements, and does not replace, the Stage 7 architecture report, claim ledger, source register or access-visibility matrix.

The observations are limited to what the cited files contain at the pinned commits. A source declaration, comment, README statement or setup task is not proof that the corresponding code was deployed, executed, configured or enabled on a named network. No new item in this addendum is classified as runtime-verified.

The eight accepted IDs are: `ST7-R06`, `ST7-R09`, `ST7-R13`, `ST7-R07-SRC`, `ST7-R08-SRC`, `ST7-P04`, `ST7-A05` and `ST7-A06`.

**Explicit exclusion:** `ST7-B03` is not included. The proposition that Besu “is not a private blockchain network by itself” is a classification/inference, not a direct source observation suitable for this addendum.

## 2. Findings

### 2.1 ST7-R06 — Rayls participant registry enum and audit data structure

**Status:** `SOURCE_OBSERVATION`  
**Pinned repository:** [raylsnetwork/rayls-sovereign-contracts](https://github.com/raylsnetwork/rayls-sovereign-contracts)  
**Commit:** `ed8863885c8ed5d5d317d47a34c063907192687a)  
**File:** [ParticipantStructs.sol](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/src/privateHub/ParticipantStorage/libraries/ParticipantStructs.sol)  
**Locators:** `Role` enum, lines 12–16; `AuditInfoData`, lines 37–43.

The pinned source defines the registry `Role` enum in the order `PARTICIPANT`, `ISSUER`, `AUDITOR`. It also defines `AuditInfoData` with `chainId`, `raylsViewPublicKey`, `encryptedRaylsViewPrivateKey`, `mac` and `blockNumber`.

**Boundary:** This establishes the enum and struct fields in the inspected source revision only. It does not establish deployed registry values, how a deployed entry is populated, role semantics in a live network, key custody, or runtime cryptographic behavior.

### 2.2 ST7-R09 — Rayls AccessManager instance declaration

**Status:** `SOURCE_OBSERVATION`  
**Pinned repository:** [raylsnetwork/rayls-sovereign-contracts](https://github.com/raylsnetwork/rayls-sovereign-contracts)  
**Commit:** `ed8863885c8ed5d5d317d47a34c063907192687a`  
**File:** [RaylsAccessManagerV1.sol](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/src/privateHub/AccessControl/RaylsAccessManagerV1.sol)  
**Locator:** NatSpec notice, lines 23–29.

The contract's NatSpec states that the manager controls role-based access for managed contracts on a single chain and that each Privacy Node and each Private Network Hub deploys its own independent instance.

**Boundary:** This is a source-level declaration/documentation statement. It does not prove that a specific Hub and each Sovereign chain have deployed separate instances, nor does it establish deployed role assignments or prove a complete non-crossing permission boundary.

### 2.3 ST7-R13 — AuditManager storage and retrieval path

**Status:** `SOURCE_OBSERVATION`  
**Pinned repository:** [raylsnetwork/rayls-sovereign-contracts](https://github.com/raylsnetwork/rayls-sovereign-contracts)  
**Commit:** `ed8863885c8ed5d5d317d47a34c063907192687a`  
**File:** [AuditManagerV1.sol](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/src/privateHub/ParticipantStorage/modules/AuditManager/AuditManagerV1.sol)  
**Locators:** `setAuditInfo`, lines 81–115; `getAuditInfo`, lines 120–124.

The inspected implementation checks the caller path in `setAuditInfo`, enforces a monotonically increasing block number for the relevant audit record, and stores the supplied audit information by `chainId`. `getAuditInfo` returns the stored audit record for the requested chain ID.

**Boundary:** This finding is limited to the source-level storage and retrieval path. It does not prove ML-KEM execution, encryption correctness, private-key custody, governance-listener decryption, deployed contract state, or production configuration.

### 2.4 ST7-R07-SRC — PNH business-role activation task

**Status:** `SOURCE_OBSERVATION`  
**Pinned repository:** [raylsnetwork/rayls-sovereign-contracts](https://github.com/raylsnetwork/rayls-sovereign-contracts)  
**Commit:** `ed8863885c8ed5d5d317d47a34c063907192687a`  
**File:** [activate-business-roles-pnh.ts](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/hardhat/tasks/interact/access-control/activate-business-roles-pnh.ts)  
**Locators:** role list, lines 43–44; role ID resolution, lines 79–88; listed function mappings, lines 116–156; role hierarchy, lines 180–188.

The task registers `NETWORK_AUDITOR` among the PNH business roles and sets `PRIVATE_NETWORK_OPERATOR` as its role administrator. The task's listed function-mapping section assigns the listed selectors to other named roles; it does not list `NETWORK_AUDITOR` as a recipient in that mapping section.

**Boundary:** This is one setup task, not an exhaustive search of every contract or a read of deployed AccessManager state. The absence of a mapping in this task's list must not be generalized into a claim that no such mapping exists elsewhere or on-chain. The task does not prove execution.

### 2.5 ST7-R08-SRC — Sovereign business-role activation task

**Status:** `SOURCE_OBSERVATION`  
**Pinned repository:** [raylsnetwork/rayls-sovereign-contracts](https://github.com/raylsnetwork/rayls-sovereign-contracts)  
**Commit:** `ed8863885c8ed5d5d317d47a34c063907192687a`  
**File:** [activate-business-roles-pn.ts](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a/hardhat/tasks/interact/access-control/activate-business-roles-pn.ts)  
**Locators:** role list, lines 59–60; role ID resolution, lines 92–103; function mappings, lines 118–178; role hierarchy, lines 202–210.

The task registers the Sovereign business role `AUDITOR` and sets `PRIVACY_NODE_OPERATOR` as its role administrator. The same task also defines mappings for selected functions to selected roles.

**Boundary:** This is a source-level setup task. It does not prove that the task was executed, that the mappings are present in a deployed AccessManager, or that any particular account holds the role.

### 2.6 ST7-P04 — Prividium Core target types and capability differences

**Status:** `SOURCE_OBSERVATION`  
**Pinned repository:** [matter-labs/prividium-core](https://github.com/matter-labs/prividium-core)  
**Commit:** `657c40ca4ad5ec57e3e19eb1d02027d7448681c7`  
**Files:** [target-chain.ts](https://github.com/matter-labs/prividium-core/blob/657c40ca4ad5ec57e3e19eb1d02027d7448681c7/apps/permissions-api/src/utils/target-chain.ts) and [supported-settings.ts](https://github.com/matter-labs/prividium-core/blob/657c40ca4ad5ec57e3e19eb1d02027d7448681c7/apps/permissions-api/src/chains/supported-settings.ts)  
**Locators:** `TARGET_CHAIN_TYPES` and capability maps in `target-chain.ts`, lines 1–43; selected-target settings validation in `supported-settings.ts`, lines 22–52.

The source declares two target-chain types: `zksync-os` and `besu`. Its capability maps mark several ZKsync-specific capabilities as supported for `zksync-os` and unsupported for `besu`. The settings-validation code checks settings against the selected target's supported capabilities.

**Boundary:** This establishes the target types and capability differences in the pinned Core source. It does not establish which target a named customer deployment uses, what image/version is running, or whether a particular feature is enabled in a live instance.

### 2.7 ST7-A05 — Subnet-EVM process boundary and inspected fork support

**Status:** `SOURCE_OBSERVATION`  
**Pinned repository:** [ava-labs/avalanchego](https://github.com/ava-labs/avalanchego)  
**Commit:** `6a38cfc220d22754ac3b2503d988c7a206ae5a5c`  
**File:** [graft/subnet-evm/README.md](https://github.com/ava-labs/avalanchego/blob/6a38cfc220d22754ac3b2503d988c7a206ae5a5c/graft/subnet-evm/README.md)  
**Locators:** Building / AvalancheGo compatibility, lines 12–18; Compatibility, lines 55–56.

The inspected README describes Subnet-EVM as implementing the EVM and running in a separate process from AvalancheGo, communicating over a local gRPC connection. Its compatibility section states that the inspected Subnet-EVM and C-Chain implement Cancun and do not yet support newer hardforks such as Pectra.

**Boundary:** This is a statement in the README at the pinned repository commit, not an executed conformance test. It does not establish the VM/plugin version or fork behavior of a named live Avalanche L1.

### 2.8 ST7-A06 — Separate Avalanche transaction and deployer allowlist precompiles

**Status:** `SOURCE_OBSERVATION`  
**Pinned repository:** [ava-labs/avalanchego](https://github.com/ava-labs/avalanchego)  
**Commit:** `6a38cfc220d22754ac3b2503d988c7a206ae5a5c`  
**Files:** [txallowlist/contract.go](https://github.com/ava-labs/avalanchego/blob/6a38cfc220d22754ac3b2503d988c7a206ae5a5c/graft/subnet-evm/precompile/contracts/txallowlist/contract.go) and [deployerallowlist/contract.go](https://github.com/ava-labs/avalanchego/blob/6a38cfc220d22754ac3b2503d988c7a206ae5a5c/graft/subnet-evm/precompile/contracts/deployerallowlist/contract.go)  
**Locators:** `TxAllowListPrecompile`, `GetTxAllowListStatus`, `SetTxAllowListStatus`; and `ContractDeployerAllowListPrecompile`, `GetContractDeployerAllowListStatus`, `SetContractDeployerAllowListStatus`.

The pinned source declares two distinct stateful precompiles: one for transaction allowlisting and one for contract-deployer allowlisting. Each exposes helper functions to read and modify an address's role in its respective allowlist.

**Boundary:** This establishes separate source-level precompile declarations and helper functions. It does not prove that either precompile is activated in a target chain's genesis, what its deployed state contains, or whether a named L1 uses the inspected source revision.

## 3. Consolidated limitations

- All eight entries are `SOURCE_OBSERVATION`; none is runtime verification.
- No source item proves a named production deployment or live configuration.
- Rayls setup tasks are not evidence that their transactions were executed.
- The Rayls audit storage path is not evidence of cryptographic operation or key custody.
- Prividium Core target support is not evidence of a customer's selected target.
- Avalanche precompile source is not evidence of genesis activation or populated allowlists.
- Avalanche README compatibility statements are not fork-conformance test results.

## 4. Validation and stage disposition

The addendum was reviewed against the pinned source paths and the Stage 7 correction pack's source register and claim ledger. The source paths and commit identifiers are recorded per finding in the companion CSV.

The user-approved exclusion `ST7-B03` is intentionally absent. Existing Stage 7 artefacts are not replaced by this addendum.

**Historical disposition at the time of this addendum (4 December 2026):** Stage 7 was OPEN and Stage 8 was HELD. Stage 7 was subsequently closed on 5 December 2026 at documentation/source-review scope. This addendum remains an eight-item source-observation record only; it does not resolve deployment-level unknowns or provide runtime verification. Stage 8 was defined, but not started, on 6 December 2026.
