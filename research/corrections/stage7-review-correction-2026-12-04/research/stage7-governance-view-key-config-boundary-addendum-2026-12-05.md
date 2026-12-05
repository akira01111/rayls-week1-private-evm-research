# Stage 7 — Governance View-Key and Configuration-Boundary Addendum

**Review date:** 5 December 2026 (Asia/Jakarta)  
**Record type:** Additive source-observation addendum  
**Research repository:** `akira01111/rayls-week1-private-evm-research`  
**Target branch:** `stage7-correction-integration-2026-12-04`  
**Governance source repository:** `raylsnetwork/rayls-sovereign-pnh-governance`  
**Pinned Governance commit:** `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3`

## 1. Purpose and disposition

This addendum records a read-only source review of the Governance listener's ML-KEM view-key handling and the configuration objects loaded by the Governance Listener, API, and Flagger services.

It supplements the existing Stage 7 architecture/access-boundary review and the separate Governance API/CTS access-boundary addendum. It does not replace or edit the seven previously integrated Stage 7 correction artefacts.

The review was performed against the pinned Governance source commit listed above. The local source checkout was verified at that commit with a clean working tree. The source files listed in the provenance section were also retrieved from that immutable Git commit for blob identification.

**No runtime or deployment-level secret exposure is established by this addendum.** The actual `.env.docker` file was not present in the inspected workspace at the time of review. No container environment, process memory, production configuration, deployed secret store, or live service was inspected. No key material or credential value was read or recorded.

**Stage disposition is unchanged:** Stage 7 remains OPEN pending evidence review and user sign-off; Stage 8 remains HELD. No existing Stage 7 claim status is changed. In particular, ST7-R17 remains UNKNOWN for deployment-specific key custody, service/process isolation, network/API ACLs, and access to governance services or decrypted data.

## 2. Findings

### GOV-KEY-001 — Governance Listener imports and uses the operator's ML-KEM-768 Rayls View decapsulation key

**Classification:** SOURCE_OBSERVATION  
**Pinned source:** `raylsnetwork/rayls-sovereign-pnh-governance`  
**Commit:** `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3`  
**Primary file:** `cmd/listener/adapters/crypto/decryptor.go`  
**Supporting files:** `cryptography/service.go`, `config/config.go`, `cmd/listener/app/app.go`.

The Governance configuration struct maps `PrivateHub.RaylsViewSecretKey` to `PNH_RAYLS_VIEW_SECRET_KEY`. The listener's `Decryptor` receives a pointer to the full configuration object. Its `getOperatorDK()` method passes `d.config.PrivateHub.RaylsViewSecretKey` to `cryptography.ImportDecapsulationKey()`. That helper hex-decodes the supplied string and constructs an `mlkem.DecapsulationKey768`.

The decryptor stores the resulting operator key in its `operatorDK` field and uses `sync.Once` to perform the import once per decryptor instance. `GatherParticipantsData()` calls `getOperatorDK()` before processing participant audit data.

**What this establishes:** in the inspected source revision, the Governance Listener imports the operator's Rayls View secret key from configuration and uses the resulting ML-KEM-768 decapsulation key in its audit-data processing path. The key is held in the decryptor object's process memory while that object retains it.

**What this does not establish:** it does not establish how the production secret is provisioned, whether it is fetched from a KMS/HSM, how process memory is protected, whether the deployed binary matches this revision, or which other deployed workloads can obtain the secret.

### GOV-KEY-002 — The inspected audit path decrypts participant Rayls View private-key material inside the Governance Listener

**Classification:** SOURCE_OBSERVATION  
**Pinned source:** `raylsnetwork/rayls-sovereign-pnh-governance`  
**Commit:** `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3`  
**Primary file:** `cmd/listener/adapters/crypto/decryptor.go`  
**Supporting file:** `cryptography/service.go`.

In `processAuditEntry()`, the listener:
1. Locates the key-agreement ciphertext directed to the operator for a participant.
2. Uses the operator decapsulation key to recover the operator-participant shared secret.
3. Passes the participant's encrypted Rayls View private-key bytes, MAC, and recovered shared secret to `DecryptAuditPrivateKey()`.
4. Reconstructs an `mlkem.DecapsulationKey768` from the decrypted participant key bytes.
5. Places the participant-key bytes in the returned in-memory `IPNodeDataAndSecrets` data structure and returns a `participantKeyInfo` containing the reconstructed decapsulation key.

**What this establishes:** the inspected Governance Listener audit path processes participant Rayls View private-key material in addition to using the operator's own view decapsulation key. The decrypted participant key bytes and reconstructed key are represented in the listener's in-memory data structures along this path.

**What this does not establish:** it does not establish exposure to another process, persistence to disk, logging of the key bytes, compromise, or access by Hub validators. The inspected lines alone do not establish the lifetime or eventual disposal of every in-memory copy.

### GOV-CONFIG-001 — Governance API, Listener, and Flagger load and retain the same complete configuration type

**Classification:** SOURCE_OBSERVATION, with a conditional configuration-access inference  
**Pinned source:** `raylsnetwork/rayls-sovereign-pnh-governance`  
**Commit:** `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3`  
**Primary files:** `config/config.go`, `cmd/api/infrastructure/infrastructure.go`, `cmd/flagger/infrastructure/infrastructure.go`, `cmd/listener/infrastructure/infrastructure.go`, and the corresponding application entrypoints.

The shared `config.Config` type includes the exported field `PrivateHub.RaylsViewSecretKey`, mapped to `PNH_RAYLS_VIEW_SECRET_KEY`. The shared `config.Load()` function creates a Viper instance with `ExperimentalBindStruct()`, enables `AutomaticEnv()`, optionally reads a supplied env-format configuration file, and unmarshals the resulting values into the complete `config.Config` struct.

The API, Listener, and Flagger infrastructure setup functions each call `config.Load(configPath)` and retain the returned `*config.Config` in their respective `Infrastructure.Config` field. The API and Flagger application code then obtains that pointer (`conf := infra.Config`). The Listener passes its infrastructure configuration into its adapters, including the decryptor.

A source search for explicit `RaylsViewSecretKey` references in the non-test API and Flagger Go source found the field declaration and the Listener's use, but no explicit API or Flagger business-logic read of that field.

**Conditional inference:** if a process's effective configuration source supplies a non-empty `PNH_RAYLS_VIEW_SECRET_KEY` and the service successfully loads it, the API and Flagger each hold the complete exported `*config.Config` object containing that field. The source therefore gives code executing within either process structural access to the field, even though no explicit API or Flagger business-logic use was found in the reviewed source.

**What this establishes:** the three services share a configuration type containing the Rayls View secret field, and API/Flagger retain the complete configuration object in their process-level application structures.

**What this does not establish:** it does not establish that API or Flagger actually receive a non-empty secret value at runtime. It also does not establish that an external caller can read the field, that the field is logged, or that the deployed workloads use the development Compose configuration.

### GOV-CONFIG-002 — The inspected development Compose/Air path supplies the same config-file argument to all three services

**Classification:** SOURCE_OBSERVATION, with a conditional configuration-access inference  
**Pinned source:** `raylsnetwork/rayls-sovereign-pnh-governance`  
**Commit:** `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3`  
**Files:** `docker-compose.yml`, `air.api.toml`, `air.listener.toml`, `air.flagger.toml`, `flags/flags.go`, `.env.docker.example`, `.gitignore`.

The inspected development Compose file sets `CONFIG_FILE: .env.docker` for Listener, Flagger, and API. Each service bind-mounts the project directory at `/app`. The three Air configurations pass `$CONFIG_FILE` to the corresponding application binary as `run --config $CONFIG_FILE`. The shared flags package registers a persistent `--config` flag and binds it to Viper. The applications retrieve the `config` value and pass it through their infrastructure setup to `config.Load()`.

The tracked `.env.docker.example` template contains a `PNH_RAYLS_VIEW_SECRET_KEY` entry under its Rayls View keys section. The example is a template, not a populated secret file.

At the time of the local read-only inspection, `.env.docker` was absent from the workspace. The repository's `.gitignore` excludes `.env` and `.env.*` variants.

**What this establishes:** the inspected development Compose/Air configuration is wired to pass the same config-file path to the three services, and its example template defines the Rayls View secret variable.

**Conditional inference:** if an operator creates the ignored `.env.docker` file with a non-empty Rayls View secret field and the three development services successfully start with this Compose/Air path, each service is configured to load that file into the shared configuration type. Under that condition, API and Flagger would be structurally able to access the field as described in GOV-CONFIG-001.

**What this does not establish:** it does not establish that the absent `.env.docker` file contained a secret, that the file was mounted in a running container, that the applications started successfully, or that this development configuration is used in production. The absence of the file in the inspected workspace must not be generalized to other environments.

## 3. Cross-finding interpretation and boundary

The source review identifies two distinct boundaries:

1. **Functional key use:** the Governance Listener explicitly imports and uses the operator's Rayls View ML-KEM-768 secret key and processes participant Rayls View private-key material in its audit path.
2. **Configuration availability:** API and Flagger load and retain the same complete configuration type. If their effective configuration source provides the secret value, their process code can structurally access that exported field, although no explicit use was found in their inspected business logic.

This is a least-privilege question, not proof of a vulnerability. A shared configuration schema or a shared development config-file path does not by itself prove that a secret was present in every process. Runtime environment variables, file mounts, orchestration policy, deployment-specific configuration, and actual deployed binaries remain uninspected.

This addendum does not establish that Hub validators can access the Governance Listener's key or decrypted data. It also does not establish KMS/HSM use or non-use in production.

## 4. Required follow-up evidence

To resolve the conditional configuration-access question for a named deployment, obtain sanitized evidence showing:
1. Which secret references or secret-manager mounts are assigned to the Listener, API, and Flagger workloads. Do not disclose secret values.
2. Whether each workload receives `PNH_RAYLS_VIEW_SECRET_KEY`, using a controlled presence/absence check that records only a boolean result and workload identity.
3. Which deployment configuration, environment, or orchestration policy is actually active, and whether it differs from the development Compose file reviewed here.
4. Which service/process boundary protects the operator and participant view-key material during audit processing, including any KMS/HSM integration, memory-handling controls, and access restrictions.

Do not request, print, or commit private keys, populated `.env` files, credential values, production customer payloads, or unredacted deployment configuration.

## 5. Source provenance

All files below were retrieved from the pinned Governance commit. Blob SHA values identify the exact Git blobs inspected.

| Path | Blob SHA |
|---|---|
| `cmd/listener/adapters/crypto/decryptor.go` | `a1664c5be6fcac2c3326d091ca49d7fec6857fa0` |
| `cryptography/service.go` | `8e0a74144627ff6c194503a105ce4f960b07914f` |
| `config/config.go` | `18b1243cbe88186680f4e692760d94d4d0b047f9` |
| `cmd/listener/app/app.go` | `9f69ef2735cfa65a5fb65c07398c686361656aaf` |
| `cmd/api/infrastructure/infrastructure.go` | `c18c242c1c94eccdbda1ebcf149c70cb7d25ae89` |
| `cmd/flagger/infrastructure/infrastructure.go` | `c98e8ec8ea2638c292b4619653d71e4a2797c017` |
| `cmd/api/app/app.go` | `79e2688c802c530cfc78eaeea0ad15d52907a483` |
| `cmd/flagger/app/app.go` | `39f505bb7f49d622bdbbdef6f8e5ce3294ba2d3c` |
| `flags/flags.go` | `afb2647669581a1b2f45712f3f9f6611c42a4dd4` |
| `docker-compose.yml` | `8364188893bdc998e2602eb7e2d1f3e8fc68c780` |
| `air.api.toml` | `74bf7990a448aca2d5f763dd250d370573a52d9c` |
| `air.listener.toml` | `38a3bfc2a3191cef3077c129f2c64093ba46b649` |
| `air.flagger.toml` | `4fc71262faf89e8c79253586072c1b63c445cdd6` |
| `.env.docker.example` | `e3f43261ab5a9216ecc2a04ebfe1048341078a08` |

## 6. Review method and validation boundaries

- Verified the Governance repository's local source checkout at commit `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3` with a clean working tree.
- Inspected the listener decryptor, cryptography helpers, shared configuration loader and type, service infrastructure constructors, application config references, Compose/Air command path, flag binding, example env template, and ignore rules.
- Used read-only source commands and immutable GitHub file retrieval for source provenance.
- Did not execute Go tests, compile or run services, inspect process memory, inspect a live container, call a deployed endpoint, or access production configuration.
- Did not inspect or collect any secret value, private key, certificate private key, token, or customer data.
- Did not modify the upstream Governance source repository.
- This addendum is separate from the central Stage 7 claim ledger, access-visibility matrix, source register, and correction manifest. No checksums or central artefacts are updated by this file alone.

## 7. Stage disposition

No existing Stage 7 claim is promoted or downgraded by this addendum. ST7-R17 remains UNKNOWN for deployment-specific key custody, Governance/Hub process isolation, runtime secret distribution, and access to decrypted data. The source observations here may inform a later, explicitly reviewed ledger update once deployment evidence is available.

**Stage 7 remains OPEN. Stage 8 remains HELD.**

---

**Conclusion:** the pinned Governance source shows that the Listener uses the operator's ML-KEM-768 Rayls View secret key and decrypts participant view-key material as part of its audit path. The same complete configuration type is loaded and retained by API and Flagger; under the conditional configuration described above, those processes could structurally access the Rayls View secret field even though explicit use was not found in their reviewed business logic. Actual secret distribution and deployment isolation remain UNKNOWN.
