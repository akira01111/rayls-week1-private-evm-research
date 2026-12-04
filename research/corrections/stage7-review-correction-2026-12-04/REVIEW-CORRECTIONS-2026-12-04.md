# Rayls Week 1 — Stage 7 Review Correction Pack

**Correction review date:** 4 December 2026
**Repository:** `akira01111/rayls-week1-private-evm-research`
**Proposed target branch:** `stage7-correction-integration-2026-12-04` (not created)
**Base branch:** `stage6-provider-verification-2026-12-03`
**Baseline HEAD:** `1e5b884a2bd707a6f6799a447e55b4861c1b828c`

## Scope and safety

This is a separate proposed correction bundle built from the eight files uploaded by the user. It does not access or modify the Codespaces working tree. No file in GitHub was written, staged, committed, pushed, merged or deleted. Original uploaded files remain preserved separately at `/mnt/data/rayls_stage7_audit_original/`.

## Corrections applied

1. Rayls Hub validator visibility now reflects the exact Enygma observer table: visible commitments, nullifiers, encrypted messages, participants (up to six), token/time and mint/burn metadata; hidden transfer amounts, other recipients and sending wallet. Individual validator ability to independently decrypt arbitrary Hub traffic remains `UNKNOWN`.
2. Rayls operator view-key/read-only boundary, role separation and Hub/validator versus governance-listener distinction are explicit in the report, claim ledger and matrix.
3. Prividium off-chain data operator terminology no longer implies a separately verified DA role; forced L1-to-L2 bypass finding remains retained.
4. Polygon AltDA documentation now records experimental status, version pinning, missing-data/no-recovery consequence, Keccak-only commitment support, hardcoded 30-second HTTP timeout, excluded server/challenge components and institution/managed-service deployment patterns.
5. Claim-source references are regenerated from the corrected claim ledger; reverse-only and forward-only source backlinks are checked. Besu claims include the pinned documentation-source snapshot where registered.
6. RPC ledger now separates measured `chain_id_decimal` from `source_declared_chain_id_decimal`; Sovereign values remain source claims, not runtime RPC observations. The raw RPC JSON is copied byte-for-byte unchanged.
7. Stage 6 source register correction copy updates only `claim_ids_supported` backlinks for RPC claims; all 45 existing source records and all other fields are preserved.
8. The exact Rayls `/docs/auditing` URL is not labelled stale. The reviewer crawler returned an older Private Subnets/Diffie-Hellman snapshot (tool metadata says crawled 9 months ago; the page footer says updated 4 months ago), while the user reports a direct 4 December 2026 browser view with the new ML-KEM/operator model. Direct origin fetch failed DNS from the reviewer environment. The cause (origin content change, cache/crawl lag, redirect/route mismatch) remains `UNKNOWN` (ST7-R16). Current substantive operator-view claims are supported separately by the current indexed official pages `/docs/operating-a-rayls-private-network`, `/docs/enygma-privacy-and-auditing` and `/docs/private-network-roles`.
9. ST7-R07 and ST7-R08 are now documentation-only `OFFICIAL_CLAIM` entries. Their pinned setup-task observations are separate `SOURCE_OBSERVATION` entries ST7-R07-SRC and ST7-R08-SRC. No deployed AccessManager state was inspected.

## Corrected artefacts

- `research/stage7-architecture-access-boundary-review-2026-12-03.md`
- `analysis/access-visibility-matrix-stage7-2026-12-03.csv`
- `analysis/claim-ledger-stage7-2026-12-03.csv`
- `sources/source-register-stage7-2026-12-03.csv`
- `evidence/explorer-rpc/rayls-public-chain-rpc-check-2026-12-03.json` (unchanged copy)
- `research/rayls-public-chain-rpc-verification-2026-12-03.md` (ledger semantics addendum)
- `analysis/rayls-public-chain-rpc-verification-ledger-2026-12-03.csv`
- `sources/source-register-stage6-2026-12-03.csv` (corrected copy; no repository overwrite)

## Validation results

- Stage 7 claims: 42
- Stage 7 source records: 30
- Stage 7 matrix rows: 31
- Stage 6 source register records: 45
- Stage 7 claim/source/matrix cross-references: PASS
- Stage 6 RPC ledger/source backlinks: PASS
- CSV row widths and duplicate IDs: PASS
- JSON parsing and raw-response/parsed-response equality: PASS
- Stage 6 non-backlink fields preserved: PASS
- Raw JSON unchanged from uploaded original: PASS

## Stage disposition

**Stage 7 remains OPEN pending user review and sign-off. Stage 8 remains HELD.** The `/docs/auditing` route/version discrepancy remains UNKNOWN; do not describe it as a stale source. No claim has been elevated to runtime-verified.

The review is source/documentation-level only. No named production deployment, deployed service configuration, validator key custody, Polygon AltDA recovery operation, or the other provider-specific production configurations were independently tested.
