# Rayls Enygma Two-Participant Stack — Failure Analysis and Recovery Review

**Review date:** 6 December 2026 (Asia/Jakarta)  
**Repository:** `akira01111/rayls-week1-private-evm-research`  
**Target branch:** `findings-only-cleanup-2026-12-06`  
**Experiment status:** Experiment 2 NOT COMPLETE  
**Review type:** Pinned-source analysis, initial deployment logs, and read-only inspection of the preserved failed stack
**Latest preflight:** 6 December 2026; backup checksums and runtime configuration comparisons completed  
**Cleanup status:** Old Experiment 2 containers and project network removed on 6 December 2026; all six Experiment 2 volumes and the Experiment 1 volume verified preserved; no volume or image deletion performed

## 1. Scope

This record examines the failed local Rayls Enygma two-participant stack and the proposed recovery path. The agreed experiment remains limited to:

1. Participants A and B.
2. The Private Network Hub.
3. A transfer from A to B.
4. Settlement verification.
5. Auditor-visibility verification.

This report does not claim that any of those Experiment 2 functions have passed. The completed single-node Sovereign EVM runtime experiment is separate and remains preserved.

## 2. Observed failure record

The initial stack was created under `/tmp/rayls-enygma-full-2p` with the pinned CLI binary built from Rayls CLI commit `c356f9211b168c643d8f25d26df709af7dc4dd92`.

Command used:

```bash
/tmp/rayls-c356f921 init --full --members 2 --no-blockscout
```

The user-provided logs showed:

| Component | Observed error | Status |
|---|---|---|
| Contracts | `BATCH 2: Rayls Node Dependent Contracts` failed with `PUBLIC_CHAIN_ID not set` | Deployment did not complete successfully |
| KOS A/B | `Config.PrivateNodeDeploymentProxyRegistry required` | Restarting |
| Private Relayer A/B | Required node-registry configuration was unavailable | Restarting |
| Governance API / Listener / Flagger | PostgreSQL password authentication failed for user `governance` | Restarting |
| Private Network Hub | Container reported healthy during the earlier inspection | Functional Hub workflow not tested |
| Auditor Explorer | Container was up; functional audit visibility was not tested | Not verified |

The CLI also reported reuse of six existing project volumes and that the deployment was one-shot while the OpenZeppelin manifests remained present. A later retry therefore did not constitute a clean contract deployment.

The logs establish the errors and container states shown above. A subsequent read-only inspection on 6 December 2026 confirmed that all 18 old Experiment 2 project container objects shown by the project-filtered inventory were stopped (`Exited`) and that the six project volumes still existed. No deployment, cleanup, or volume mutation was performed during that inspection.

## 3. Pinned CLI source review: public-chain behavior

The CLI source at commit `c356f9211b168c643d8f25d26df709af7dc4dd92` distinguishes three separate choices:

- `--full`: creates the multi-participant Hub/governance stack.
- `--public-chain local`: explicitly configures the local Axyl public-chain preset while continuing to use pulled component images.
- `--local`: builds selected Rayls components from source and, when no other preset is supplied, defaults to the local public chain.

These options are not interchangeable.

### 3.1 What the source says about the failed command

In `cmd/init.go`, the pinned CLI source comments that `--full` with pulled images leaves the public chain optional. It contrasts this with `--full --local`, where the 3.0.1 source-built contract deployment requires a public chain and defaults to the in-stack local chain.

The generated contracts-service configuration also sets:

- `PUBLIC_CHAIN_ENABLED=false` when no public-chain preset is configured; and
- `PUBLIC_CHAIN_RPC_URL` plus `PUBLIC_CHAIN_ID` when a public-chain preset is configured.

The public-chain preset test explicitly expects the local preset to generate:

- RPC URL: `http://public-chain:8845`
- Chain ID: `7331`
- a `public-chain` service dependency for contract deployment.

### 3.2 Storage consequence of `--public-chain local`

When the local preset is enabled, the pinned CLI generates a separate Axyl public-chain init/node pair and declares a separate persistent volume named `public-chain-data`.

Therefore, `--public-chain local` adds a third Axyl data volume to the two participant-node volumes. It is a valid configuration path in the pinned CLI source, but it has a material storage consequence.

The local public-chain volume's actual size has not yet been measured in this environment. The previous approximately 5.37 GB measurements apply to the two participant-node volumes, not to the public-chain volume.

### 3.3 Source-version discrepancy and observed runtime

The pinned CLI source contains conflicting comments about the pulled `:latest` contracts deployment:

- `cmd/init.go` describes `--full` with pulled images as a 3.0.0-era deployment where the public chain is optional.
- `internal/docker/docker_config.go` elsewhere describes the pulled `:latest` contracts image as the 3.0.1 `HUB_ENABLED`-aware deployment, while other comments in the same file describe the pulled deployment as 3.0.0-era.
- The separately inspected contracts source at commit `ed8863885c8ed5d5d317d47a34c063907192687a` explicitly requires `PUBLIC_CHAIN_ID` in the Batch 2 deployment function.

These source comments and component-source observations do not establish unambiguously which contracts generation was present in the actual container used by the failed run. The runtime log itself does establish that the contracts process reached Batch 2 without `PUBLIC_CHAIN_ID`.

The read-only inspection has now captured the failed Contracts container's immutable image identity:

- Image reference: `public.ecr.aws/w0k9o1t3/rayls-demo/rayls-contracts:latest`
- Image ID: `sha256:2d11c35434cbea4e5ae606c04f91fbe7518b71c5c65973a429d466291a3b879d`
- Repository digest: `public.ecr.aws/w0k9o1t3/rayls-demo/rayls-contracts@sha256:2d11c35434cbea4e5ae606c04f91fbe7518b71c5c65973a429d466291a3b879d`
- Effective container environment reported `PUBLIC_CHAIN_ENABLED=false`.

This confirms the exact image digest and that the failed Contracts container was configured with the public-chain feature disabled. It does not yet map that image digest to the separately inspected Contracts source commit or establish exactly which template/configuration was packaged in the image. The preflight output did not establish values for `PUBLIC_CHAIN_RPC_URL` or `PUBLIC_CHAIN_ID`; they should not be assumed absent solely from the `PUBLIC_CHAIN_ENABLED` line.

**Current conclusion:** `--public-chain local` is a source-supported way to configure `PUBLIC_CHAIN_ID=7331`, the internal RPC endpoint, and an additional local public-chain node/volume. It is a candidate recovery path, not a proven end-to-end fix. The image digest is now known, but the image-to-source provenance and the complete effective environment remain unresolved.

## 4. Registry configuration failure: source-supported causal chain

The required configuration key is:

```text
PRIVACY_NODE_DEPLOYMENT_PROXY_REGISTRY
```

The pinned CLI configures KOS to read the participant environment file from the shared `/parfin` volume, under the Rayls relayer configuration directory. The inspected Relayer CTS source maps the key to `PrivateNodeDeploymentProxyRegistry` and marks it as required.

The inspected contracts deployment source establishes the following order:

1. The Privacy Node deployment calls `deployRaylsNodeSystemBatch`.
2. That batch checks `PUBLIC_CHAIN_ID` and throws `PUBLIC_CHAIN_ID not set` when the value is absent.
3. The Privacy Node deployment emits `PRIVACY_NODE_DEPLOYMENT_PROXY_REGISTRY` in its output only after the deployment work reaches the configuration-output section.
4. The deployment shell script first requires the per-node Hardhat deployment command to return successfully.
5. Only after successful completion does the shell script parse the output and write the registry value into that participant's `.A.env` / `.B.env` file.

This provides a strong source-supported explanation for the observed sequence:

`PUBLIC_CHAIN_ID` failure → Privacy Node deployment exits unsuccessfully → registry value is not emitted/persisted into the participant config → KOS starts with a missing required registry key.

The same general dependency applies to the private relayer, whose inspected config also requires a Privacy Node registry value.

**New runtime inspection:** the preserved shared-config volume was inspected without exposing secret values. Both participant files showed:

| Key | Participant A | Participant B |
|---|---|---|
| `PRIVACY_NODE_DEPLOYMENT_PROXY_REGISTRY` | MISSING | MISSING |
| `PNH_DEPLOYMENT_PROXY_REGISTRY` | SET | SET |
| `PUBLIC_CHAIN_DEPLOYMENT_PROXY_REGISTRY` | MISSING | MISSING |

This confirms the required Privacy Node registry was absent from both participant configurations and that the PNH registry was present. The Public Chain registry was also absent.

**Evidence classification:** the missing participant registry values are now **OBSERVED** in the preserved configuration. The causal explanation remains a **STRONGLY SUPPORTED INFERENCE**: the inspected Contracts source shows that the Privacy Node registry is emitted and written to participant files only after the relevant deployment succeeds, while Batch 2 aborts when `PUBLIC_CHAIN_ID` is unavailable. The source sequence explains the observed state, but does not by itself prove that no other process or configuration issue contributed.

The KOS/Relayer registry error should therefore not be treated as a separate confirmed root cause. The missing values are confirmed; the deployment failure as their cause remains a strongly supported inference.

## 5. Governance PostgreSQL authentication failure

A further source comparison identifies a concrete credential mismatch between the pinned CLI's generated PostgreSQL service and the separately inspected contracts configuration template.

The pinned CLI Compose source configures the shared PostgreSQL service with:

- user: `governance`
- database: `governance`
- a development password (value intentionally not reproduced here)
- persistent volume: `postgres-data`

The contracts source template at commit `ed8863885c8ed5d5d317d47a34c063907192687a`, file `docker/dev/parfin-env-templates/pnh-governance-api/.env`, sets `DATABASE_CONNECTIONSTRING` for the same database/user but uses a different development password (value intentionally redacted).

If the contracts image used in the failed stack contains this template unchanged, the governance API and listener would attempt to authenticate with a password that does not match the PostgreSQL service's configured password. That is a direct, technically plausible explanation for the observed:

`FATAL: password authentication failed for user "governance"`.

This is stronger than the earlier generic stale-volume hypothesis. However, it is still a source-level mismatch, not proof of the exact runtime image contents. The pulled `rayls-contracts:latest` image digest and the actual governance `.env` from the preserved `shared-config` volume have not yet been captured.

A second possibility remains: the PostgreSQL data volume was initialized under a previous password. The Postgres initialization environment does not rewrite an existing role password in an already-initialized data directory merely because a later Compose environment supplies a different value.

**New runtime inspection:** the preserved governance connection string was checked with its credential value redacted. It reported user `governance`, host `postgres`, and database `governance`. Its password did **not** match the `POSTGRES_PASSWORD` configured in the stopped PostgreSQL container. No password value was printed or committed. The Contracts image digest was also captured and is recorded in Section 3.

This confirms a runtime configuration mismatch between the governance DSN and the PostgreSQL container's current Compose environment. It strengthens the password-mismatch diagnosis beyond a source-template comparison. It does **not**, by itself, prove the password stored for the `governance` role inside the already-initialized PostgreSQL data directory. The persistent database volume may have been initialized earlier with a different role password, because changing the container's initialization environment does not retroactively rewrite an existing database role.

**Evidence classification:** OBSERVED PostgreSQL authentication failure; OBSERVED DSN-to-container-environment password mismatch; source-level mismatch between defaults; exact password of the existing database role remains UNKNOWN. Do not print or commit either password.

## 6. Resource feasibility

Previously measured Docker data included:

- Two participant Axyl data volumes at approximately 5.37 GB each.
- The failed stack's six volumes at approximately 11.56 GB combined.
- Approximately 11 GB of Docker free space before cleanup.
- Approximately 7.8 GiB total VM memory and approximately 5.8 GiB available at the last recorded inspection.
- 2 vCPU.

A clean stack using `--public-chain local` would include three Axyl data volumes. If the third volume approached the measured participant-node volume size, the three Axyl volumes alone would approach 16.1 GB. This is an estimate, not a measurement of the public-chain volume.

The backup archive directory is on the separate `/tmp` filesystem. Its 11 GB size does not create additional free capacity in Docker's data-root filesystem.

The Relayer repository's developer documentation describes approximately 3 GB of memory use for its two-participant local development environment. That is contextual documentation, not a measurement of this exact CLI stack or Codespaces session.

The latest post-cleanup read-only preflight reported the following resource state:

| Resource | Observed value |
|---|---:|
| VM memory | 7.8 GiB total; 5.8 GiB available; 203 MiB immediately free |
| Swap | 0 B |
| Docker data-root filesystem | 32 GB total; 19 GB used; 11 GB available (64% used) |
| Separate `/tmp` filesystem | 44 GB total; 15 GB used; 28 GB available (35% used) |
| Docker images | 13 images; 6.871 GB total |
| Docker containers | 2 remaining Experiment 1 containers, both exited; 24.2 MB total writable layer usage |
| Docker volumes | 7 volumes; 16.94 GB total |
| Build cache | 0 B |

The volume-level report gave these sizes:

| Volume | Reported size | Scope |
|---|---:|---|
| `rayls-enygma-full-2p_privacy-node-a-data` | 5.37 GB | Experiment 2, preserved |
| `rayls-enygma-full-2p_privacy-node-b-data` | 5.37 GB | Experiment 2, preserved |
| `rayls-enygma-full-2p_shared-config` | 684 MB | Experiment 2, preserved |
| `rayls-enygma-full-2p_postgres-data` | 141.6 MB | Experiment 2, preserved |
| `rayls-enygma-full-2p_commit-chain-data` | 3.179 MB | Experiment 2, preserved |
| `rayls-enygma-full-2p_rayls-certs` | 37.02 kB | Experiment 2, preserved |
| `rayls-sovereign-node-test-c356f921_privacy-node-a-data` | 5.372 GB | Experiment 1, preserved |

The Experiment 1 volume showed `LINKS=2`. The container listing identified two Experiment 1 containers referencing it, both exited: the node container and its init container. They were not removed by the Experiment 2 cleanup. The six Experiment 2 volumes showed `LINKS=0` after their old project containers were removed.

The six Experiment 2 volumes occupy approximately 11.57 GB based on the displayed per-volume sizes. A separate, clean project with two new participant Axyl data volumes would need storage for those two node databases again. If the recovery also enables `--public-chain local`, it adds a third Axyl data volume. The existing participant volumes are each approximately 5.37 GB; if the new public-chain volume were similar, the three Axyl volumes alone would be approximately 16.1 GB. This is a planning estimate, not a measurement of the new public-chain volume, and it excludes additional service volumes and data growth.

The available Docker space is only 11 GB. Therefore, the current evidence does **not** support starting a fully fresh three-Axyl-node deployment with new volumes in the present Docker filesystem. The estimate indicates a likely storage shortfall even before accounting for additional volume growth. The separate 28 GB of `/tmp` capacity does not increase Docker's data-root capacity.

The previous logs do not establish OOM as the cause of the service failures. The reported exit code 137 occurred during stack shutdown and is insufficient by itself to prove an out-of-memory kill.

**Current conclusion:** storage, not currently available RAM, is the immediate deployment constraint. Do not launch a fresh isolated two-participant stack plus local public-chain node in the current 11 GB Docker headroom. A capacity strategy is required first. The third Axyl volume's actual size remains unknown.

## 7. Backup and data-safety status

The six volumes associated with the failed Enygma project were archived under:

`/tmp/rayls-enygma-volume-backup-20261206/`

The latest user-provided terminal output confirms:

- all six expected project volumes still exist and carry the `rayls-enygma-full-2p` Compose project label;
- all six archives passed `sha256sum -c SHA256SUMS` with `OK`;
- the earlier `tar -tf` listing checks had also passed;
- approximately 28 GB remained available on `/tmp` at the latest preflight.

On 6 December 2026, after explicit approval, the old Experiment 2 Compose project was cleaned with `docker compose down --remove-orphans` and without `-v`. The terminal output reported removal of the old stack containers and `rayls-enygma-full-2p_default` network. A post-cleanup check confirmed that no old project containers remained.

All six Experiment 2 volumes were then inspected successfully and reported as preserved. The Experiment 1 volume `rayls-sovereign-node-test-c356f921_privacy-node-a-data` was also inspected successfully and reported as preserved. Images and all checked volumes were retained. No volume was deleted.

The user-provided terminal output is preserved at [`evidence/raw/experiment-2/container-network-cleanup-2026-12-06.log`](../evidence/raw/experiment-2/container-network-cleanup-2026-12-06.log). It is a transcript of the pasted terminal result; the shell-command text in the message was truncated/corrupted, so the log explicitly identifies that limitation.

The subsequent post-cleanup storage and capacity inspection is preserved at [`evidence/raw/experiment-2/post-cleanup-storage-preflight-2026-12-06.log`](../evidence/raw/experiment-2/post-cleanup-storage-preflight-2026-12-06.log). It records the six successful backup checksum checks, absence of the old project containers and network, all seven preserved volume paths, individual volume sizes, Docker image/container usage, RAM, disk capacity, and image IDs. The shell-command text in the pasted message was truncated; the transcript identifies that limitation.

## 8. Read-only preflight results and remaining checks

The read-only preflight has now completed. It confirmed:

1. `PRIVACY_NODE_DEPLOYMENT_PROXY_REGISTRY` is missing from both participant configuration files. `PNH_DEPLOYMENT_PROXY_REGISTRY` is set for both; `PUBLIC_CHAIN_DEPLOYMENT_PROXY_REGISTRY` is missing for both.
2. The governance DSN points to host `postgres`, database `governance`, and user `governance`. Its password does not match the password configured in the stopped PostgreSQL container. Credential values were redacted.
3. The failed Contracts image reference and immutable digest are recorded in Section 3.
4. `PUBLIC_CHAIN_ENABLED=false` was present in the failed Contracts container's effective environment. The preflight output did not report `PUBLIC_CHAIN_RPC_URL` or `PUBLIC_CHAIN_ID`; their values remain unverified by this output.
5. The old Compose file is located at `/tmp/rayls-enygma-full-2p/docker-compose.yaml`, with project working directory `/tmp/rayls-enygma-full-2p`. A full content comparison against the exact CLI-generated configuration has not yet been performed.
6. All six backup archives passed `sha256sum -c SHA256SUMS`.

The preflight confirmed that all 18 old Experiment 2 project container objects listed by the project-filtered inventory were stopped and that all six target volumes existed. The subsequent approved cleanup removed the old project containers and network only. Post-cleanup checks confirmed all six Experiment 2 volumes and the Experiment 1 volume remained present. No image or volume was removed.

Remaining read-only questions are the exact governance role password stored in the persistent PostgreSQL data directory, the content/configuration bundled into the pulled Contracts image at the captured digest, and whether the retained Compose configuration differs from the pinned CLI output.

## 9. Recovery decision

The source review supports the following cautious path:

1. Preserve the six archives and the completed Experiment 1 volume. This is complete.
2. Complete the read-only inspection of the old stack. The inspected runtime configuration, image identity, volume sizes, and post-cleanup capacity are now recorded in this report.
3. Keep the pulled Contracts image digest separate from source commits until an image-to-source provenance link is established.
4. Decide how to obtain enough Docker storage before creating a fresh three-Axyl-node deployment. Current Docker headroom is 11 GB. The planning estimate for three Axyl data volumes alone is approximately 16.1 GB if the new public-chain volume is similar in size to the two existing participant volumes. Additional service volumes and data growth also need space.
5. Do not delete the six old Experiment 2 volumes without separate explicit approval. Their backups pass SHA-256 verification, but the live volumes and archives consume separate filesystem capacity. The Experiment 1 volume and its two exited container objects are out of scope for cleanup.
6. Once a capacity strategy is selected and approved, prepare a clean recovery configuration, reconcile the PostgreSQL credential setup and image/configuration compatibility, and inspect the generated Compose configuration before launch.
7. Verify the Hub and both participants, then test the A→B transfer, settlement, and auditor visibility independently. Record any unresolved or failed stage as such.

The user explicitly approved removing the old Experiment 2 container and network objects only. This cleanup was executed with `docker compose down --remove-orphans` and without `-v`. The terminal output confirms the old project containers and default network were removed, while all six old Enygma volumes and the Experiment 1 volume remained present. No images or volumes were removed. Deleting any of the six old Enygma volumes still requires separate explicit user approval. The Experiment 1 volume remains excluded from any cleanup allowlist.

## 10. Source provenance

### Pinned CLI source

- [CLI initialization and flag-resolution logic — commit `c356f9211b168c643d8f25d26df709af7dc4dd92`](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/cmd/init.go)
- [CLI Docker Compose configuration — same commit](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/docker/docker_config.go)
- [Local public-chain configuration test — same commit](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/docker/docker_config_publicchain_test.go)
- [Stack volume-reuse detection — same commit](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/stacks/stack_manager.go)

### Component source cross-checks

These component repositories were inspected at the exact source commits shown. They provide source-level context; they are **not proof** that the containers in the failed run used images built from these commits.

- [Relayer CTS config — commit `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/config/config.go)
- [Private Relayer config — same commit](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/private-relayer/config/config.go)
- [Contracts Privacy Node deployment task — commit `ed8863885c8ed5d5d317d47a34c063907192687a`](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/hardhat/tasks/deploy/privacy-node.ts)
- [Contracts Batch 2 implementation — same commit](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/hardhat/tasks/deploy/privacy-node-batches.ts)
- [Contracts deployment shell orchestration — same commit](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/docker/dev/deploy_contracts.sh)
- [Contracts PNH Governance baseline environment template — same commit](https://github.com/raylsnetwork/rayls-sovereign-contracts/blob/ed8863885c8ed5d5d317d47a34c063907192687a/docker/dev/parfin-env-templates/pnh-governance-api/.env) — contains the governance database connection-string default compared against the CLI Compose PostgreSQL environment.
- [Relayer local-development resource note — commit `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/docs/dev/README.md)

---

**Current finding:** the failed stack's read-only inspection confirms that the Contracts container used image digest `sha256:2d11c35434cbea4e5ae606c04f91fbe7518b71c5c65973a429d466291a3b879d` with `PUBLIC_CHAIN_ENABLED=false`; both participant configs lack the Privacy Node registry and Public Chain registry while retaining the PNH registry; and the governance DSN password does not match the stopped PostgreSQL container's configured password. The registry dependency chain is strongly supported by pinned source, while the exact original database-role password and image-to-source provenance remain unknown. All six volume backups passed SHA-256 verification. The old Experiment 2 containers and project network have been removed; all six associated volumes and the Experiment 1 volume remain preserved. The post-cleanup inventory reports 11 GB Docker headroom, while a fresh three-Axyl-node setup is estimated to require approximately 16.1 GB for those node volumes alone if the third volume is similar in size to the two existing participant volumes. That estimate is not a measurement, but it is sufficient to treat current capacity as a blocker pending a storage strategy. No volume deletion has been approved or performed.

**Experiment 2 status: NOT PASS / NOT COMPLETE.**
