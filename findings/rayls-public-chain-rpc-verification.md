# Rayls Public Chain RPC Verification — 3 December 2026

**Repository branch at preflight:** `stage6-provider-verification-2026-12-03`  
**Repository HEAD at preflight:** `1e5b884a2bd707a6f6799a447e55b4861c1b828c`  
**Method:** read-only HTTPS JSON-RPC calls from the user's Codespaces terminal.  
**Capture date:** 2026-12-03. **Exact UTC timestamp:** not captured in the terminal output.  
**Scope:** Rayls Public Chain Mainnet and Testnet RPCs; Sovereign runtime is handled separately below.

## 1. Method and evidence preservation

The second Bash batch issued these read-only JSON-RPC methods against each public endpoint:

- `eth_chainId`
- `web3_clientVersion`
- `eth_blockNumber`

No transaction, wallet, signing, deployment or state-changing method was called. The HTTP status, response body, method headings and client output were captured in the terminal transcript supplied for this record.

**Capture limitations:** the exact UTC execution timestamp was not printed. The JSON-RPC request bodies were assembled inside the shell loop but were not printed or saved in the supplied terminal output. They are therefore marked `NOT_CAPTURED`; this report does not reconstruct or present an inferred request body as raw evidence. Raw response text is preserved verbatim in the companion JSON file.

## 2. Rayls Public Testnet

- **Endpoint:** `https://testnet-rpc.rayls.com/`
- **HTTP status:** `200` for all three calls
- **Chain ID:** `7,295,799` (`0x6f5337`)
- **Client version reported by endpoint:** `1.5.2`
- **Client build identifier reported by endpoint:** `08d5f4442b633a88e96ee80dca78d00613e4e943`
- **Block height:** `26,752,938` (`0x19837aa`)
- **Evidence status:** **RUNTIME VERIFIED** for Public Testnet chain ID `7295799`.

Raw response bodies:

```text
{"jsonrpc":"2.0","id":1,"result":"0x6f5337"}
{"jsonrpc":"2.0","id":2,"result":"1.5.2 (08d5f4442b633a88e96ee80dca78d00613e4e943)"}
{"jsonrpc":"2.0","id":3,"result":"0x19837aa"}
```

## 3. Rayls Public Mainnet

- **Endpoint:** `https://mainnet-rpc.rayls.com/`
- **HTTP status:** `200` for all three calls
- **Chain ID:** `72,957` (`0x11cfd`)
- **Client version reported by endpoint:** `1.5.3`
- **Client build identifier reported by endpoint:** `6611b476d571e09b10b7e580a82e218cd68696b0`
- **Block height:** `15,712,632` (`0xefc178`)
- **Evidence status:** **RUNTIME VERIFIED** for Public Mainnet chain ID `72957`.

Raw response bodies:

```text
{"jsonrpc":"2.0","id":1,"result":"0x11cfd"}
{"jsonrpc":"2.0","id":2,"result":"1.5.3 (6611b476d571e09b10b7e580a82e218cd68696b0)"}
{"jsonrpc":"2.0","id":3,"result":"0xefc178"}
```

## 4. Cross-check against Axyl source

The inspected Axyl source file [`network.rs`](https://github.com/raylsnetwork/axyl/blob/580419b6394b083f55bbd32c1ae2396c4a459d65/crates/infrastructure/types/src/network.rs) at commit `580419b6394b083f55bbd32c1ae2396c4a459d65` defines these built-in network profile IDs:

| Axyl profile | Chain ID |
|---|---:|
| Mainnet | `72957` |
| Testnet | `7295799` |
| Devnet | `503` |
| Local | `487` |

**Evidence status:** **SOURCE OBSERVATION**. The Public Mainnet and Public Testnet RPC values observed above match the `Mainnet` and `Testnet` values in this source mapping.

The official deployment guide also describes Rayls Mainnet as an **external public settlement chain** with chain ID `72957`, while the participant deploys its own Axyl Privacy Node and Private Network Hub. The official CLI source maps the `rayls-testnet` public-chain preset to the Testnet RPC endpoint and chain ID `7295799`.

This is a scope clarification for the Public Chain results. It is not evidence that the same profile IDs are used by every private Sovereign deployment, and the endpoint-reported client commit identifiers have not been independently mapped to the inspected Axyl commit.

## 5. Keep Sovereign claims separate

The Rayls Sovereign architecture documentation separately lists:

- Sovereign Mainnet: `487` — **OFFICIAL CLAIM**.
- Sovereign Testnet: `2017` — **OFFICIAL CLAIM**.

These claims are not rewritten or replaced by the Public Chain RPC observations in this record. The inspected Axyl source mapping matching Public Chain runtime values does **not** resolve the Sovereign documentation/runtime mapping question.

### Sovereign Testnet candidate RPC attempt

The inspected Axyl source script declares `RPC_ENDPOINT=https://rpc.testnet.rayls` and `CHAIN_ID=2017`. A read-only attempt from the user's terminal against that candidate endpoint failed with:

```text
curl: (6) Could not resolve host: rpc.testnet.rayls
HTTP_STATUS: 000
```

Methods attempted: `eth_chainId`, `net_version`, `web3_clientVersion`, `eth_blockNumber`.

**Evidence status:** **UNRESOLVED**. This is a DNS resolution failure from the testing environment, not an RPC response and not proof that the Sovereign Testnet network or endpoint is unavailable. No Sovereign runtime chain ID was measured.


## 5.1 Chain-ID field semantics — correction review, 4 December 2026

The companion verification ledger now separates two different kinds of number:

- `chain_id_decimal` is reserved for a value actually returned by an `eth_chainId` RPC response. It remains populated for the Public Testnet (`7295799`) and Public Mainnet (`72957`) observations only.
- `source_declared_chain_id_decimal` records a value stated by documentation or source code, without implying an RPC response. Sovereign Mainnet `487` and Sovereign Testnet `2017` are recorded here as source declarations. The candidate endpoint script's `2017` is also recorded here, not as a measured chain ID.

Accordingly, the `chain_id_decimal` field is blank for S6C-062, S6C-063 and S6C-064. The raw RPC JSON is unchanged. This is a ledger-schema correction only; no RPC request was repeated and no network transaction was performed.

## 6. Evidence status matrix

| Proposition | Status | Basis |
|---|---|---|
| Public Testnet chain ID `7295799` | **RUNTIME VERIFIED** | HTTPS JSON-RPC `eth_chainId`, HTTP 200 |
| Public Mainnet chain ID `72957` | **RUNTIME VERIFIED** | HTTPS JSON-RPC `eth_chainId`, HTTP 200 |
| Axyl built-in Mainnet/Testnet mapping | **SOURCE OBSERVATION** | Fixed Axyl source commit `580419b6394b083f55bbd32c1ae2396c4a459d65` |
| Sovereign Mainnet chain ID `487` | **OFFICIAL CLAIM** | Rayls Sovereign architecture documentation |
| Sovereign Testnet chain ID `2017` | **OFFICIAL CLAIM** | Rayls Sovereign architecture documentation |
| Sovereign Testnet runtime chain ID | **UNRESOLVED** | Candidate endpoint DNS resolution failed; no RPC response |

## 7. Interpretation and limits

1. The two Public Chain runtime chain IDs were directly returned by their named RPC endpoints and match the corresponding Axyl source profile values.
2. The reported client versions and build identifiers are values returned by `web3_clientVersion`. This check does not independently prove the source commit corresponding to either deployed binary.
3. The block heights are direct `eth_blockNumber` results. Their decimal representations are deterministic conversions of the captured hexadecimal strings; no block hash or block content was requested.
4. The public endpoint checks do not establish the runtime chain IDs of private institution-operated Sovereign nodes.
5. The Sovereign values `487` and `2017` remain official documentation claims. The Sovereign Testnet runtime remains unresolved.
6. The earlier Stage 6 discrepancy finding is not deleted, silently edited or marked resolved by this follow-up.

## 8. Source references

- [Axyl network profile source at fixed commit](https://github.com/raylsnetwork/axyl/blob/580419b6394b083f55bbd32c1ae2396c4a459d65/crates/infrastructure/types/src/network.rs) — source observation.
- [Rayls public network deployment guide](https://github.com/raylsnetwork/rayls-sovereign-docs/blob/fb802b267a200771de61a89a3cebf14da708c6d8/docs/deploy/network/index.md) — distinguishes the external Public Mainnet from the participant-deployed Privacy Node.
- [Rayls CLI public Testnet preset at fixed commit](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/docker/docker_config.go) — lists the Public Testnet endpoint and chain ID.
- [Rayls Sovereign architecture documentation](https://docs.rayls.com/docs/rayls-sovereign-architecture) — separate Sovereign Mainnet/Testnet chain ID claims.
- [Axyl test-and-attest script at fixed commit](https://github.com/raylsnetwork/axyl/blob/580419b6394b083f55bbd32c1ae2396c4a459d65/etc/test/test-and-attest.sh) — source reference for the unverified Sovereign Testnet candidate endpoint and `2017` value; source inspected only, script not executed.

Companion evidence: `evidence/explorer-rpc/rayls-public-chain-rpc-check-2026-12-03.json`  
Verification ledger: `analysis/rayls-public-chain-rpc-verification-ledger-2026-12-03.csv`


## 9. Evidence status boundary confirmed during 4 December Stage 7 reconciliation

This report's `RUNTIME VERIFIED` labels apply only to the two named Rayls **Public Chain** RPC endpoints and only to the chain ID values directly returned in the user-supplied terminal capture. They do not establish any private Sovereign deployment, Hub topology, role mapping, governance service or key custody. The Sovereign Mainnet/Testnet values remain `OFFICIAL_CLAIM` and their runtime values remain unresolved. No Stage 7 documentation claim, including operator visibility or role behavior, is promoted to runtime-verified by this RPC evidence.
