# Experiment 2 — Enygma Public Testnet Historical Transaction and Governance Analysis

**Classification:** Historical on-chain evidence analysis (read-only)  
**Evidence cut-off:** 28 November 2026  
**Historical transaction date:** 21 November 2026  
**Investigation dates:** 27–28 November 2026  
**Status:** Main investigation complete within the defined scope; historical-state and attribution limitations remain open  
**Primary source report:** [Enygma consolidated findings in the separate research repository](https://github.com/akira01111/rayls-private-transactions-research/blob/main/analysis/rayls-enygma/enygma-findings-summary-2026-11-28.md)

## 1. Purpose and classification

This experiment is a retrospective analysis of a historical Enygma Public Testnet transaction and its associated receipt, current SharedVault source, proxy history, and OwnerMultisig governance records. It is **not** a new deployment, a newly submitted transaction, or a live two-participant Private Network test.

The source evidence is maintained in the separate `rayls-private-transactions-research` repository. This file records only the findings relevant to the current research project; it does not copy the source report or its underlying JSON evidence files.

**Scope distinction:** Enygma Public is described in the source report as a testnet pilot on Rayls Public Chain. It is not a separate private-EVM blockchain. This experiment therefore provides a case study of private-transaction artifacts and public observability, not proof that Enygma Public is a private EVM network or a direct private-chain product.

## 2. Historical transaction — direct observations

| Field | Recorded value |
|---|---|
| Transaction | `0x09edab2bb8914aea3c905608ea9fcd09c056a470a5e150df03e0b324eff525bb` |
| Network | Rayls Enygma Public Testnet |
| Chain ID | `7295799` |
| Date/time | 21 November 2026, 09:40:42 UTC (16:40:42 WIB) |
| Block | `24,825,928` |
| Method | `transferV2` (`0xaacd552c`) |
| Result | Successful |
| Receipt shape | One input, three outputs, ten statement elements |
| Public logs | One Nullifier, three Commitment, three EncryptedNote events |

The decoded statement's Nullifier and three commitment values match their corresponding public events. Statement[7] converts to the SharedVaultProxy address.

**What this supports:** a public observer can verify that the transaction was included and inspect its emitted cryptographic artifacts.

**What this does not reveal from the receipt alone:** plaintext sender, recipient, amount, token identity, or the owner of each encrypted output.

Statement[8] contains the observed integer `4416000000000000000`. The report notes that current generated source places a fee-like field at offset 8, but the historical source/circuit binding, token denomination, decimals, and total-fee interpretation are not established. It must not be described as a verified RLS fee. The transaction used `transferV2`, not `partialWithdrawWithRelayerFee`; comments for that separate function do not establish the purpose or owner of output 3 here.

## 3. Supplied video — supporting context only

The source report describes a user-supplied video of approximately 185.53 seconds at 1280×720, showing a wallet flow with a displayed 6 RLS amount, a completion/receipt view, and the Explorer page containing the same historical transaction hash.

This is visual corroboration of the 21 November historical flow, not a second transaction or independent proof that the wallet's displayed sender/recipient labels map to on-chain identities. The source repository records a redacted public copy; the unredacted original is not in that public repository.

A fresh self-submitted payment requirement, if separately required by the quest, remains pending. This historical transaction must not be represented as a new transaction completed for such a requirement.

## 4. SharedVault source and governance chronology

The Explorer-associated implementation `0x937471b6acdad0c77d6874d0546d6009e09cd3f0` was verified on 27 November 2026. Its current source maps the one-input/three-output/ten-statement-element receipt shape to the current `VK_ID_ERC20_JOINSPLIT_RELAYER` slot 3, checks the vault address at statement[7], and checks the ciphertext hash at the final statement position.

This is a current-source/receipt-shape comparison. It does **not** prove that this source version or slot 3 was active at the historical transaction block.

The source report's directly confirmed OwnerMultisig chronology includes:
- Proposal 5: 4 November 2026, block 22,380,723, implementation `0x3a3f95cf53d4a0bd99d9afb3c785cd969cefdf39`.
- Proposal 10: 11 November 2026, block 23,399,976, implementation `0xad9667049f14d1757d147f652c41dc241c57091c`.
- Historical transfer: 21 November 2026, block 24,825,928.
- Proposal 13: 26 November 2026, block 25,699,353, implementation `0x9644667cc096964bafb6a533d57873544fbfb956`.
- Proposal 16: 27 November 2026, block 25,714,062, implementation `0x937471b6acdad0c77d6874d0546d6009e09cd3f0`.

The current OwnerMultisig getter returned 24 proposals (IDs 0–23). Ten directly target SharedVaultProxy; four contain direct upgrade actions and six direct `grantRole` actions. The scoped role review found that proposals 3 and 4 granted `DEFAULT_DVP_ROLE` before the historical transfer. The reviewed `0xad966...` source gates UUPS upgrades with `DEFAULT_OWNER_ROLE`; none of the six reviewed direct proxy grant proposals granted that role.

Together, the confirmed direct upgrade chronology and scoped role review support `0xad966...` as the **best-supported historical implementation reconstruction** for 21 November. This is a reconstruction, not direct proof of the historical implementation slot.

## 5. Unresolved items and evidence limits

The source report does not establish:
1. The historical EIP-1967 implementation-slot value at blocks 24,825,927/24,825,928; the RPC reported that state at the target block was pruned.
2. Whether an indirect or non-multisig administrative path changed the proxy outside the 24-entry direct proposal scan.
3. The verifier key/circuit actually deployed and used at the historical block.
4. The specific ERC-20 token ID, denomination, or decimals for the encrypted notes.
5. The meaning of statement[8] as a historical fee or the owner of the third output note.
6. An independently successful decryption through the deployment auditor key.

The RPC range scan and Explorer address-level log endpoint also did not expose the known creation `Upgraded(address)` event visible in the transaction-specific Explorer record. Those range/index endpoints are not a complete historical proxy-upgrade history.

## 6. Research relevance

This evidence supports a carefully bounded case study of how a shielded transaction can leave publicly verifiable artifacts while withholding plaintext payment details from ordinary observers. It also shows why source-version attribution, historical state, upgrade governance, and auditor disclosure controls matter when assessing institutional privacy.

It may inform comparisons of information visibility and control models across Ethereum, Canton, Corda, and Rayls Enygma. It does not establish production readiness, complete confidentiality from all operators, or independent auditor-decryption success.

## 7. Source of record

The detailed report and underlying evidence remain in the original research repository:

- [Consolidated findings report](https://github.com/akira01111/rayls-private-transactions-research/blob/main/analysis/rayls-enygma/enygma-findings-summary-2026-11-28.md)
- [Original Enygma analysis directory](https://github.com/akira01111/rayls-private-transactions-research/tree/main/analysis/rayls-enygma)

No source JSON files, video files, or other raw evidence were copied into this repository. The linked source report is the record of the underlying investigation.
