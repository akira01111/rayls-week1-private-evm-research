# Stage 6 Follow-up — Polygon CDK Lifecycle and Avalanche L1 EVM Packaging

**Access date:** 3 December 2026  
**Parent branch:** `stage6-provider-verification-2026-12-03`  
**Purpose:** Correct and extend the first-pass Stage 6 provider screen.  
**Method:** Read-only inspection of official product documentation, official source repositories, fixed commits, generated version matrices and release metadata. No build, deployment, node launch, test transaction or wallet action was performed.

## 1. Why this follow-up exists

The initial Stage 6 report grouped Polygon CDK under a single framework label and described Subnet-EVM's move into AvalancheGo too broadly. The additional primary-source checks show that both cases require more precise version and binary boundaries.

This document is an additive correction. It does not delete the earlier Stage 6 snapshot. When interpreting the candidate matrix, use the update rows in `research/provider-qualification-matrix-stage6-follow-up-2026-12-03.csv` for the current P03/P04 status and the new P13 historical entry.

## 2. Polygon CDK — separate the new privacy announcement from the retired legacy stack

### 2.1 The legacy CDK node/Validium stack is retired

The official `0xPolygon/cdk` repository is archived. Its README says that the legacy CDK node, Validium node, sequence sender and data-availability committee stack has been retired, is no longer maintained, and will not receive bug fixes, security patches or releases. The README directs developers to `cdk-op-reth` for the execution client/node and `aggkit` for Agglayer connectivity.

This is a statement about that legacy source stack. It does **not** prove that historical deployed chains stopped operating or were migrated.

### 2.2 Current cdk-op-reth runbook does not prove the exact private Validium profile

The official `0xPolygon/cdk-op-reth` runbook describes OP Stack rollups connected to Agglayer. It distinguishes a Pessimistic Proof path from a Full Execution Proof (FEP) path. The runbook lists OP-Succinct configuration under the FEP path.

Separately, Polygon's 12 May 2026 product article announces an institution-private Validium profile using OP Stack in OP-Succinct Validium mode, Succinct SP1 Hypercube proving and institution-operated AltDA.

These are not automatically the same configuration. The sources inspected for this follow-up do not link the May 2026 privacy profile to a specific maintained cdk-op-reth code release, a versioned deployment manifest or a named institution deployment. It would be an unsupported inference to treat the OP-Succinct FEP runbook as proof of the separately announced OP-Succinct Validium implementation.

### 2.3 Kurtosis matrix is a dev/test record

The official `0xPolygon/kurtosis-cdk` README says its package is for development and testing only and is not for production. Its generated version matrix still lists a `cdk-erigon-validium` test environment with `cdk-node 0.5.4`, `cdk-erigon 2.61.24` and `cdk-data-availability 0.0.13`.

That is evidence that the test/dev matrix still records a legacy Validium configuration. It does not override the legacy-stack retirement notice and does not establish current production support.

### 2.4 Polygon candidate disposition

Keep two distinct entries:

- **P03 — Polygon CDK 2026 institution-private configuration:** an officially announced private-chain configuration candidate. The exact implementation/release mapping to the maintained cdk-op-reth stack and any named production deployment remain unknown.
- **P13 — Polygon CDK legacy node/Validium stack:** archived/retired historical tooling. A remaining dev/test matrix entry must not be treated as evidence of a supported production offer.

## 3. Avalanche L1 — distinguish Coreth from Subnet-EVM

### 3.1 AvalancheGo monorepo and binary layout

The current AvalancheGo release guide distinguishes two components:

- **Coreth** under `graft/coreth/`: C-Chain types, parameters and precompiles compiled into AvalancheGo.
- **Subnet-EVM** under `graft/subnet-evm/`: a separate VM plugin released as a separate binary.

The Subnet-EVM README says it runs in a separate process from AvalancheGo and communicates with it over local gRPC. It identifies Subnet-EVM as the VM for Subnet Contract Chains and says it implements the EVM.

Therefore, the earlier shorthand that Subnet-EVM was simply “integrated into AvalancheGo” was too imprecise. Its source is now in the AvalancheGo monorepo, but the plugin remains a distinct binary/process. The archive of the old standalone GitHub repository does not mean the VM was discontinued.

### 3.2 EVM fork support is bounded

The inspected Subnet-EVM README says the documented Subnet-EVM fork is Cancun and does not yet support newer hardforks such as Pectra. It specifically warns that contracts compiled with a newer Solidity default target may emit unsupported instructions, and advises setting Solidity's `evmVersion` to `cancun` for Subnet-EVM or C-Chain deployments.

The AvalancheGo v1.15.3 release was published on 5 November 2026. Its release notes state that the plugin version remains 47 and is compatible with AvalancheGo v1.15.2; release assets include separate Subnet-EVM binaries for Linux amd64/arm64 and macOS.

These are source/documentation and release observations, not an independently executed EVM conformance test. Any concrete L1 must be tied to the exact VM/plugin release it runs.

### 3.3 Private L1 visibility configuration is node-specific

Current Avalanche documentation states:

- Subnets are public by default.
- `validatorOnly` defaults to `false`.
- With `validatorOnly=true`, that node does not expose Subnet block contents to non-validator peers through P2P.
- Every validator must set the option for a full private Subnet.
- `allowedNodes` can permit named non-validator NodeIDs to sync when `validatorOnly=true`.

This is a P2P/block-content visibility control. It is not a complete policy for transaction submission, account access, contract deployment, validator admission or governance. It does not by itself prove that any particular L1 uses the configuration.

### 3.4 Avalanche candidate disposition

P04 remains an enabling L1 framework, not one direct private-chain product. The current EVM implementation detail is now recorded accurately: Coreth is compiled into AvalancheGo, while Subnet-EVM is a separate plugin binary. The private-boundary claim remains configuration-dependent until a concrete L1's node settings and non-member visibility are checked.

## 4. Matrix updates

The companion CSV provides additive matrix rows with the same 15-column schema as the Stage 6 matrix:

- **P03:** now refers specifically to the 2026 institution privacy configuration, with exact current implementation mapping unresolved.
- **P04:** records the Coreth/Subnet-EVM binary distinction and the documented Cancun-not-Pectra scope.
- **P13:** adds the retired legacy CDK node/Validium stack as historical tooling.

These rows do not qualify a named customer deployment.

## 5. Remaining questions

1. Which maintained code release and deployment manifest implement the May 2026 Polygon institution-private Validium profile?
2. Is there an independently inspectable named current private Polygon CDK deployment, and which exact execution, sequencer and AltDA versions does it run?
3. For a concrete Avalanche L1, which VM/plugin binary is configured, and what are the actual `validatorOnly` and `allowedNodes` settings on every validator?
4. What independent test proves that non-members cannot read the relevant data or submit/deploy transactions under the concrete network's policies?

## 6. Evidence boundary

No named current private Polygon CDK or Avalanche L1 production deployment was independently verified by this follow-up. Official product announcements and source/release records are not interchangeable with a live deployment inspection.

## 7. New additive files

- `research/provider-qualification-matrix-stage6-follow-up-2026-12-03.csv`
- `sources/source-register-stage6-follow-up-2026-12-03.csv`
- `analysis/claim-ledger-stage6-follow-up-2026-12-03.csv`

The original Stage 6 files remain as the first-pass snapshot. This follow-up is a separate, dated correction layer.
