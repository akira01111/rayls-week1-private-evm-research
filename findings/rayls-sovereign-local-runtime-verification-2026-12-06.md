# Rayls Sovereign Local Runtime Verification

**Review date:** 6 December 2026 (Asia/Jakarta)  
**Runtime capture:** 2026-12-06T11:52:16Z (2026-12-06 18:52:16 WIB)  
**Research question:** What is a private EVM blockchain, and who offers one?  
**Environment:** GitHub Codespaces, Linux x86_64  
**Evidence classification:** Direct local runtime observation, using the official Rayls Sovereign CLI and published Axyl container image.

## 1. Objective

Run one Rayls Sovereign (Axyl) node locally using the CLI's `--privacy-node-only` mode and inspect its EVM JSON-RPC responses.

The check is intended to establish that the pinned CLI can initialize a single local Axyl node and that the resulting node responds to basic Ethereum JSON-RPC methods. It is not a test of a customer deployment or of Rayls Mainnet/Devnet.

## 2. Pinned software provenance

### Rayls CLI

- Repository: [rayls-sovereign-cli](https://github.com/raylsnetwork/rayls-sovereign-cli)
- Source commit: [`c356f9211b168c643d8f25d26df709af7dc4dd92`](https://github.com/raylsnetwork/rayls-sovereign-cli/tree/c356f9211b168c643d8f25d26df709af7dc4dd92)
- CLI-reported version: `v0.0.1`
- CLI-reported commit: `c356f921`
- Build date embedded in the binary: `2026-12-06T11:41:06Z`
- Binary path at test time: `/tmp/rayls-c356f921`
- Binary SHA-256: `01c586c1306b4c51bfd67d356fa76288d50cb7df7ddfddd120b9edbe48a3f1a8`

The binary was built from the pinned source checkout with Go, rather than downloaded as an unverified prebuilt executable.

### Axyl container image

- Image reference: `public.ecr.aws/w0k9o1t3/rayls-demo/rayls-privacy-axyl:latest`
- Pulled image digest: `sha256:375b0f88a3bdcdcaeed130b369c8f5ab618a737ddbb4525693b95c7440d8f1e6)
- RPC-reported client version: `1.2.2`
- RPC-reported client build identifier: `d2f372990fb102c7d0725925b4b36087bd3c87f2`

The image tag was `:latest`; the digest above records the exact image content used in this run. The CLI source commit and the Axyl image build identifier are separate provenance values and must not be treated as the same commit.

## 3. Test environment

The following environment checks were run before initialization:

| Item | Observed value |
|---|---:|
| Operating architecture | `x86_64` |
| Go | `go1.27.3 linux/amd64` |
| Docker client | `29.9.2-2` |
| Docker server | `29.9.2-2` |
| Docker Compose | `v5.6.1` |
| Available CPU reported by `nproc` | `2` |
| cgroup CPU quota | `max 100000` |
| Total memory | `7.8 GiB` |
| Available memory before test | `5.8 GiB` |
| Available disk on `/workspaces` and Docker root filesystem | `19 GB` |

Before the test, `docker system df` reported zero existing images, containers, volumes, and build cache. The Docker root was `/var/lib/docker`.

These are environment observations from this Codespaces session, not Rayls node requirements.

## 4. Initialization method

The CLI was run from an isolated temporary working directory:

```bash
mkdir -p /tmp/rayls-sovereign-node-test-c356f921
cd /tmp/rayls-sovereign-node-test-c356f921

/tmp/rayls-c356f921 init --privacy-node-only
```

The pinned CLI README describes this mode as a single Axyl privacy node without a bridge or surrounding services. The corresponding source implementation generates a minimal Compose configuration for one node.

The run completed with these observed results:

- Compose configuration generated successfully.
- Axyl image pulled successfully.
- Docker network created: `rayls-sovereign-node-test-c356f921_default`.
- Data volume created: `rayls-sovereign-node-test-c356f921_privacy-node-a-data`.
- One-shot init container exited with code `0`.
- Long-running node container started.
- RPC endpoint reported by the CLI: `http://localhost:8545`.

No public-chain bridge, contract deployment, wallet signing, or user-funded testnet operation was part of this test.

## 5. Container and image observations

At capture time, `docker compose ps` showed the node container as:

- Container: `rayls-sovereign-node-test-c356f921-privacy-node-a-1`
- Service: `privacy-node-a`
- Status: `Up 8 minutes (healthy)`
- Port mapping: `127.0.0.1:8545->8545/tcp`

The init container inspection returned:

```text
status=exited exit_code=0
```

The image inspection returned:

```json
[
  "public.ecr.aws/w0k9o1t3/rayls-demo/rayls-privacy-axyl@sha256:375b0f88a3bdcdcaeed130b369c8f5ab618a737ddbb4525693b95c7440d8f1e6"
]
```

## 6. JSON-RPC results

Three read-only JSON-RPC methods were called against `http://127.0.0.1:8545`:

| Method | Raw result | Interpreted value |
|---|---|---:|
| `eth_chainId` | `0x3039` | `12345` |
| `web3_clientVersion` | `1.2.2 (d2f372990fb102c7d0725925b4b36087bd3c87f2)` | Client version and reported build identifier |
| `eth_blockNumber` | `0x343` | `835` |

Raw response bodies captured from the terminal:

```json
{"jsonrpc":"2.0","id":1,"result":"0x3039"}
{"jsonrpc":"2.0","id":1,"result":"1.2.2 (d2f372990fb102c7d0725925b4b36087bd3c87f2)"}
{"jsonrpc":"2.0","id":1,"result":"0x343"}
```

The hexadecimal-to-decimal conversions are deterministic: `0x3039 = 12345` and `0x343 = 835`.

## 7. Finding

**The pinned Rayls CLI successfully initialized one local Axyl node, and the node responded to all three inspected JSON-RPC methods.** The observed local chain ID was `12345`; the node reported client version `1.2.2` and block height `835` at the recorded capture time.

This provides direct runtime evidence for the CLI's `--privacy-node-only` local mode using the recorded Axyl image digest. It is stronger than relying on the CLI documentation alone because the node was started and its RPC responses were read in the test environment.

The result is limited to this local setup. It does not establish any named customer deployment's configuration, availability, security, or production readiness.

## 8. Chain ID interpretation boundary

The CLI source at the pinned commit defines `--privacy-node-only` as a single-node setup and generates the local node with chain ID `12345`.

That value must be kept separate from the chain IDs previously recorded for Rayls Sovereign documentation:

- Sovereign Production Mainnet: `487` — official documentation claim, not runtime-verified by this test.
- Sovereign default Devnet: `2017` — official documentation claim, not runtime-verified by this test.
- Local CLI `--privacy-node-only` mode: `12345` — directly returned by the local node's `eth_chainId` RPC in this test.

The local runtime observation does not resolve the production or Devnet chain ID/runtime questions. It also must not be described as a check of Rayls Public Mainnet or Public Testnet.

## 9. Limitations

This test did not:

- connect to or inspect a named Rayls customer deployment;
- query Sovereign Mainnet or Devnet;
- test network membership controls or peer admission;
- test transaction confidentiality or auditor visibility;
- deploy a smart contract or submit a signed transaction;
- test cross-chain bridging, Hub operations, governance, or Enygma;
- restart the node to test persistence across restarts;
- run a full EVM opcode, precompile, or conformance suite;
- independently map the RPC-reported Axyl build identifier to a source commit.

The node's `healthy` container status and successful JSON-RPC responses establish that this specific local node started and responded during the observation window. They are not a security audit or a production-readiness assessment.

## 10. Reproduction checks

The following commands reproduce the core runtime checks after the node is running:

```bash
docker compose ps

docker inspect \
  rayls-sovereign-node-test-c356f921-privacy-node-a-init-1 \
  --format 'status={{.State.Status}} exit_code={{.State.ExitCode}}'

docker image inspect \
  public.ecr.aws/w0k9o1t3/rayls-demo/rayls-privacy-axyl:latest \
  --format '{{json .RepoDigests}}'

for method in eth_chainId web3_clientVersion eth_blockNumber; do
  curl -fsS http://127.0.0.1:8545 \
    -H 'Content-Type: application/json' \
    --data "{\"jsonrpc\":\"2.0\",\"method\":\"$method\",\"params\":[],\"id\":1}"
  echo
done
```

## 11. Sources

1. [Rayls Sovereign CLI repository at pinned commit `c356f9211b168c643d8f25d26df709af7dc4dd92`](https://github.com/raylsnetwork/rayls-sovereign-cli/tree/c356f9211b168c643d8f25d26df709af7dc4dd92) — CLI source and README for `--privacy-node-only`.
2. [CLI initialization implementation at the pinned commit](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/stacks/stack_manager.go) — node-only initialization and image handling.
3. [CLI Docker configuration at the pinned commit](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/docker/docker_config.go) — node-only Compose configuration, Axyl image reference, port and local chain ID.
4. [Rayls Axyl network profile source](https://github.com/raylsnetwork/axyl/blob/580419b6394b083f55bbd32c1ae2396c4a459d65/crates/infrastructure/types/src/network.rs) — source context for other built-in Axyl network profiles; not used to infer this runtime result.
5. [Rayls Sovereign node configuration documentation](https://docs.rayls.com/docs/deploy/privacy-node/configuration) — documentation-level Sovereign chain ID claims, kept separate from this local observation.

---

**Evidence status:** PASS for local CLI initialization and the three captured JSON-RPC responses; NOT TESTED for deployment-level privacy, production behavior, or Mainnet/Devnet runtime.
