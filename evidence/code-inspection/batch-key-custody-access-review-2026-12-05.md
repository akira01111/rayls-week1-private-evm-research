# Batch Source Review — Key Custody and Auditor Access Boundary

**Project:** Rayls Deep Answer — Week 1  
**Research question:** What is a private EVM blockchain, and who offers one?  
**Review date:** 5 December 2026 (Asia/Jakarta)  
**Review type:** Read-only source inspection  
**Decision impact:** Strengthens the source-level architecture record; does not resolve production deployment conformity.

## 1. Scope and exact revisions

This review follows the 5 December Batch Verification Plan and inspects three named Rayls repositories at the exact pinned commits:

| Repository | Pinned revision | Commit subject |
|---|---|---|
| [rayls-sovereign-pnh-governance](https://github.com/raylsnetwork/rayls-sovereign-pnh-governance/tree/2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3) | `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3` | Initial public release |
| [rayls-sovereign-relayer](https://github.com/raylsnetwork/rayls-sovereign-relayer/tree/b01b427de4cfc2ac66e75eba0d5070b73a3b137c) | `b01b427de4cfc2ac66e75eba0d5070b73a3b137c` | fix: Addressing security report issues (#9) |
| [rayls-sovereign-contracts](https://github.com/raylsnetwork/rayls-sovereign-contracts/tree/ed8863885c8ed5d5d317d47a34c063907192687a) | `ed8863885c8ed5d5d317d47a34c063907192687a` | fix: Addressing security report issues (#8) |

The revisions returned by GitHub matched the three SHAs supplied in the plan. The review used read-only file retrieval. No repository source was executed and no tests were run.

## 2. Key findings

### BV-KEY-001 — Governance listener operator decryption path

**Classification: SOURCE_OBSERVATION**

The governance configuration maps `PNH_RAYLS_VIEW_SECRET_KEY` to `PrivateHub.RaylsViewSecretKey`. The example environment file lists this secret separately from `PNH_PRIVATE_KEY` and the public view key.

In the listener decryptor, `getOperatorDK` imports the configured value as an ML-KEM-768 decapsulation key once, using `sync.Once`, and retains the key object in the Decryptor instance. `GatherParticipantsData` reads the ParticipantStorage batch data and key agreements directed at the operator chain ID. `processAuditEntry` decapsulates the operator-directed key agreement ciphertext, verifies/decrypts the encrypted participant view private key, and reconstructs the participant decapsulation key. The decryptor then processes participant-to-participant agreements and stores recovered participant key bytes and shared-secret material in its in-memory data structure.

The listener application constructs the Decryptor and calls `GatherParticipantsData` during `Run` startup; the resulting `pnData` is passed into the event handlers.

**What this supports:** the pinned source implements an operator-side path that can recover participant view private keys and pairwise secrets for the listener's payload-decryption routines.

**What this does not support:** it does not prove that only one production process or one authorized operator can access the secret, that validators cannot access the process or memory, or that the deployment enforces network/API isolation.

Primary source paths:

- [Governance config](https://github.com/raylsnetwork/rayls-sovereign-pnh-governance/blob/2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3/config/config.go#L15-L24)
- [Example environment](https://github.com/raylsnetwork/rayls-sovereign-pnh-governance/blob/2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3/.env.docker.example#L6-L17)
- [Decryptor key import and caching](https://github.com/raylsnetwork/rayls-sovereign-pnh-governance/blob/2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3/cmd/listener/adapters/crypto/decryptor.go#L25-L64)
- [Gather participant data and operator key agreements](https://github.com/raylsnetwork/rayls-sovereign-pnh-governance/blob/2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3/cmd/listener/adapters/crypto/decryptor.go#L66-L141)
- [Recover participant key material and pairwise secrets](https://github.com/raylsnetwork/rayls-sovereign-pnh-governance/blob/2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3/cmd/listener/adapters/crypto/decryptor.go#L146-L260)
- [Listener startup wiring](https://github.com/raylsnetwork/rayls-sovereign-pnh-governance/blob/2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3/cmd/listener/app/app.go#L28-L82)

### BV-KEY-002 — Participant view-key lifecycle and operator audit copy

**Classification: SOURCE_OBSERVATION**

The CTS creates ML-KEM view-key pairs. `KeysService.CreateRaylsViewKeyPair` encrypts the private key using the selected Encryptor and persists the encrypted pair through the Rayls view-key repository. The database repository stores `encrypted_secret_key` and `public_key`.

The participant registrar registers the participant view public key in ParticipantStorage. It then generates key-agreement ciphertexts using peer view public keys, submits those ciphertexts to ParticipantStorage, and stores the corresponding shared secrets locally through the CTS key service.

For the operator audit record, the registrar retrieves the VEN operator chain information and calls `EncryptPrivateKey`. That method retrieves the participant's private view key and the shared secret associated with the operator chain, derives a symmetric key, JSON-encodes the private-key bytes, encrypts them with AES-GCM, computes a KMAC, and returns the public key, ciphertext, MAC and initial block for registration.

**What this supports:** source describes local encrypted persistence of the participant key and a separate encrypted copy prepared for the operator's audit path.

**What this does not support:** it does not prove the configured KMS, database security, IAM policy, service identity, or actual registration success in a named deployment.

Primary source paths:

- [CTS key generation, persistence and retrieval](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/service/keys.go#L85-L180)
- [Participant public-key registration](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/keymanager/participantregistrar.go#L176-L217)
- [Participant key-agreement flow](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/keymanager/participantregistrar.go#L218-L319)
- [Operator audit-info registration](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/keymanager/participantregistrar.go#L320-L350)
- [Encrypt participant private key for operator](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/service/encrypt.go#L298-L345)
- [Encrypted key data model](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/domain/rayls_view_keys.go#L1-L58)
- [Database repository](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/repo/rayls_view_keys.go#L33-L118)

### BV-KEY-003 — CTS at-rest encryptor mode is configurable

**Classification: SOURCE_OBSERVATION**

The CTS configuration accepts `CTS_ENCRYPTORSERVICE` values `plaintext`, `aws` or `gcp`. The factory selects the matching implementation. The plaintext implementation returns bytes unchanged; the AWS and GCP implementations call their respective KMS Encrypt/Decrypt APIs. The view-key service uses this configured Encryptor for private-key persistence and retrieval.

**Required wording:** do not state that every CTS deployment uses cloud KMS encryption at rest. The source supports several modes, including plaintext. The active mode and its KMS identity/policy are deployment-specific and remain unknown.

Sources:

- [CTS configuration](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/config/config.go#L10-L49)
- [Encryptor factory](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/crypto/factory.go#L20-L125)
- [Plaintext implementation](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/crypto/plaintext.go#L1-L20)
- [AWS KMS implementation](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/crypto/aws.go#L20-L95)
- [GCP KMS implementation](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/crypto/gcp.go#L20-L110)

### BV-CON-001 — ParticipantStorage exposes public view getters for audit and key-agreement records

**Classification: SOURCE_OBSERVATION**

The pinned `ParticipantStorageV1` contract declares `getAuditInfo`, `getChainViewData`, `getKeyAgreements`, and `getParticipantDataBatch` as `external view` functions without the `restricted` modifier. Their corresponding write functions include `restricted`.

The AuditManager module stores the participant view public key, encrypted participant private key, MAC and block number in audit records, and exposes view methods for audit info, chain view data, key agreements and the participant-data batch.

**Interpretation:** the cited Solidity getters are not protected by a Solidity-level auditor role. An RPC caller who can reach the contract endpoint can call these views and retrieve the stored records. The source exposes encrypted key material and metadata; it does not expose the plaintext participant private key through these getters.

**Limitations:** actual RPC reachability, private-network membership and API/network ACLs are not established by the Solidity declarations. Reading ciphertext does not itself confer the ability to decrypt it.

Sources:

- [ParticipantStorage setters and getters](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/src/privateHub/ParticipantStorage/ParticipantStorageV1.sol#L136-L219)
- [AuditManager audit-info storage and getter](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/src/privateHub/ParticipantStorage/modules/AuditManager/AuditManagerV1.sol#L29-L125)
- [AuditManager chain-view getter](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/src/privateHub/ParticipantStorage/modules/AuditManager/AuditManagerV1.sol#L130-L163)
- [AuditManager key agreements and bulk getter](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/src/privateHub/ParticipantStorage/modules/AuditManager/AuditManagerV1.sol#L168-L285)

### BV-CON-002 — NETWORK_AUDITOR is not the operator decryption key

**Classification: SOURCE_OBSERVATION**

The PNH business-role activation task registers `PRIVATE_NETWORK_OPERATOR`, `NETWORK_AUDITOR`, `COMPLIANCE_OFFICER` and `TOKEN_MANAGER`. It sets `PRIVATE_NETWORK_OPERATOR` as the admin role for `NETWORK_AUDITOR`, `COMPLIANCE_OFFICER` and `TOKEN_MANAGER`; ADMIN_ROLE is configured as guardian of PRIVATE_NETWORK_OPERATOR.

In that task's explicit function mappings, participant-management operations are mapped to PRIVATE_NETWORK_OPERATOR, and token freeze/unfreeze to COMPLIANCE_OFFICER. The task does not map the cited ParticipantStorage getters to NETWORK_AUDITOR. Those getters are already declared as unrestricted external view functions in the pinned Solidity source.

The governance decryptor uses `PNH_RAYLS_VIEW_SECRET_KEY` directly and does not query NETWORK_AUDITOR membership in the reviewed decryption path. The role task also prints a separate next step to grant PRIVATE_NETWORK_OPERATOR to an account; its source does not establish that a particular auditor account was granted a role on a live deployment.

**Conclusion boundary:** do not equate the NETWORK_AUDITOR business role with possession of the operator ML-KEM secret or automatic access to decrypted payloads.

Sources:

- [Business-role activation and role hierarchy](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/hardhat/tasks/interact/access-control/activate-business-roles-pnh.ts#L43-L95)
- [Function mappings and role hierarchy](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/hardhat/tasks/interact/access-control/activate-business-roles-pnh.ts#L118-L188)
- [Task summary and next steps](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/hardhat/tasks/interact/access-control/activate-business-roles-pnh.ts#L224-L253)
- [AccessManager ADMIN bypass and selector authorization](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/src/privateHub/AccessControl/libraries/AccessManagerAuthLib.sol#L18-L85)
- [ParticipantStorage view methods](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/src/privateHub/ParticipantStorage/ParticipantStorageV1.sol#L177-L219)

### BV-KEY-004 — PNH deployment task prints the operator view secret in its configuration output

**Classification: SOURCE_OBSERVATION**

The pinned `deploy:private-hub` task builds a `governanceConfig` environment block that interpolates `raylsViewSecretKey` into `PNH_RAYLS_VIEW_SECRET_KEY`. It then logs the entire governanceConfig block to stdout. The task calls `printDeploymentConfig` with the in-memory secret variable.

This is a source-level secret-handling concern for terminal capture, CI logs, session recording and copied deployment notes. **No actual secret value was read, executed, or stored in this research record.**

Sources:

- [Key material initialization in deploy task](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/hardhat/tasks/deploy/private-hub.ts#L65-L85)
- [Deployment task calls printDeploymentConfig](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/hardhat/tasks/deploy/private-hub.ts#L460-L475)
- [Configuration output includes PNH_RAYLS_VIEW_SECRET_KEY](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/hardhat/tasks/deploy/private-hub.ts#L701-L742)

**Next question:** can Rayls provide a sanitized deployment procedure that avoids printing the raw operator secret into shared or retained logs?

## 3. Test inventory

The pinned trees contain the following relevant test files. They were **found but not executed** in this source-review batch:

| Repository | Test file | Status |
|---|---|---|
| Governance | `cmd/listener/adapters/crypto/decryptor_test.go` | Found; not executed |
| Relayer | `cts/keymanager/participantregistrar_test.go` | Found; not executed |
| Relayer | `cts/service/encrypt_test.go` | Found; not executed |
| Contracts | `src/test/unit/access-control/ParticipantStorageV1_Governance_Access.t.sol` | Found; not executed |
| Contracts | `src/test/unit/access-control/RaylsAccessManagerV1.t.sol` | Found; not executed |

The ParticipantStorage access test source includes negative checks for unauthorized callers attempting restricted write functions such as `setAuditInfo`. That is source-level test inventory only; it is not a test result from this review.

## 4. Batch status after this source review

| Workstream | Current status |
|---|---|
| A. Operator key custody | Source path confirmed; production custody and access controls unknown |
| B. Governance/validator separation | Unknown for a named deployment |
| C. Participant key recovery | Source path confirmed; KMS mode and deployed ACLs unknown |
| D. Auditor authorization | Source role/getter distinction documented; live role state and service/API behavior unknown |
| E. Test coverage | Relevant files located; tests not executed |

ST7-R15 remains **OFFICIAL_CLAIM** unless genuinely new contradictory evidence appears. ST7-R17 and ST7-R16 remain **UNKNOWN**. This review does not resolve deployment conformity or the auditing documentation discrepancy.

## 5. Moderator questions retained from the plan

1. For a production deployment that can be discussed publicly, is the operator ML-KEM secret confined to governance services, and what controls separate those services from Hub validator processes?
2. Can Rayls share a public or sanitized reference describing network/API ACLs, service credentials, and which components can access governance services or decrypted payloads?
3. Can Rayls clarify how the scoped auditor-view-key language relates to the network-wide operator audit path, and which current document/version should researchers cite?

## 6. Safety and reproducibility

- Read-only source inspection only.
- No tests, builds, deployments or transactions were run in the three reviewed repositories.
- No upstream source files were modified.
- No private-key values, credentials or customer payloads were copied into this record.
- All findings are scoped to the exact commits listed in Section 1.
- The current production deployment remains uninspected.

