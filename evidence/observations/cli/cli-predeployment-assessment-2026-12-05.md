# CLI Pre-deployment Assessment — 5 December 2026

**Project:** Rayls Deep Answer — Week 1  
**Research question:** What is a private EVM blockchain, and who offers one?  
**CLI repository:** [rayls-sovereign-cli](https://github.com/raylsnetwork/rayls-sovereign-cli)  
**Inspected revision:** `c356f9211b168c643d8f25d26df709af7dc4dd92`  
**Environment:** GitHub Codespaces, Ubuntu 24.04.5 LTS, x86_64  
**Decision:** **NO-GO PENDING REVIEW — do not deploy yet**

## 1. Scope and evidence origin

This record consolidates user-supplied terminal observations and a static source inspection of the official Rayls Sovereign CLI at the pinned commit above. Terminal commands were run by the user in Codespaces; the assistant did not execute those commands in the user's environment.

The reviewed target is the pulled-image full demo configuration corresponding to:

```bash
rayls init --full --members 2 --no-blockscout
```

No `--local`, `--public-chain`, or `--monitoring` option is included. The command above is documented here as the target configuration only; **it has not been approved or executed**.

## 2. Build and test observations

- Detached checkout reported the expected commit: `c356f9211b168c643d8f25d26df709af7dc4dd92`.
- `git status --short` produced no output immediately after checkout.
- `go build -o /tmp/rayls-cli-review .` completed successfully.
- `/tmp/rayls-cli-review init --help` displayed usage and flags.
- `go test ./internal/docker ./internal/envfile` passed:
  - `internal/docker`: `ok`, 0.058s.
  - `internal/envfile`: `ok`, 0.005s.
- The later `ls -lh /tmp/rayls-cli-review` showed a 13M executable.
- An attempted `./rayls init ...` failed with “No such file or directory” because that path was not created by the build command. The failed path lookup did not start the stack.

See [cli-build-and-tests-2026-12-05.json](cli-build-and-tests-2026-12-05.json).

## 3. Codespaces and Docker resource observations

The user's terminal output reported:

| Metric | Observation |
|---|---:|
| Docker root | `/var/lib/docker` |
| Docker filesystem | `/dev/loop4` |
| Docker filesystem total | 33,636,024,320 bytes |
| Docker filesystem used | 19,652,276,224 bytes |
| Docker filesystem available | 12,248,993,792 bytes |
| Docker filesystem use | 62% |
| Approximate available Docker disk | 11.41 GiB |
| Docker CPUs | 2 |
| Docker memory total | 8,328,060,928 bytes |
| OS MemAvailable | 6,124,648 KiB (approximately 5.84 GiB) |
| Swap | 0 |
| Storage driver | overlayfs |
| Cgroup version | 2 |
| Docker context | default |

At the time of inspection, `docker ps -a`, `docker image ls --digests`, and `docker volume ls` showed no containers, images, or volumes. `docker system df -v` showed zero image, container, volume, and build-cache usage.

The `/tmp` filesystem had about 39G available but is a separate filesystem (`/dev/sdb1`). That free space must not be counted as Docker capacity: Docker's root is on `/dev/loop4`.

See [cli-resource-preflight-2026-12-05.json](cli-resource-preflight-2026-12-05.json).

## 4. Image manifest inventory

A user-run manifest inspection resolved the target platform as `linux/amd64` and returned 13 image references and 104 unique blobs.

- Sum of image-referenced compressed config/layer blobs: **1,880.08 MiB**.
- Deduplicated compressed blob total: **1,879.84 MiB**.
- Approximate unique compressed blob size: **1.84 GiB**.
- This is approximately 16.1% of the 11.41 GiB available Docker filesystem at the time of the check.

The three largest images were:

| Image | Compressed blob size |
|---|---:|
| `rayls-contracts:latest` | 794.79 MiB |
| `rayls-private-network-hub:latest` | 376.22 MiB |
| `rayls-proof-api:latest` | 306.33 MiB |

All 13 digests, layer counts, and per-image reported sizes are preserved in [cli-image-manifest-inventory-2026-12-05.json](cli-image-manifest-inventory-2026-12-05.json).

**Important limitation:** compressed registry blob size is not extracted image size or predicted Docker disk consumption. No image layers were pulled or unpacked. Writable layers, database volumes, chain data, logs, and other growth are not measured.

## 5. Static CLI source observations

The following observations are from the pinned public source, not from a running stack:

1. In `cmd/init.go`, the default public-chain selection remains empty for `--full` when `--local` is not selected and no `--public-chain` flag is supplied. This is consistent with the CLI help statement that only `--full` with pulled images can run without a public chain.
2. The `--full` path validates 2–6 participants; the target of two participants is within that range.
3. `--no-blockscout` suppresses the per-participant Blockscout services.
4. `GetDemoComposeConfig` defines the full topology. For two participants, no public-chain preset, Blockscout disabled, and monitoring disabled, the static service inventory contains 18 service definitions and 13 unique image references:
   - Shared/full services: private-network-hub, postgres, audit-explorer, governance-api, governance-listener, governance-flagger, proofs-api, certs-init, nats, contracts (10 services).
   - Per participant: privacy-node init + privacy-node, KOS, and private relayer (4 services × 2 participants = 8).
   - No public-chain or pubrelayer services are added when no public-chain preset is selected.
5. Source port declarations use host bindings on `127.0.0.1` for the exposed endpoints inspected. This is a source/configuration observation, not runtime verification of the Codespaces network boundary.
6. The Besu Hub configuration binds RPC to `0.0.0.0` inside its container, maps the host port to `127.0.0.1:3445`, and sets `BESU_P2P_ENABLED=false` and `BESU_DISCOVERY_ENABLED=false`.
7. The Axyl privacy-node code comments/configuration describe single-validator development nodes. This local demo cannot establish production multi-validator consensus or production validator isolation.

Relevant pinned source locations:

- [cmd/init.go, lines 34–171](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/cmd/init.go#L34-L171): init flag resolution, default public-chain selection, and participants.
- [stack_manager.go, lines 54–120](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/stacks/stack_manager.go#L54-L120): Compose generation writes `docker-compose.yaml` and the Postgres init script.
- [stack_manager.go, lines 653–750](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/stacks/stack_manager.go#L653-L750): InitStack flow, image pulls, and service startup.
- [docker_config.go, lines 279–405](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/docker/docker_config.go#L279-L405): single-validator Axyl node service configuration.
- [docker_config.go, lines 1014–1250](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/docker/docker_config.go#L1014-L1250): full shared services and composition.
- [docker_config.go, lines 712–750](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/docker/docker_config.go#L712-L750): NATS service and local host bindings.

A source code path does not establish the actual state of a customer or production deployment.

## 6. Why the deployment is still NO-GO

The manifest inventory and disk measurement make the image set look plausible at the compressed-blob level, but there is insufficient evidence to authorize the full stack on this Codespaces instance.

Unresolved items:

- Actual extracted Docker image footprint.
- Additional disk requirement for named volumes, Postgres, chain data, logs, and writable layers.
- Peak memory and CPU use with all 18 services active.
- Runtime health and stability on a 2-vCPU, approximately 7.76-GiB environment with no swap.
- Actual port exposure and service behavior after Compose interpolation and container creation.

The governing addendum says to inspect image footprint and service exposure first, compare disk headroom, and stop if resource headroom is uncertain. Therefore, the correct status is **NO-GO PENDING REVIEW**. No deployment command should be run until the remaining review is complete and the user explicitly approves deployment.

## 7. Safety and action record

- No `rayls init` deployment was completed.
- No Docker image pull was performed.
- No containers, volumes, or networks were created by this investigation.
- No transactions or contract deployments were performed.
- No upstream Rayls source repository was modified.
- No private keys, credentials, or customer payloads are included in these records.

## 8. Evidence classification summary

| Item | Classification |
|---|---|
| CLI build and selected test results | OBSERVED |
| Resource and Docker state outputs | OBSERVED |
| Registry manifest digest/size output | OBSERVED |
| CLI mode resolution and Compose topology | SOURCE_OBSERVATION |
| Host-loopback port declarations | SOURCE_OBSERVATION |
| Production conformity / runtime isolation | UNKNOWN |
| Extracted image footprint and peak resource use | UNKNOWN |
| Deployment decision | INFERENCE based on unresolved resource evidence and the addendum stop rule |

This assessment is limited to the specified CLI commit and the user-supplied Codespaces observations dated 5 December 2026.
