# Stage 7 — Architecture and Access-Boundary Evidence Pack

**Research date:** 3 December 2026  
**Correction review:** 4–5 December 2026  
**Baseline branch reviewed:** `stage6-provider-verification-2026-12-03`  
**Baseline HEAD reviewed:** `1e5b884a2bd707a6f6799a447e55b4861c1b828c`  
**Integration target branch:** `stage7-correction-integration-2026-12-04` (pre-existing branch)  
**Integration parent HEAD:** `ea582cc82e00a2b8ff52b348e9dc836a9e7f2815`  
**Scope:** Documentation- and source-level review of Rayls, ZKsync Prividium, Polygon CDK, Avalanche L1 and Hyperledger Besu.  
**Status:** Stage 7 CLOSED at the accepted documentation/source-review scope as of 5 December 2026, following explicit user sign-off. This is not a production deployment audit, a cryptographic implementation audit, or an independent security assessment.

## 1. Executive correction

Stage 7 is an architecture and access-boundary review. The evidence must distinguish what a provider's current documentation **claims**, what a pinned source revision **contains**, and what has **not** been independently tested on a named deployment. No reviewed source in this pack establishes that a named customer deployment has the documented settings enabled in production.

The most material correction concerns Rayls Private Network visibility. Rayls' current **Private Network roles** and **Operating a Rayls Private Network** documentation says that the **Private Network operator's governance services**, not an undifferentiated Hub validator or the Auditor Explorer itself, hold an ML-KEM-768 network view secret key and can decrypt participant traffic that crosses the Private Network Hub. The participant CTS encrypts its view private key to the operator at registration. The governance listener can read token transfers and arbitrary Hub-relayed messages (including sender, receiver, amount and payload), Enygma transfers, and DvP terms. The view keys cannot sign or spend funds. This is an `OFFICIAL_CLAIM`, not a finding from a live governance service or deployment configuration. [Rayls roles](https://docs.rayls.com/docs/private-network-roles) · [Operating a Rayls Private Network](https://docs.rayls.com/docs/operating-a-rayls-private-network) · [Who sees what](https://docs.rayls.com/docs/enygma-privacy-and-auditing) · [Auditor Explorer](https://docs.rayls.com/docs/private-network-auditor-explorer)

The five architecture reviews produce different conclusions:

- **Rayls:** a multi-ledger architecture: participant-operated Sovereign chains connect through a shared Besu Private Network Hub. A separate operator governance listener is documented as holding the audit/view capability for Hub-crossing traffic. Hub and per-Sovereign access managers are independent. The current Enygma visibility table separately states what Hub validators/members can see; that view must not be collapsed into the operator governance listener view.
- **Prividium:** a private Validium architecture with Proxy RPC policy enforcement. Forced L1-to-L2 transactions can bypass the Proxy RPC; the documentation explicitly identifies the resulting risks. Core source supports both `zksync-os` and `besu` targets, with materially different feature maps.
- **Polygon CDK:** privacy is configuration-specific. The OP Stack private Validium mode uses an AltDA server and SP1 Hypercube; documentation lists institution-operated and managed-service patterns. The current OP Succinct AltDA mode is marked experimental, has version and data-availability limits, and must not be presented as a generally production-qualified configuration. CDK Besu is a different Sovereign mode. Neither description may be generalized to all CDK chains.
- **Avalanche L1:** validator visibility (`validatorOnly`/`allowedNodes`), transaction submission (Transaction AllowList), and contract deployment (Contract Deployer AllowList) are separate controls.
- **Besu:** a client used to build networks, not itself a ready-made private network. Local node/account permissioning does not automatically enforce the same rules on other operators' nodes.

## 2. Evidence vocabulary and review boundary

This pack uses the following evidence statuses:

| Status | Meaning in this pack |
|---|---|
| `OFFICIAL_CLAIM` | Current provider documentation or product material states the proposition. It is not independently confirmed for an actual deployment. |
| `SOURCE_OBSERVATION` | A directly inspected, pinned source file or release record contains the described structure/configuration. No build, execution, or live deployment inference is implied. |
| `INFERENCE` | A limited interpretation derived from multiple cited observations. The reasoning and boundaries are stated. |
| `UNKNOWN` | The checked sources do not establish the proposition, or a named deployment setting was not independently inspected. |

The source register records exact URLs, source locations, commit/release references where available, access date and limitations. Documentation pages that are not immutable are identified as current pages and their access dates are retained; Rayls and Polygon pages relevant to this correction were reviewed on 4 December 2026. Pinned GitHub source links are immutable commit references. The exact Rayls URL https://docs.rayls.com/docs/auditing has a route/version conflict: the user reports a live 4 December browser view with the new ML-KEM model, while the reviewer web retrieval returned an older Private Subnets/Diffie-Hellman snapshot. The reviewer environment could not fetch the origin directly (DNS resolution failure), so content mutation versus cache/crawl lag or route difference is unresolved. The URL is not labelled stale; current substantive claims are tied to separate currently indexed official documentation routes, and the discrepancy remains UNKNOWN (ST7-R16).

**Not performed:** no containers or services launched; no provider binaries built; no test transactions; no production configuration inspected; no credentials or private keys used; no RPC or explorer checks for Prividium, Polygon, Avalanche or Besu; no cryptographic decryption test; no external customer deployment independently identified and inspected. The earlier Rayls Public Chain RPC checks are Stage 6 evidence and are not re-used as proof of a private Sovereign deployment.

## 3. Rayls — parties, access managers, registry roles and audit interface

### 3.1 Separate architecture layers

Rayls documentation identifies two layers of roles: (a) parties and Hub registry membership; and (b) on-chain permissions. The Private Network Hub and every participant's Rayls Sovereign chain (called a Privacy Node in parts of the code) each have their own `RaylsAccessManagerV1`. The documentation says those managers are independent: a Hub role grants no access to a Sovereign chain and vice versa. [Roles, lines 21–31](https://docs.rayls.com/docs/private-network-roles)

| Term | What it is | What it is not |
|---|---|---|
| **Private Network operator** | The party running the Private Network Hub and governance services (API, listener, flagger) and Auditor Explorer. Documentation says it receives Hub `ADMIN` when it deploys Hub contracts. | Not the same thing as an arbitrary Hub validator, a participant, or a regulator viewing the Explorer. |
| **Participant** | A party running its own Rayls Sovereign chain, private relayer and CTS. It has `ADMIN` on its own chain; Hub permissions are limited to what its relayer needs. | Not the operator; not automatically able to see other participants' private transactions. |
| **Hub validators / network members** | A distinct observer class on the Hub. The Enygma visibility documentation says they can see commitments, nullifiers, encrypted messages, participant set (up to six), token/time and mint/burn metadata. | Not interchangeable with the Private Network operator; the docs do not establish that each validator holds the operator ML-KEM-768 secret key or can decrypt arbitrary Hub traffic. |
| **Hub access manager** | The independent `RaylsAccessManagerV1` enforcing function-level authorization for contracts on the Private Network Hub. | Not a key escrow service or transaction decryption service. |
| **Sovereign access manager** | A distinct `RaylsAccessManagerV1` enforcing function-level authorization on one participant's Sovereign chain. | Not interchangeable with the Hub manager; its roles do not cross to the Hub. |
| **Hub registry role `AUDITOR`** | `ParticipantStorageV1` registry enum value `2`, documented as assigned to the operator's own registry entry (chain ID `999`) containing its view public key. The docs say the code does not treat it differently from `PARTICIPANT` in checks. | Not a dedicated external regulator account or an access-control permission that grants scoped audit access. |
| **Hub business role `NETWORK_AUDITOR`** | A named Hub AccessManager role administered by `PRIVATE_NETWORK_OPERATOR`. The current vendor documentation says no functions are mapped to it (`OFFICIAL_CLAIM`, ST7-R07). The pinned PNH setup task separately registers it and sets its role administrator (`SOURCE_OBSERVATION`, ST7-R07-SRC); the task is not a full deployment-state inspection. | Not a key, not the registry `AUDITOR` entry, and not a role that independently grants read access. |
| **Sovereign business role `AUDITOR`** | A separate named role on a participant's Sovereign AccessManager; the current vendor documentation says it has no functions mapped and is administered by `PRIVACY_NODE_OPERATOR` (`OFFICIAL_CLAIM`, ST7-R08). The pinned Sovereign setup task separately registers the role and configures its role administrator (`SOURCE_OBSERVATION`, ST7-R08-SRC). | Not the Hub registry enum `AUDITOR` and not Hub `NETWORK_AUDITOR`. |
| **Auditor Explorer** | A web UI operated alongside governance services. It reads the governance API's already-decrypted audit data. | It has no view keys, performs no decryption itself, and is not documented as having built-in login or roles. |

Sources: [roles](https://docs.rayls.com/docs/private-network-roles), [Operating a Rayls Private Network](https://docs.rayls.com/docs/operating-a-rayls-private-network), [Who sees what](https://docs.rayls.com/docs/enygma-privacy-and-auditing), [Auditor Explorer](https://docs.rayls.com/docs/private-network-auditor-explorer). The exact [Auditing URL](https://docs.rayls.com/docs/auditing) is retained in the source register with a documented snapshot conflict (ST7-R16), not treated as a stale source or sole support for current model claims. Source-code cross-checks: pinned contracts and setup-task files in the source register.

### 3.1A Documentation route/version reconciliation for `/docs/auditing`

The exact URL `https://docs.rayls.com/docs/auditing` must not be labelled stale solely on the reviewer retrieval. The user reports a direct browser inspection on 4 December 2026 showing the current ML-KEM-768, operator-owned audit key, governance listener decryption, and no scoped/separate auditor model. However, the reviewer web retrieval of that exact URL returned a legacy “Auditing with Rayls Private Subnets” passage describing a Governor-assigned Auditor and Diffie–Hellman key exchange (retrieved lines 138–147); the tool labelled the page as crawled 9 months ago, while the page footer says “Updated 4 months ago”. A direct origin fetch from the reviewer container failed DNS resolution.

Separate, currently indexed official Rayls pages support the current model: [Operating a Rayls Private Network](https://docs.rayls.com/docs/operating-a-rayls-private-network), [Who sees what: privacy and oversight](https://docs.rayls.com/docs/enygma-privacy-and-auditing), and [Private Network roles](https://docs.rayls.com/docs/private-network-roles). These pages describe ML-KEM-768 operator key custody, CTS view-key escrow, governance-listener decryption, no separate auditor key, and the difference between operator and Hub-validator/member visibility.

The available evidence cannot decide whether the exact `/docs/auditing` origin content changed, the reviewer crawler is stale, the URL resolves differently by redirect/cache, or another page-version mismatch exists. This is recorded as `UNKNOWN` under `ST7-R16`. The exact URL is preserved as a source locator with both observations; current claims rely on the currently indexed related pages, not on the older reviewer snapshot. No claim is promoted to runtime-verified by this reconciliation.

### 3.2 Operator visibility: documented flow

The current Rayls role documentation states:

1. Operator governance services hold the network view secret key using **ML-KEM-768**.
2. At participant registration, the participant's CTS encrypts the participant view private key to the operator's view public key; the docs say registration cannot complete without this step.
3. The governance listener holds the matching operator secret key, decrypts the participant view keys, recovers the participant-pair shared secrets, and decrypts Hub network traffic.
4. Documented decrypted content includes every token transfer and arbitrary message relayed through the Hub (including sender, receiver and amount); every Enygma transfer; and DvP terms.
5. The view keys are read-only: they cannot sign or spend funds. Spending requires the institution's spend key, which stays in its own key service.
6. Activity that remains inside one institution's Sovereign chain and never crosses the Hub is not visible to the Private Network operator under the documentation's model.

These are `OFFICIAL_CLAIM` statements from the current Rayls docs. The pinned public contract source separately shows an `AuditInfoData` structure containing a view public key, encrypted view private key, MAC and block number, and an `AuditManagerV1.setAuditInfo` path storing those fields. That is a `SOURCE_OBSERVATION` of a storage/API structure only; it does **not** independently verify ML-KEM-768 key generation, encryption, decryption, secret-key custody, listener operation, or a live deployment.

### 3.3 Hub validator visibility versus operator governance visibility

Do not write “Hub validators can read all plaintext” based on the operator-view documentation. The current Enygma “Who sees what” table makes a narrower, explicit statement about Hub validators and network members:

- They can see which participants (up to six) were included in each Enygma transaction, commitments, nullifiers, encrypted messages, token and time, and the amount and participant of every mint and burn.
- They cannot see Enygma transfer amounts, which of the other participants received value, or the wallet that sent the funds.

That is an `OFFICIAL_CLAIM` about the documented Enygma observer view. Do not generalize it to every arbitrary Hub-relayed message or assume that every validator has access to the operator's view key.

Separately, the current roles and operating-a-network pages assign the network view secret key and message-decryption workflow to the Private Network operator's governance services/listener. The Auditor Explorer then reads already-decrypted governance API data. Therefore the evidence distinguishes three layers: (1) Hub validators/members' documented ledger/Enygma view; (2) operator governance services' documented decryption capability; and (3) the Explorer's presentation of decrypted API data.

The high-level architecture page says the Hub does not see message contents. A Reddit thread carries a clarification attributed to a Rayls team/moderator: an individual Hub validator cannot decrypt Private Network traffic merely by participating in consensus. Decryption requires access to the operator ML-KEM-768 secret key, which the clarification says is configured within operator governance services rather than Hub validator nodes. The governance listener uses the network secret key to recover participant view keys and decrypt cross-network messages and Enygma transfers. Hub validators can observe on-chain metadata, cryptographic commitments, nullifiers and encrypted messages, but cannot independently decrypt confidential transfer details on that basis. The account identity behind the Reddit clarification has not been independently authenticated; the attribution is recorded as presented in the thread.

Pinned source-code observations are separate from that attributed statement: the governance listener decryptor at commit `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3` shows operator-key configuration, participant key recovery and payload decryption; the relayer source at commit `b01b427de4cfc2ac66e75eba0d5070b73a3b137c` shows message/Enygma encryption-decryption paths and participant view-private-key encryption for governance services. These are `SOURCE_OBSERVATION` only. Neither the thread nor source code establishes runtime behavior or the configuration of a named deployment, including actual key custody, process isolation, network/API ACLs or access to governance services/decrypted data.

Claim ledger: `ST7-R12` (`INFERENCE`), `ST7-R14` (`OFFICIAL_CLAIM`), `ST7-R15` (`OFFICIAL_CLAIM`), and `ST7-R17` (`UNKNOWN`).

### 3.4 Auditor Explorer exposure

The Auditor Explorer documentation states that the UI has no keys and performs no decryption; it reads `/audit/transactions` from the governance API after the listener has decrypted messages. The page says the Explorer has no login and no roles: anyone able to reach the UI or API can view every decrypted cross-chain transaction. Participants, auditors and regulators receive access through the operator; the current docs describe no scoped or partial view. Deployment-level access protection is therefore material and not established by the product page itself.

### 3.5 Rayls source-code observations and limits

At `raylsnetwork/rayls-sovereign-contracts` commit `ed8863885c8ed5d5d317d47a34c063907192687a`:

- `ParticipantStructs.sol` defines registry enum `PARTICIPANT`, `ISSUER`, `AUDITOR` and an `AuditInfoData` structure with `raylsViewPublicKey` and `encryptedRaylsViewPrivateKey` fields.
- `AuditManagerV1.sol` stores those fields through `setAuditInfo` when called by ParticipantStorage and returns stored audit data through `getAuditInfo`.
- `RaylsAccessManagerV1.sol` documents that each Privacy Node and each Private Network Hub deploys an independent manager.
- PNH role activation task registers `PRIVATE_NETWORK_OPERATOR` and `NETWORK_AUDITOR`, maps selected contract functions and sets `PRIVATE_NETWORK_OPERATOR` as administrator of `NETWORK_AUDITOR` (`ST7-R07-SRC`). This is a source observation of one setup script, not proof of all function mappings or deployed state.
- Sovereign role activation task registers `PRIVACY_NODE_OPERATOR`, `BANK_EMPLOYEE`, `AUDITOR` and `COMPLIANCE_OFFICER`; it maps selected functions and makes `PRIVACY_NODE_OPERATOR` administrator of `AUDITOR` (`ST7-R08-SRC`). The task does not establish a live on-chain role assignment.
- `rayls-sovereign-pnh-governance/cmd/listener/adapters/crypto/decryptor.go` at commit `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3` shows operator key import/config (lines 52–68), participant audit/shared-secret recovery (100–117), operator decapsulation/participant key recovery (146–188), and payload GCM decryption (271–300).
- `rayls-sovereign-relayer/cts/service/encrypt.go` at commit `b01b427de4cfc2ac66e75eba0d5070b73a3b137c` shows message encryption/decryption (lines 38–104, 114–136), Enygma encryption/decryption (139–172, 236–290), and participant view-private-key encryption for governance services (298–335).

These two files are `SOURCE_OBSERVATION` only. No build, execution, runtime, deployment configuration, process isolation, key custody, ACL or production conformance was tested. The Reddit team/moderator attribution remains unauthenticated independently.

The code observations align with the role distinction in the current docs, but no contract addresses, deployed bytecode, storage values, role assignments, service configuration or ML-KEM runtime behavior were examined for a customer deployment.

## 4. ZKsync Prividium — private Validium, Proxy RPC and bypass path

### 4.1 Official architecture claims

Current ZKsync documentation describes Prividium as a permissioned Validium with a private ZKsync Chain instance, its own sequencer and prover, transaction data/state stored off-chain, and state roots plus zero-knowledge proofs submitted to Ethereum. It describes Proxy RPC as the intended single interface, applying authentication and fine-grained permission checks before forwarding requests to the sequencer. These are `OFFICIAL_CLAIM` statements about the documented architecture, not independent observations of a named deployment.

### 4.2 Forced L1-to-L2 transaction exception

The current Proxy RPC documentation explicitly says forced transactions originating from Ethereum (L1) can bypass the Proxy RPC entirely. It identifies risks including arbitrary contract deployment, unauthorized writes and data leakage through blind attacks. L1-to-L2 transactions are not automatically disabled; operators may use transaction filtering to control forced-transaction behavior. This is a critical exception to the high-level “all interactions pass through the proxy” language in the architecture page. Keep both statements, and use the more specific bypass limitation in any threat model.

### 4.3 Source-code target modes

At `matter-labs/prividium-core` commit `657c40ca4ad5ec57e3e19eb1d02027d7448681c7`, `target-chain.ts` declares exactly two target types: `zksync-os` and `besu`. Its capability maps mark ZKsync system contracts, L1 settlement, sequencer callbacks and disclosure methods as true for `zksync-os` and false for `besu`. `supported-settings.ts` rejects environment settings that the selected target does not support. These are `SOURCE_OBSERVATION` statements about the public Core repository. They do not establish which backend a named production customer uses or feature parity across backends.

**Review result:** retain Prividium as a private-chain product stack and/or operating layer depending on selected target. Do not describe every Prividium configuration as the same ledger or feature set. A production instance's exact target, image/version, proxy exposure, forced-transaction policy, data stores and permissioning configuration remain `UNKNOWN` in this review.

## 5. Polygon CDK — configuration-specific privacy profiles

### 5.1 Current product documentation

Current Polygon CDK docs describe privacy as a spectrum, not a property common to every CDK chain. They list Sovereign, Validium and Private Validium modes and say CDK can run OP Stack with op-geth or op-reth, or Hyperledger Besu; CDK Besu is documented as Sovereign mode only. The CDK landing page also describes gated API/RPC access controls. These are vendor claims about product/configuration options.

### 5.2 OP Stack private Validium privacy configuration

The dedicated privacy-configuration page says its OP Stack private Validium mode keeps raw transaction batches in an AltDA server and publishes a Keccak256 commitment plus SP1 Hypercube validity proof to Ethereum. The page describes institution-operated infrastructure and also lists institution-operated, Conduit-managed and Gateway-managed deployment patterns; managed providers may operate the full stack, including the AltDA server. The actual service operator and data-custody boundary therefore must be identified per deployment. The page also describes gated RPC, permissioned explorers, sequencer policies and contract-level controls (some needing additional implementation). Data integrity is checked in the prover, while availability depends on the DA server/operator. AltDA is specific to this OP Stack configuration, not a universal CDK behavior.

### 5.3 CDK Besu is a different mode

The same official documentation says CDK Besu posts no transaction data to L1, keeps state on operator QBFT validators and uses Agglayer pessimistic proofs for bridge security, not a validity proof of the chain's state transitions. CDK Besu chains are limited to Sovereign mode. Do not equate this model with OP Stack private Validium, or generalize the OP Stack privacy claims to all CDK chains.

### 5.4 Source and deployment gap

Stage 6 source work inspected the archived legacy CDK repository, the `cdk-op-reth` runbook and Kurtosis dev/test sources. The legacy `0xPolygon/cdk` repository describes its old CDK node/Validium stack as retired; the current `cdk-op-reth` runbook documents OP Stack/Agglayer deployment paths and its OP-Succinct path as FEP-specific at the inspected commit; the Kurtosis package says it is for development/testing only. These observations do not map the current May/December privacy configuration to an exact maintained release and do not prove a named institutional production deployment. Preserve that gap as `UNKNOWN`, not as proof that no implementation or customer exists.

### 5.5 Experimental status, operational availability and implementation limits

The current Polygon privacy page marks OP Succinct AltDA as **experimental**. It says configuration keys, feature flags and on-disk artifacts may change without notice, and advises pinning specific versions for production deployments. This is a current `OFFICIAL_CLAIM` about the documented mode's maturity; no exact deployed release was qualified in this review.

The page distinguishes data integrity from data availability. The prover checks retrieved data against the on-chain Keccak256 commitment, but the DA server must still serve the data. If the server loses or refuses the data for a commitment, no proof can be produced for the affected range, and the page says there is no recovery path past a missing commitment. Redundancy, backup, access control and availability/censorship-resistance operations remain the operator's responsibility.

The same page lists additional implementation limits: only Keccak256 commitments are currently accepted; the HTTP fetch timeout is hardcoded at 30 seconds; the AltDA server itself, generic-commitment encoding and on-chain DA challenge/bonding logic are outside OP Succinct. The docs list institution-operated, Conduit-managed and Gateway-managed deployment options, so the entity responsible for operating the AltDA server must be established for each actual deployment.

These statements are `OFFICIAL_CLAIM`, not an operational test. No DA server was deployed, no outage/recovery behavior was tested, and no specific production version or provider-managed data-custody arrangement was inspected. See `ST7-PC06`–`ST7-PC09` and the updated `S7-POLYGON-PRIVACY` source locator.

## 6. Avalanche L1 — three distinct control surfaces

### 6.1 Validator visibility (P2P block-content exposure)

Avalanche's current L1 configuration documentation says subnets are public by default, `validatorOnly` defaults to `false`, and a node configured with `validatorOnly=true` does not expose subnet blockchain contents to non-validator peers over P2P. The setting is node-specific; every validator must use it to create the documented full private subnet. `allowedNodes` can explicitly permit named non-validator NodeIDs to sync, and each validator needs consistent configuration. These are `OFFICIAL_CLAIM` statements about the available configuration; no specific live L1's validator configs were inspected.

### 6.2 Transaction submission permissioning

Avalanche documents a separate Transaction AllowList precompile that controls which addresses may submit transactions. Its genesis config key is `txAllowListConfig`. This does not mean that validator visibility control automatically restricts transaction submission; they are separate mechanisms.

### 6.3 Contract deployment permissioning

A separate Contract Deployer AllowList precompile controls which addresses may deploy smart contracts, using `contractDeployerAllowListConfig`. This is separate from both validator visibility and transaction submission. A permitted address may be allowed to submit transactions but not deploy contracts depending on these configurations.

### 6.4 Source observations and gaps

At AvalancheGo commit `6a38cfc220d22754ac3b2503d988c7a206ae5a5c`, the Subnet-EVM repository README under `graft/subnet-evm` says Subnet-EVM implements EVM, runs as a separate process communicating with AvalancheGo over local gRPC, and supports Cancun but not Pectra in the inspected README. Source files for `txallowlist` and `deployerallowlist` expose separate stateful precompiles and role get/set helpers. These are `SOURCE_OBSERVATION` statements, not EVM conformance tests or proof of a deployed network's plugin/configuration.

**Review result:** For a concrete Avalanche L1, inspect all validator configs for `validatorOnly` and `allowedNodes`, the enabled transaction allowlist, the enabled deployer allowlist, VM ID/plugin version, governance, and actual reader/RPC exposure. None of these deployment-level checks is completed here.

## 7. Hyperledger Besu — client and locally scoped permissioning

Current Besu documentation describes node permissioning and account permissioning. It explicitly warns that P2P permissioning enforces rules on nodes an operator controls and requires participants to cooperate; a non-cooperating node can choose not to follow the policy. It also says local permissioning applies to the individual node and does not enforce the same rule on blocks produced by other nodes. Account permissioning supports onboarding, suspension and restrictions on account actions, but the actual network-wide enforcement depends on coordinated participant configuration and governance.

The pinned Besu `26.11.3` source README identifies Besu as an Apache-2.0 licensed, Mainnet-compatible Ethereum client written in Java. This supports classifying Besu as `CLIENT_SOFTWARE`, not as a distinct network product. No concrete multi-node Besu private network, coordinated ACL, consensus topology, RPC boundary, account policy or operator deployment was inspected.

## 8. Cross-architecture access/visibility comparison

See `analysis/access-visibility-matrix-stage7-2026-12-03.csv` for the row-by-row matrix. The following controls must remain separate:

| Candidate | Read/visibility boundary | Submission/deployment boundary | Important bypass or limit | Evidence class |
|---|---|---|---|---|
| Rayls | Hub validators see metadata, commitments, nullifiers and encrypted messages; attributed team/moderator clarification says consensus participation alone does not grant decryption; operator governance listener decrypts Hub-crossing messages and Enygma transfers | Hub and Sovereign have independent chain-specific AccessManagers | Deployment-specific key custody, process isolation, network/API ACLs and access to governance services/decrypted data remain `UNKNOWN` (ST7-R17); Explorer exposes decrypted API output if reachable | Docs and Reddit clarification: `OFFICIAL_CLAIM`; pinned governance/relayer code: `SOURCE_OBSERVATION`; deployment conformity: `UNKNOWN` |
| Prividium | Off-chain Validium data; Proxy RPC identity/function authorization | Proxy RPC permissions; separate forced L1 route can bypass | Forced L1-to-L2 transactions can bypass Proxy RPC | Docs: `OFFICIAL_CLAIM`; Core adapters: `SOURCE_OBSERVATION` |
| Polygon CDK | OP Stack private Validium data sits with an AltDA server; operator may be institution or managed provider; CDK Besu state sits on QBFT validators | Gated RPC, sequencer policies and optional contract ACL depend on mode/implementation | AltDA is marked experimental; missing data can halt proof production with no documented recovery path; version pinning required | Docs: `OFFICIAL_CLAIM`; source/runbooks: `SOURCE_OBSERVATION`; deployment maturity/version: `UNKNOWN` |
| Avalanche L1 | `validatorOnly`/`allowedNodes` determine P2P block-content exposure | Transaction AllowList and Contract Deployer AllowList are separate | Public by default; all validator node configs matter | Docs: `OFFICIAL_CLAIM`; precompile source: `SOURCE_OBSERVATION` |
| Besu | Node permissioning only controls the operator's own node unless coordinated | Account permissioning and network-wide policy require participant coordination | Local rules are not automatically enforced by other nodes | Docs: `OFFICIAL_CLAIM`; client README: `SOURCE_OBSERVATION` |

## 9. Claim status summary

The claim ledger is the authoritative row-by-row record. Its important status groups are:

- Rayls operator read scope, ML-KEM-768 escrow model, read-only view keys and Auditor Explorer behavior: `OFFICIAL_CLAIM`; Enygma Hub validator/member visibility: `OFFICIAL_CLAIM`; the attributed team/moderator clarification that consensus participation alone does not grant an individual Hub validator decryption capability: `OFFICIAL_CLAIM` (ST7-R15; Reddit account identity not independently authenticated).
- Rayls governance-listener decryptor and relayer encryption/decryption paths at pinned commits: `SOURCE_OBSERVATION` only; no build, runtime or deployment conformance testing. Contract data structure, storage path, independent AccessManager declaration and role setup tasks also remain `SOURCE_OBSERVATION`; ST7-R07 and ST7-R08 are documentation-only `OFFICIAL_CLAIM` rows, with their task-script findings separated as ST7-R07-SRC and ST7-R08-SRC.
- Named-deployment key custody, governance/validator process isolation, network/API ACLs, and access to governance services or decrypted data: `UNKNOWN` (ST7-R17).
- Exact `/docs/auditing` route/version identity: `UNKNOWN` (ST7-R16); no origin snapshot or runtime fact inferred.
- Prividium architecture and forced L1 bypass: `OFFICIAL_CLAIM`; two target types and their capability differences: `SOURCE_OBSERVATION`.
- Polygon privacy modes, OP Stack Validium, managed/institution AltDA deployment patterns, AltDA experimental status, availability/recovery limits and CDK Besu differences: `OFFICIAL_CLAIM`; repo lifecycle and dev/test scope: `SOURCE_OBSERVATION`; exact maintained implementation mapping and named production deployment: `UNKNOWN`.
- Avalanche validatorOnly, allowedNodes, transaction allowlist and deployer allowlist behavior: `OFFICIAL_CLAIM`; precompile implementation and Subnet-EVM README compatibility: `SOURCE_OBSERVATION`.
- Besu permissioning scope: `OFFICIAL_CLAIM`; client classification from README: `SOURCE_OBSERVATION`.
- Named current production deployment settings for all five candidates: `UNKNOWN` in this review.

## 10. Open items before Stage 7 closure

1. **Rayls:** obtain/inspect an authorized named deployment's governance listener configuration, ML-KEM key custody, CTS key-encryption path and actual role assignments; verify whether Explorer/API are protected by external authentication/network controls. No live service or deployment inspected.
2. **Prividium:** tie a named instance to exact target (`zksync-os` or `besu`), runtime version/image, proxy exposure, L1 forced-transaction filter and off-chain database/DA controls.
3. **Polygon CDK:** identify the exact OP Succinct/AltDA versions and actual AltDA operator for any named deployment; inspect version pinning, server redundancy, backup/restore, data-retention, access control, failover and recovery behavior. Do not infer from legacy CDK or dev/test Kurtosis. The current docs mark the mode experimental and state no recovery path past missing commitment data.
4. **Avalanche:** inspect a named L1's VM/plugin, all validators' `validatorOnly`/`allowedNodes`, and genesis/state of both allowlist precompiles.
5. **Besu:** inspect a concrete network's node configs, account permissioning, coordinated enforcement, consensus and publicly reachable RPC surfaces.
6. **Cross-cutting:** obtain independent deployment evidence for any claim of `NAMED_PRODUCTION_DEPLOYMENT`; none is established in this pack.
7. **Rayls deployment conformity:** the architecture-level statement that individual Hub validators cannot decrypt traffic merely by participating in consensus is an attributed `OFFICIAL_CLAIM` in ST7-R15; retain `UNKNOWN` only for named-deployment key custody, governance/validator process isolation, network/API ACLs, and access to governance services or decrypted data (ST7-R17).

## 11. Stage 7 disposition

**Stage 7 is CLOSED at the accepted documentation/source-review scope as of 5 December 2026, following explicit user sign-off.** The `/docs/auditing` route/version discrepancy remains explicitly unresolved (ST7-R16), not mislabelled as a stale source. ST7-R15 records the Reddit clarification attributed to a Rayls team/moderator as an architecture-level `OFFICIAL_CLAIM`; the account identity is not independently authenticated. Pinned governance-listener and relayer code remain `SOURCE_OBSERVATION`, not runtime proof. ST7-R17 retains `UNKNOWN` for named-deployment key custody, process isolation, network/API ACLs, and access to governance services or decrypted data. The five provider deployment configurations remain unverified, and no candidate is assigned a named production deployment from this evidence. Closure does not resolve these residual items or authorize Stage 8. **Stage 8 remains HELD.**

## 12. Stage 7 files

- `research/stage7-architecture-access-boundary-review-2026-12-03.md`
- `analysis/access-visibility-matrix-stage7-2026-12-03.csv`
- `analysis/claim-ledger-stage7-2026-12-03.csv`
- `sources/source-register-stage7-2026-12-03.csv`

The companion Public Chain RPC JSON is a separate Stage 6 evidence artefact and is copied unchanged in the correction bundle; it is not used as proof of private Sovereign runtime. No Stage 4, Stage 5, Stage 6 or Discovery Batch 1 file is overwritten or deleted by this review.

## 13. Accepted Stage 7 closure scope — documentation/source review

**Scope decision:** On 5 December 2026, the user accepted closure at the documentation/source-review level rather than requiring named-production-deployment verification as a Stage 7 exit condition. This changes the closure standard; it does not change the evidence status of any unresolved proposition.

The four separately recorded Stage 7 addenda have now been integrated into this review's central evidence records:

- Governance API and CTS access boundary.
- CTS deployment, signing authorization, and client access boundary.
- CTS key material and RPC access boundary.
- Governance view-key and configuration boundary.

The central claim ledger records these findings as new claims **ST7-API-001; ST7-CTS-001–ST7-CTS-010; ST7-GOV-001–ST7-GOV-005**. Source-code observations remain `SOURCE_OBSERVATION`; conditional interpretations remain `INFERENCE`. No source-only finding is promoted to runtime verification.

### 13.1 Revised treatment of the original open deployment checks

Under the accepted scope, the named-deployment checks listed in Section 10 for Rayls, Prividium, Polygon CDK, Avalanche L1, Besu and cross-cutting production evidence are retained as **residual UNKNOWN / future deployment-verification work**. They are no longer required to close this documentation/source-review stage. No named production deployment is claimed or implied.

The same residual treatment applies to:

- **ST7-R16:** the exact `/docs/auditing` route/version discrepancy remains unresolved. It is not labelled stale.
- **ST7-R17:** named-deployment ML-KEM key custody, Governance/Hub process isolation, network/API ACLs, and access to Governance services or decrypted data remain UNKNOWN.
- **ST7-P05:** Prividium's exact target/runtime and named deployment configuration remain UNKNOWN.
- **ST7-PC05:** the current Polygon OP Stack private Validium/AltDA documentation is not mapped to an exact maintained release and named production deployment in this evidence set.

Residual UNKNOWN means the checked documentation/source set does not establish the proposition. It is not a pass, a negative finding, or proof that the deployment/configuration does not exist.

### 13.2 What this review does and does not establish

This review now includes documentation and pinned source observations about:

- Rayls operator governance view-key flow and the attributed Hub-validator decryption boundary;
- CTS transport, RPC responses, key-material return paths, and distinctions between on-chain signing authorization and RPC caller authorization;
- Governance API route middleware as observed in the source router;
- Governance Listener use of the operator ML-KEM key and participant view-key material;
- configuration sharing and development Compose behavior; and
- provider-specific architecture and configuration distinctions already recorded in the original Stage 7 review.

It does **not** establish production internet exposure, unauthorized RPC access, compromise, production key leakage, cryptographic correctness, deployed runtime behavior, or the security posture of any named customer deployment. No live service, production environment, private key, certificate private key, customer payload, or secret value was accessed.

### 13.3 Revised exit criteria

The following Stage 7 closure criteria were satisfied by the integrated evidence package and final machine validation; explicit user sign-off was received on 5 December 2026:

1. The four Stage 7 addenda are represented in the central claim ledger, access-visibility matrix, and source register.
2. Every added claim has a source ID, exact pinned source revision/path, evidence class, and explicit limitation.
3. Claim/source and matrix/claim references resolve; duplicate IDs and CSV schema errors are absent.
4. The validation summary and SHA-256 manifest are refreshed and independently checked against the committed file contents.
5. The Final Closure Checklist identifies residual UNKNOWNs and confirms the accepted documentation/source-review scope.
6. The user has reviewed the completed package and explicitly signed off on closing Stage 7.

**Current disposition:** Stage 7 is CLOSED at the accepted documentation/source-review scope as of 5 December 2026. Residual UNKNOWN items remain unresolved and are not converted to PASS. Stage 8 remains HELD; this sign-off does not authorize Stage 8 work.

## 13. Accepted Stage 7 closure scope — documentation/source review

**Scope decision:** On 5 December 2026, the user accepted closure at the documentation/source-review level rather than requiring named-production-deployment verification as a Stage 7 exit condition. This changes the closure standard; it does not change the evidence status of any unresolved proposition.

The four separately recorded Stage 7 addenda have now been integrated into the central evidence records:

- Governance API and CTS access-boundary review.
- CTS deployment, signing authorization, and client access-boundary review.
- CTS key-material and RPC-response review.
- Governance view-key and configuration-boundary review.

The central claim ledger now includes **ST7-API-001; ST7-CTS-001–ST7-CTS-010; and ST7-GOV-001–ST7-GOV-005**. The access-visibility matrix and source register include the corresponding actor/control surfaces and pinned source records. Source observations remain `SOURCE_OBSERVATION`; conditional interpretations remain `INFERENCE`. No source-only finding is promoted to runtime verification.

### 13.1 Revised treatment of the original open deployment checks

Under the accepted scope, the named-deployment checks listed in Section 10 for Rayls, Prividium, Polygon CDK, Avalanche L1, Besu and cross-cutting production evidence are retained as **residual UNKNOWN / future deployment-verification work**. They are no longer required to close this documentation/source-review stage. No named production deployment is claimed or implied.

The same residual treatment applies to:

- **ST7-R16:** the exact `/docs/auditing` route/version discrepancy remains unresolved. It is not labelled stale.
- **ST7-R17:** named-deployment ML-KEM key custody, Governance/Hub process isolation, network/API ACLs, and access to Governance services or decrypted data remain UNKNOWN.
- **ST7-P05:** Prividium's exact target/runtime and named deployment configuration remain UNKNOWN.
- **ST7-PC05:** the current Polygon OP Stack private Validium/AltDA documentation is not mapped to an exact maintained release and named production deployment in this evidence set.

Residual UNKNOWN means the reviewed documentation/source set does not establish the proposition. It is not a pass, a negative finding, or proof that the deployment/configuration does not exist.

### 13.2 Review boundary

This review includes source observations about CTS transport, RPC response material, Governance API route registration, Governance Listener key handling, shared configuration structures, and development Compose settings. It does **not** establish production internet exposure, unauthorized RPC access, compromise, production key leakage, cryptographic correctness, deployed runtime behavior, or the security posture of any named customer deployment.

No live service, production environment, private key, certificate private key, customer payload, or secret value was accessed.

### 13.3 Revised exit criteria

The following Stage 7 closure criteria were satisfied by the integrated evidence package and final machine validation; explicit user sign-off was received on 5 December 2026:

1. The four Stage 7 addenda are represented in the central claim ledger, access-visibility matrix, and source register.
2. Every added claim has a source ID, exact pinned source revision/path, evidence class, and explicit limitation.
3. Claim/source and matrix/claim references resolve; duplicate IDs and CSV schema errors are absent.
4. The validation summary and SHA-256 manifest are refreshed and checked against committed file contents.
5. The Final Closure Checklist records residual UNKNOWNs and the accepted documentation/source-review scope.
6. The user has reviewed the completed package and explicitly signed off on closing Stage 7.

**Current disposition:** Stage 7 is CLOSED at the accepted documentation/source-review scope as of 5 December 2026. Residual UNKNOWN items remain unresolved and are not converted to PASS. Stage 8 remains HELD; this sign-off does not authorize Stage 8 work.
