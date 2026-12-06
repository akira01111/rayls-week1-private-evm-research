# Rayls chain ID findings — Sovereign vs Public Chain

**Check date:** 6 December 2026 (Asia/Jakarta)  
**Research question context:** distinguish documented Sovereign IDs from runtime-checked Public Chain IDs.

## Findings

| Environment | Chain ID | Evidence class | What is established |
|---|---:|---|---|
| Rayls Sovereign Production Mainnet | `487` | OFFICIAL DOCUMENTATION CLAIM | The Sovereign configuration documentation lists 487 for Production (mainnet). No Sovereign Mainnet RPC runtime check was completed. |
| Rayls Sovereign default Devnet | `2017` | OFFICIAL DOCUMENTATION CLAIM | The same documentation lists 2017 for Devnet (default). The document calls it Devnet; this alone does not prove a currently operating public testnet endpoint. |
| Historical Axyl test-and-attest configuration | `2017` | HISTORICAL SOURCE OBSERVATION | A legacy script pairs `https://rpc.testnet.rayls` with chain ID 2017. The script is now retained for historical reference and is not part of the active build/release flow. |
| Rayls Public Mainnet | `72,957` | RUNTIME OBSERVATION | The previously preserved read-only RPC check returned `0x11cfd` (= 72,957) from `https://mainnet-rpc.rayls.com/`. |
| Rayls Public Testnet | `7,295,799` | RUNTIME OBSERVATION | The read-only RPC check returned `0x6f5337` (= 7,295,799) from `https://testnet-rpc.rayls.com/`. |

## Critical distinction

The values **487** and **2017** are documented for Rayls Sovereign configuration. They must not be substituted with the Public Chain values or described as runtime-confirmed without querying an authorized Sovereign node.

The public Testnet endpoint returning **7,295,799** is a control observation for the Rayls Public Chain. It does not validate the Sovereign Devnet chain ID.

## Historical endpoint check

The old Axyl script `etc/test/test-and-attest.sh` included:
- `RPC_ENDPOINT="https://rpc.testnet.rayls"`
- `CHAIN_ID=2017`

The script remained present in several historical revisions, including:
- [Axyl script at commit `c08dd6e9936995007d636b3d24f6053dff8c3ad0`](https://github.com/raylsnetwork/axyl/blob/c08dd6e9936995007d636b3d24f6053dff8c3ad0/etc/test/test-and-attest.sh)
- [Axyl script at commit `0a89e6f0c235dd7794bb98707d24c5d9477efd4d`](https://github.com/raylsnetwork/axyl/blob/0a89e6f0c235dd7794bb98707d24c5d9477efd4d/etc/test/test-and-attest.sh)

The current Axyl repository [Actions documentation](https://github.com/raylsnetwork/axyl/blob/main/.github/ACTIONS.md) states that the on-chain attestation contract was retired and that the script and `make attest` target are retained for historical reference only, not as part of the active build or release flow. Therefore, the old script is evidence of a historical configuration, not proof of an active Sovereign Testnet RPC service.

## DNS observation and limitation

During the 6 December 2026 read-only check, the hostname `rpc.testnet.rayls` did not resolve in the user's environment. Cloudflare and Google DNS-over-HTTPS queries returned NXDOMAIN, and the local resolver also returned no address.

This establishes only that the queried hostname did not resolve through those checks at that time. It does **not** prove that the Sovereign Testnet does not exist, that the chain is unavailable, or that another managed-instance endpoint cannot be provisioned.

## Sources

- [Rayls Sovereign node configuration — chain ID table](https://docs.rayls.com/docs/deploy/privacy-node/configuration) — lists Production Mainnet 487 and Devnet (default) 2017.
- [Axyl historical attestation script](https://github.com/raylsnetwork/axyl/blob/0a89e6f0c235dd7794bb98707d24c5d9477efd4d/etc/test/test-and-attest.sh) — historical endpoint and chain ID pairing.
- [Axyl Actions documentation](https://github.com/raylsnetwork/axyl/blob/main/.github/ACTIONS.md) — says the attestation script is retained for historical reference and is not part of active CI/release flow.
- [Rayls Public Testnet RPC](https://testnet-rpc.rayls.com/) and [Rayls Public Mainnet RPC](https://mainnet-rpc.rayls.com/) — endpoints used for the public-chain observations.

## Bottom line

**Sovereign 487 and 2017 remain documentation-level claims; Public Chain 72,957 and 7,295,799 are runtime-observed values.** Do not merge these evidence classes or call the historical `rpc.testnet.rayls` script an active endpoint.
