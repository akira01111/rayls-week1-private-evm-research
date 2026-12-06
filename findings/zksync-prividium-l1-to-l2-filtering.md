# ZKsync Prividium — L1-to-L2 Transaction Filterer Source Review

- **Review date:** 6 December 2026
- **Project:** Rayls Deep Answer — Week 1
- **Source repository:** `matter-labs/era-contracts`
- **Pinned commit:** `dff4535dec9f92c5f8a98208641f65823aee1ef1`
**Evidence classification:** Observed source-code behavior; not deployment verification.

## 1. Executive finding

The reviewed source confirms a conditional transaction-filtering check on the
standard Bridgehub-to-Mailbox L1-to-L2 request path.

The check is performed only when `s.transactionFilterer` is non-zero. If the
configured filterer returns `false`, Mailbox reverts with
`TransactionNotAllowed()`. If the address is zero, this particular check is
skipped.

The source also contains distinct Gateway and service priority-operation paths
that use `_requestL2TransactionFree()` instead of the standard
`_requestL2TransactionSender()` filter-check path. These are separately
restricted system/settlement/service entrypoints. Their existence does not
establish that an ordinary user can bypass the filterer.

The source code does not establish the filterer address or configuration
currently used by any named Prividium deployment.

## 2. Standard Bridgehub request path

### 2.1 Direct request

`L1Bridgehub.requestL2TransactionDirect()` performs the base-token deposit
flow and calls `_sendRequest()`.

The request structure passed to `_sendRequest()` sets `sender` to `msg.sender`.

**Source locator:** `L1Bridgehub.sol`, lines 153–193.

### 2.2 Two-bridge request

`L1Bridgehub.requestL2TransactionTwoBridges()` performs the asset-router
deposit flow, calls the configured second bridge, validates its returned
magic value, and then calls `_sendRequest()`.

In this request structure, `sender` is set to
`_request.secondBridgeAddress`, not the original external caller's address.

That distinction matters because the downstream filterer evaluates the
sender field supplied in the Bridgehub request.

**Source locator:** `L1Bridgehub.sol`, lines 207–265.

### 2.3 Bridgehub forwarding

`BridgehubBase._sendRequest()` resolves the chain address through
`zkChainMap.get(_chainId)` and calls:

`IZKChain(zkChain).bridgehubRequestL2Transaction(_request)`

**Source locator:** `BridgehubBase.sol`, lines 367–381.

### 2.4 Mailbox filtering

`Mailbox.bridgehubRequestL2Transaction()` is an external entrypoint with
the `onlyBridgehub` modifier. It forwards the request to
`_requestL2TransactionSender()`.

That helper checks whether `s.transactionFilterer` is non-zero. When set,
it calls `isTransactionAllowed()` with the request sender, target, values,
calldata, and refund recipient. A `false` result reverts with
`TransactionNotAllowed()`.

When `s.transactionFilterer == address(0)`, the conditional filterer call
is skipped and execution proceeds to the remaining request validation.

**Source locators:**
- `Mailbox.sol`, lines 99–104.
- `Mailbox.sol`, lines 210–227.

## 3. Prividium filterer policy

The reviewed `PrividiumTransactionFilterer.sol` implements the following
source-level behavior:

1. A sender present in `whitelistedSenders` is immediately allowed to perform
   arbitrary transactions.
2. For the L1 asset-router sender path, the code checks the expected L2
   asset-router target, zero L2 value, and `finalizeDeposit` selector.
   It decodes the bridge-mint data and allows the deposit only when the
   depositor equals the receiver, the amount is positive, and deposits are
   enabled, or the depositor is itself whitelisted.
3. The other path is treated as a base-token deposit path. It requires the
   L2 target to equal the sender, a positive L2 value, empty calldata, and
   `depositsAllowed == true`.

The owner-controlled functions include:
- `setDepositsAllowed()`
- `grantWhitelist()`
- `revokeWhitelist()`

The `initialize()` function transfers ownership to the supplied non-zero
owner address. This source review does not identify the owner address used
by a live deployment.

**Source locator:** `PrividiumTransactionFilterer.sol`, lines 27–123.

## 4. Filterer configuration and Priority Mode

### 4.1 Normal filterer setter

`Admin.setTransactionFilterer()` has the modifiers `onlyAdmin` and
`onlyL1`. It reverts with `NotCompatibleWithPriorityMode()` when
`s.priorityModeInfo.canBeActivated` is already true; otherwise it updates
`s.transactionFilterer`.

**Source locator:** `Admin.sol`, lines 353–364.

### 4.2 Priority Mode filterer configuration

`Admin.setPriorityModeTransactionFilterer()` has the modifiers
`onlyChainTypeManager`, `onlySettlementLayer`, and `onlyL1`.

It updates the stored Priority Mode filterer. When
`s.priorityModeInfo.canBeActivated` is true, it also applies that address
through `_setTransactionFilterer()`.

**Source locator:** `Admin.sol`, lines 427–437.

### 4.3 Allowing Priority Mode

`Admin.permanentlyAllowPriorityMode()` is separately protected by
`onlyAdmin`, `onlySettlementLayer`, `onlyL1`, and `onlyZKsyncOS`.

After its priority-request checks, it sets the active filterer to the
stored Priority Mode filterer and sets `canBeActivated` to true.

The source comment says that, in the common case, ZK Governance does not
override the stored Priority Mode filterer, so filtering will most of the
time be disabled in Priority Mode. It also names Prividium and Gateway as
examples of chains that may require a custom filterer.

The `IAdmin` interface describes this operation as allowing Priority Mode
to be activated, not activating it. Therefore, `canBeActivated == true`
must not be reported as proof that Priority Mode is actually running.

**Source locators:**
- `Admin.sol`, lines 441–467.
- `IAdmin.sol`, lines 56–63 and 68–69.

The source modifiers establish code-level access gates. This review does
not resolve the actual admin, chain-type-manager, settlement-layer, or
service-transaction addresses for a named deployment.

## 5. Separate Gateway and service priority-operation paths

The Mailbox source contains additional paths that do not call
`_requestL2TransactionSender()`.

### 5.1 Settlement-layer Gateway forwarding

`requestL2TransactionToGatewayMailbox()` has the `onlyL1` modifier. It
also checks the settlement-layer whitelist, the registered chain mapping,
and a zero expiration timestamp. It then wraps the request and calls
`_requestL2TransactionFree()`.

### 5.2 Service transaction

`requestL2ServiceTransaction()` has the `onlyServiceTransaction` and
`onlyL1` modifiers. It calls `_requestL2TransactionFree()`.

### 5.3 Gateway-side priority receipt

`bridgehubRequestL2TransactionOnGateway()` has the
`onlyBridgehubOrInteropCenter` modifier. The function writes the priority
operation hash and emits events; it does not call the standard filterer
helper in the reviewed function body.

### 5.4 Free-request helper

`_requestL2TransactionFree()` constructs priority-operation parameters,
calls `_validateTx()`, and writes the priority operation. Its body does
not call `isTransactionAllowed()` or `_requestL2TransactionSender()`.

**Source locators:**
- `Mailbox.sol`, lines 118–140.
- `Mailbox.sol`, lines 143–149.
- `Mailbox.sol`, lines 180–208.
- `Mailbox.sol`, lines 308–320.

These are distinct, source-restricted system paths. This review does not
claim they provide a permissionless bypass for ordinary users. Nor does
the code review alone establish which path a particular production
transaction or deployment uses.

## 6. Claim ledger

| ID | Claim | Status | Boundary |
|---|---|---|---|
| PRV-F01 | Direct and two-bridge L1Bridgehub request functions forward through `_sendRequest()` to the chain Mailbox. | OBSERVED | Source code only. |
| PRV-F02 | The standard Mailbox Bridgehub entrypoint conditionally calls the configured filterer and reverts when it returns false. | OBSERVED | The check is skipped when the filterer address is zero. |
| PRV-F03 | The Prividium filterer implements whitelist and deposit-specific conditions. | OBSERVED | Does not prove live whitelist/deposit settings. |
| PRV-F04 | Admin and Priority Mode filterer setters have distinct source-level modifiers and state conditions. | OBSERVED | Does not identify deployed role holders or governance configuration. |
| PRV-L01 | Gateway and service priority paths use `_requestL2TransactionFree()` rather than the standard filter-check helper. | OBSERVED | These are gated paths, not proof of a public bypass. |
| PRV-U01 | Active filterer address and zero/non-zero state on a named deployment. | UNKNOWN | No deployment state or storage was inspected. |
| PRV-U02 | Filterer configuration history and previous changes. | UNKNOWN | No deployment event history was retrieved. |
| PRV-U03 | Actual admin, Chain Type Manager, Settlement Layer, service-transaction, and filterer-owner identities. | UNKNOWN | Deployment-specific addresses and role state were not inspected. |
| PRV-U04 | Whether Priority Mode is permitted or actually active, and which filterer is effective. | UNKNOWN | Source permission is not runtime activation evidence. |
| PRV-U05 | Proxy RPC authorization and its relationship to forced L1-to-L2 paths. | UNKNOWN | Proxy RPC implementation and deployment transaction path were not traced. |
| PRV-U06 | Whether deployed code matches the pinned source commit. | UNKNOWN | No deployed bytecode/source comparison was performed. |
| PRV-U07 | Live depositsAllowed, whitelist, owner, and L1_ASSET_ROUTER values. | UNKNOWN | No deployment-specific state was read. |

## 7. Source provenance and local fingerprints

All source files were downloaded from raw GitHub URLs pinned to commit
`dff4535dec9f92c5f8a98208641f65823aee1ef1`.

The SHA-256 values below were calculated locally with `sha256sum` on
6 December 2026. They are local file fingerprints; they were not compared
against independently published upstream checksums.

| File | Source path | Local SHA-256 |
|---|---|---|
| `Admin.sol` | `l1-contracts/contracts/state-transition/chain-deps/facets/Admin.sol` | `f030d31a52d64bc485e011cb6c933a7f50628e335b5dd32e26359a201958219f` |
| `BridgehubBase.sol` | `l1-contracts/contracts/core/bridgehub/BridgehubBase.sol` | `05399af4c00ecbbe0e5bc1b1fb890e536b9d4e93058e206368fa916c887f8a9f` |
| `IAdmin.sol` | `l1-contracts/contracts/state-transition/chain-interfaces/IAdmin.sol` | `197c6fed6b9e942d2c4ab43c1f3491902ad665d3cd2895fb228ad48bfb7f9178` |
| `IBridgehubBase.sol` | `l1-contracts/contracts/core/bridgehub/IBridgehubBase.sol` | `2d5a3be6683a32db488c7e3a9f94ca991dab97ae61cb823c90c6ee7f1c2337d5` |
| `IL1Bridgehub.sol` | `l1-contracts/contracts/core/bridgehub/IL1Bridgehub.sol` | `6dd356813f4db8041a5b66afea76cbca3dd9560b903e9a4195f41386479a89fa` |
| `L1Bridgehub.sol` | `l1-contracts/contracts/core/bridgehub/L1Bridgehub.sol` | `557f4827acddaf62007f79adb09e52d5a7a8a53ef3b90677edacdd7f24b314df` |
| `Mailbox.sol` | `l1-contracts/contracts/state-transition/chain-deps/facets/Mailbox.sol` | `264356cf379b25b8f30ada6a8f659b37cef4bbfba636ab0210c378d919b25e20` |
| `PrividiumTransactionFilterer.sol` | `l1-contracts/contracts/transactionFilterer/PrividiumTransactionFilterer.sol` | `d9410da235ecc513f5dd50e9bb1035590295a671ff30c4d1f87fb8b7a526beef` |

`IL1Bridgehub.sol` and `IBridgehubBase.sol` are preserved in the local
evidence collection but were not line-inspected for this review. No claims
in this report depend on them.

## 8. Limitations and prohibited overclaims

### 8.1 Open-question tracker

This is the active tracker for the Prividium forced L1-to-L2 filtering
investigation. Items below remain unanswered. Do not repeat completed
source-code checks unless a new source commit or deployment-specific
evidence changes the scope.

#### Answered at pinned source-code scope — do not repeat

| Topic | Established answer | Source locator |
|---|---|---|
| Standard Direct request | `requestL2TransactionDirect()` forwards through `_sendRequest()` to the chain Mailbox. | `L1Bridgehub.sol` 153-193; `BridgehubBase.sol` 367-381 |
| Standard Two-Bridges request | `requestL2TransactionTwoBridges()` forwards through `_sendRequest()`; the forwarded sender is the second bridge address. | `L1Bridgehub.sol` 207-265 |
| Standard Mailbox filter check | `bridgehubRequestL2Transaction()` calls `_requestL2TransactionSender()`, which conditionally calls the filterer. | `Mailbox.sol` 99-104, 210-227 |
| Zero-address behavior | The filterer check is skipped when `s.transactionFilterer == address(0)`. | `Mailbox.sol` 213-227 |
| Prividium filterer policy | Whitelisted senders may perform arbitrary transactions; other paths are subject to deposit-specific conditions. | `PrividiumTransactionFilterer.sol` 90-121 |
| Normal and Priority Mode setters | Their functions, modifiers, and state conditions are identified. | `Admin.sol` 353-364, 427-437, 441-467 |
| Separate system paths | Gateway forwarding and service transactions use `_requestL2TransactionFree()`, not the standard filter-check helper. | `Mailbox.sol` 118-149, 180-208, 308-320 |

#### Unanswered questions — active work only

| ID | Question not yet answered | Evidence required to close it |
|---|---|---|
| U01 | Which filterer address is configured on a named Prividium deployment, and is it zero or non-zero? | Identify the deployment, chain ID, Mailbox address, and read the deployed `transactionFilterer` state. |
| U02 | Has the filterer address changed, and what was its configuration history? | Relevant `NewTransactionFilterer` and Priority Mode events, with transaction/block references. |
| U03 | Who actually holds the admin, Chain Type Manager, Settlement Layer, service-transaction, and filterer-owner authorities on that deployment? | Deployed contract addresses, role/configuration state, and the relevant access-control implementation. |
| U04 | Is Priority Mode merely permitted, or actually active on that deployment? Which filterer is in effect? | Deployment-specific runtime state and activation evidence. `canBeActivated` alone is insufficient. |
| U05 | What does Proxy RPC authorize, and does the documented/implemented forced-transaction mechanism enter the standard Bridgehub request path or another path? | Trace the Proxy RPC API and forced-transaction implementation to the exact L1 entrypoint and Mailbox function. |
| U06 | Does the deployed contract code correspond to the pinned source commit reviewed here? | Deployment version/release provenance and verified source or bytecode comparison. |
| U07 | What are the live values of `depositsAllowed`, whitelist entries, filterer owner, and `L1_ASSET_ROUTER`? | Read the state and immutable/configuration values of the identified deployed filterer and related contracts. |

#### Stop rule

The eight pinned Solidity files and the source-level call paths listed
above have already been inspected for this report. Do not repeat those
same greps or line reads. Continue with U01-U07 only when the required
deployment identity, RPC, source, or runtime evidence is available.

A source-level answer must not be promoted to a deployment-level answer.
An unresolved item is not evidence that a feature or control is absent.

This review did not:
- inspect a named Prividium deployment's live storage or contract addresses;
- establish whether a filterer is currently configured or zero;
- identify live owner/admin/governance role holders;
- verify the active Priority Mode runtime state;
- test Proxy RPC transaction submission or forced-transaction behavior;
- compile the contracts, run tests, submit transactions, or perform a security audit.

Do not claim that all L1-to-L2 operations are filtered, that every forced
transaction uses the standard Bridgehub path, that a live Prividium filterer
is active, or that the separate system paths constitute a public bypass.

The defensible conclusion is limited to the source-level control flow and
conditions recorded above.

## 9. Supplemental source review — getters, access boundaries, and Priority Mode activation

### 9.1 Scope and provenance

This supplement reviews six additional Solidity files from `matter-labs/era-contracts` at the same pinned commit `dff4535dec9f92c5f8a98208641f65823aee1ef1`. Local copies are preserved under `sources/source-snapshots/zksync-prividium/`; their SHA-256 fingerprints are recorded below and in the source register. These are source-code observations, not proof that a named deployment runs this commit.

### 9.2 Public getter surface relevant to deployment checks

`Getters.sol` exposes read functions for `getAdmin()` (lines 43–45), `getPendingAdmin()` (48–50), `getBridgehub()` (53–55), `getChainTypeManager()` (58–60), `getChainId()` (63–65), `getTransactionFilterer()` (103–105), and `getSettlementLayer()` (243–245). `IGetters.sol` declares the corresponding interface surface. The functions provide a source-supported route for querying these values once the correct deployed ZK Chain Diamond/proxy address and network are identified. The getter definitions alone do not establish any live address or state value.

### 9.3 Priority Mode state structure

`ZKChainStorage.sol` defines `PriorityModeInformation` at lines 61–66 with `canBeActivated`, `activated`, `permissionlessValidator`, and `transactionFilterer`. This distinguishes permission to activate Priority Mode from its actual active state. The source reviewed here does not establish a live value for either boolean. Do not infer storage slots or packed offsets from this struct excerpt alone; any direct `eth_getStorageAt` read must first be supported by the exact compiler storage layout for the deployed build.

### 9.4 Access boundaries and service-transaction gate

`ZKChainBase.sol` implements role checks including `onlyAdmin` (lines 48–53), `onlyChainTypeManager` (99–104), `onlyBridgehub` (106–111), and `onlyBridgehubOrInteropCenter` (113–117). Its `onlySettlementLayer` modifier (155 onward) is a chain-context check: it rejects when `s.settlementLayer` is non-zero, rather than checking that the caller equals a settlement-layer address. Its `onlyServiceTransaction` modifier (169–181) admits calls from `address(this)`, `bridgehub.chainRegistrationSender()`, or `bridgehub.chainAssetHandler()`. These source-level rules clarify which contract/caller context is authorized; they do not identify live role holders on an unspecified deployment.

`Admin.sol` separately applies `_onlyL1()` (line 98; implementation around lines 93–101), which checks the execution chain against `L1_CHAIN_ID`. This is an additional chain-context restriction on the relevant administrative functions.

### 9.5 Priority Mode activation and deactivation

`Admin.sol` implements `deactivatePriorityMode()` at lines 470–473 with `onlyPriorityMode`, `onlyChainTypeManager`, `onlySettlementLayer`, and `onlyL1`; it clears `s.priorityModeInfo.activated` and emits `PriorityModeDeactivated`. `activatePriorityMode()` at lines 476–503 requires that Priority Mode is not already active, `canBeActivated` is true, the chain is a permanent rollup, and the first unprocessed priority transaction has a recorded non-zero request timestamp. Activation is rejected until `block.timestamp` reaches that timestamp plus `PRIORITY_EXPIRATION`. `Config.sol` sets `PRIORITY_EXPIRATION` to four days (line 51). On successful activation, the source sets `activated = true`, reverts unfinalized batches, and emits `PriorityModeActivated`.

`ChainTypeManagerBase.sol` exposes `deactivatePriorityMode(uint256)` at lines 590–594 under `onlyOwner`, forwarding to the selected chain's `deactivatePriorityMode()`. This identifies an additional owner-controlled forwarding step in the source-level deactivation path; it does not reveal the live owner address.

### 9.6 Supplemental source claim ledger

| Claim ID | Source-level finding | Source locator | Deployment-level limitation |
|---|---|---|---|
| PRV-SUP-01 | Getter/interface surface exists for chain identity and key administration/filterer addresses. | `Getters.sol` 43–65, 103–105, 243–245; `IGetters.sol` declarations | Actual values require a named deployment and correct proxy address. |
| PRV-SUP-02 | Priority Mode state stores separate `canBeActivated` and `activated` flags, plus validator and filterer addresses. | `ZKChainStorage.sol` 61–66 | No live state value or storage-slot read was obtained. |
| PRV-SUP-03 | Admin, ChainTypeManager, Bridgehub, InteropCenter, settlement-layer context, and service-transaction gates are encoded in modifiers. | `ZKChainBase.sol` 48–53, 99–117, 155–181 | Actual callers/role holders remain unknown. |
| PRV-SUP-04 | Priority Mode activation has explicit state, permanent-rollup, pending-priority-tx timestamp, and four-day expiry requirements. | `Admin.sol` 476–503; `Config.sol` 49–51 | Does not establish whether a deployment is permitted or currently active. |
| PRV-SUP-05 | ChainTypeManager owner can forward a deactivation call to a chain. | `ChainTypeManagerBase.sol` 590–594 | Live ChainTypeManager and owner addresses remain unknown. |

### 9.7 Open-question tracker update

| ID | Updated status after this supplement | Remaining evidence needed |
|---|---|---|
| U01 | Partially advanced: `getTransactionFilterer()` is a source-identified public read path. | Named deployment, network, and correct ZK Chain proxy address; then live getter result. |
| U02 | Unchanged: configuration history is not established by these source files. | Relevant events/logs with transaction and block references. |
| U03 | Partially advanced: getter surface and caller authorization rules are mapped. | Named deployment and live admin, ChainTypeManager, Bridgehub, settlement-layer, service transaction, and filterer-owner values. |
| U04 | Source conditions are now clearer; deployment status remains unanswered. | Live `canBeActivated` and `activated` values plus evidence of the effective filterer. Do not treat `canBeActivated` as active mode. |
| U05 | Unchanged. | Proxy RPC and forced-transaction implementation traced to the exact L1 entrypoint and Mailbox function. |
| U06 | Unchanged. | Deployment version/release provenance and verified source or bytecode comparison. |
| U07 | Unchanged. | Live filterer state, whitelist, owner, and immutable/configuration values. |

### 9.8 Fingerprints of the six supplemental snapshots

| File | SHA-256 |
|---|---|
| `ZKChainBase.sol` | `dbe79863f1364174b3db3649f828c571126b48363ff41e187074cebeb546f1db` |
| `ZKChainStorage.sol` | `1d3bae5777f949f46183b20129ee0a7fb1c0194417e4c8c7e3a1609d623e21c1` |
| `Getters.sol` | `3e2299537882a310d41b054b46e118b4da88c3d9c7366e9eba59667af3a5c688` |
| `IGetters.sol` | `9cf0923a493662761c0c7b29a2758b691fac3d259c050546b0f17d10f000e8c0` |
| `ChainTypeManagerBase.sol` | `aecd5df8ee8e5efccf5b291119a28a2764828433a412f617f4b3cc9415ee109c` |
| `Config.sol` | `e8f2a6e14d96ad22234f85c0f2807d6d14c7c76ba1007c89f10fbdc9b171bdbb` |

### 9.9 Interpretation boundary

The supplement advances source-level answers for U01, U03, and U04, but closes none of those deployment questions. It does not establish a live filterer address, live role holder, current Priority Mode state, or correspondence between the pinned source and a deployed bytecode instance. The original limitations and prohibited-overclaim rules in Section 8 remain in force.
