# Rayls Week 1 — Stage 7 Review Correction Pack

**Correction review date:** 4–5 December 2026
**Repository:** `akira01111/rayls-week1-private-evm-research`
**Target branch:** `stage7-correction-integration-2026-12-04` (pre-existing branch)
**Base branch:** `stage6-provider-verification-2026-12-03`
**Integration parent HEAD:** `ea582cc82e00a2b8ff52b348e9dc836a9e7f2815`

## Scope and safety

This is the Stage 7 correction record integrated on the pre-existing target branch after verifying that its HEAD was `ea582cc82e00a2b8ff52b348e9dc836a9e7f2815`. The integration is limited to the seven files listed in this record. It does not change `main`, merge branches, delete files, or alter evidence outside the approved scope. The containing commit SHA is reported in the final execution report rather than embedded in this file, because that would make this artifact self-referential.

## Corrections applied

1. Rayls Hub validator visibility retains the exact Enygma observer table: visible commitments, nullifiers, encrypted messages, participants (up to six), token/time and mint/burn metadata; hidden transfer amounts, other recipients and sending wallet. The architecture-level proposition that an individual Hub validator cannot decrypt Private Network traffic merely by participating in consensus is now `OFFICIAL_CLAIM` in ST7-R15, following the Reddit clarification attributed to a Rayls team/moderator (received/reviewed 2026-12-05). The Reddit account identity was not independently authenticated. Pinned governance/relayer code is recorded separately as `SOURCE_OBSERVATION`.
2. Rayls operator view-key/read-only boundary, role separation and Hub/validator versus governance-listener distinction are explicit in the report, claim ledger and matrix.
3. Prividium off-chain data operator terminology no longer implies a separately verified DA role; forced L1-to-L2 bypass finding remains retained.
4. Polygon AltDA documentation now records experimental status, version pinning, missing-data/no-recovery consequence, Keccak-only commitment support, hardcoded 30-second HTTP timeout, excluded server/challenge components and institution/managed-service deployment patterns.
5. Claim-source references are regenerated from the corrected claim ledger; reverse-only and forward-only source backlinks are checked. Besu claims include the pinned documentation-source snapshot where registered.
6. RPC ledger now separates measured `chain_id_decimal` from `source_declared_chain_id_decimal`; Sovereign values remain source claims, not runtime RPC observations. The raw RPC JSON is copied byte-for-byte unchanged.
7. Stage 6 source register correction copy updates only `claim_ids_supported` backlinks for RPC claims; all 45 existing source records and all other fields are preserved.
8. The exact Rayls `/docs/auditing` URL is not labelled stale. The reviewer crawler returned an older Private Subnets/Diffie-Hellman snapshot (tool metadata says crawled 9 months ago; the page footer says updated 4 months ago), while the user reports a direct 4 December 2026 browser view with the new ML-KEM/operator model. Direct origin fetch failed DNS from the reviewer environment. The cause (origin content change, cache/crawl lag, redirect/route mismatch) remains `UNKNOWN` (ST7-R16). Current substantive operator-view claims are supported separately by the current indexed official pages `/docs/operating-a-rayls-private-network`, `/docs/enygma-privacy-and-auditing` and `/docs/private-network-roles`.
9. ST7-R07 and ST7-R08 are now documentation-only `OFFICIAL_CLAIM` entries. Their pinned setup-task observations are separate `SOURCE_OBSERVATION` entries ST7-R07-SRC and ST7-R08-SRC. No deployed AccessManager state was inspected.
10. ST7-R15 explicitly transitions from `UNKNOWN` (2026-12-04) to `OFFICIAL_CLAIM` (2026-12-05). The reason is the Reddit clarification attributed to a Rayls team/moderator that consensus participation alone does not grant individual Hub validators decryption capability; the operator ML-KEM-768 secret key and decryption workflow are assigned to governance services. The account identity is not independently authenticated.
11. Pinned `rayls-sovereign-pnh-governance/cmd/listener/adapters/crypto/decryptor.go` and `rayls-sovereign-relayer/cts/service/encrypt.go` are added as separate `SOURCE_OBSERVATION` records at immutable commits. No build, runtime or deployment conformance test was performed.
12. ST7-R17 is added as `UNKNOWN` solely for named-deployment key custody, governance/validator process isolation, network/API ACLs, and access to governance services or decrypted data. It does not preserve the former architecture-level uncertainty in ST7-R15.

## Seven integrated artefacts

Only these seven files are updated in the integration commit:

- `research/stage7-architecture-access-boundary-review-2026-12-03.md`
- `analysis/claim-ledger-stage7-2026-12-03.csv`
- `analysis/access-visibility-matrix-stage7-2026-12-03.csv`
- `sources/source-register-stage7-2026-12-03.csv`
- `REVIEW-CORRECTIONS-2026-12-04.md`
- `VALIDATION-SUMMARY.json`
- `SHA256SUMS.txt`

The existing RPC evidence, original archive, Stage 6 source register and other supporting files are preserved unchanged.

## Validation results

- Stage 7 claims: 43 (29 `OFFICIAL_CLAIM`, 9 `SOURCE_OBSERVATION`, 1 `INFERENCE`, 4 `UNKNOWN`)
- Stage 7 source records: 33
- Stage 7 access-visibility matrix rows: 32
- Stage 7 claim/source/matrix cross-references: PASS
- CSV row widths and duplicate IDs: PASS
- JSON parsing: PASS
- SHA-256 manifest entries: 11; `sha256sum -c SHA256SUMS.txt`: PASS
- ST7-R15 transition and ST7-R17 deployment-only scope: PASS
- Reddit attribution retained without independent account authentication: PASS
- Source-code evidence classified as `SOURCE_OBSERVATION`, not runtime evidence: PASS
- No new claim promoted to runtime-verified

## Integration record

- Target branch existed before integration: `stage7-correction-integration-2026-12-04`
- Parent HEAD checked before integration: `ea582cc82e00a2b8ff52b348e9dc836a9e7f2815`
- `main` HEAD before and after integration: `81784cc8b8179285563e79a618af70f091043592`
- Exactly seven tracked paths updated; no paths outside the approved list changed
- One integration commit created and pushed to the target branch; its SHA is supplied in the final execution report and intentionally not embedded in this self-referential file

## Stage disposition

**Stage 7 remains OPEN pending user review and sign-off. Stage 8 remains HELD.** The `/docs/auditing` route/version discrepancy remains UNKNOWN; do not describe it as a stale source. No claim has been elevated to runtime-verified.

The review is source/documentation-level only. The architecture-level Hub-validator decryption proposition is no longer `UNKNOWN`; deployment-specific key custody, process isolation, network/API ACLs, and access to governance services or decrypted data remain `UNKNOWN` in ST7-R17. No named production deployment, deployed service configuration, Polygon AltDA recovery operation, or the other provider-specific production configurations were independently tested.

## Additive integration — four Stage 7 source-review addenda (5 December 2026)

Following the original seven-file correction integration, the user accepted closure at **documentation/source-review scope**. The four addenda previously maintained separately are now integrated into the central Stage 7 evidence set. This is an additive extension; it does not rewrite the historical scope or validation record of the original seven-file integration.

### Integrated findings

- Governance Audit API audit route groups are registered without the application's `RequireAuth` middleware argument in the reviewed router source. Deployment ingress/proxy controls remain uninspected.
- CTS gRPC uses client-certificate mTLS and TLS 1.3 in the inspected source. Per-method certificate-identity authorization is not visible in the reviewed registration/handler path; that bounded absence does not establish reachability or unauthorized access.
- Reviewed CTS RPC responses include Payment Spend Secret Key bytes, ECDSA private signing-key material, decrypt plaintext bytes, and other cryptographic outputs. These are distinct materials and are not evidence of unauthorized retrieval.
- On-chain `RELAYER` signing-address authorization is distinct from CTS RPC caller authorization.
- CLI-generated Compose/NATS findings (shared writable certificate volume and `verify:false`) are limited to the inspected generator/demo configuration.
- Governance Listener source imports the operator Rayls View ML-KEM-768 key and processes participant view-key material in the audit path. API/Flagger share the complete configuration type; conditional structural access is recorded as an inference, not proof that a populated secret is deployed to those processes.

### Central evidence record extension

- Added 16 claims: `ST7-API-001`, `ST7-CTS-001` through `ST7-CTS-010`, and `ST7-GOV-001` through `ST7-GOV-005`.
- Added 11 actor/control-surface rows to the access-visibility matrix.
- Added 8 pinned source records to the Stage 7 source register.
- Added `STAGE7-FINAL-CLOSURE-CHECKLIST-2026-12-05.md`.
- Updated the Stage 7 architecture review, this correction record, validation summary, and SHA-256 manifest.

### Accepted closure scope and residuals

Named-production-deployment verification is no longer a prerequisite for closing this documentation/source-review stage. The original provider deployment checks remain residual UNKNOWN work. In particular ST7-R16, ST7-R17, ST7-P05 and ST7-PC05 remain UNKNOWN. No claim is promoted to runtime-verified, no vulnerability or production exposure is asserted, and Stage 8 remains HELD.

### Current validation disposition

The final claim/source/matrix counts and checksum result are recorded in `VALIDATION-SUMMARY.json` and `SHA256SUMS.txt`. Stage 7 remains OPEN until the user reviews the completed checklist and explicitly signs off.
