# Rayls Deep Answer — Week 1

**Research question:** What is a private EVM blockchain, and who offers one?

This repository presents the adjudicated findings for the Week 1 research question. The active view is limited to findings, their claim/source map, supporting technical evidence, and source registers. Historical stage notes, intermediate analyses, templates, and the unpublished Medium working copy are retained under `archive/` for provenance; they are not current conclusions.

## Start here

- [Consolidated findings](FINDINGS.md)
- [Full provider adjudication](findings/provider-adjudication.md)
- [Provider adjudication matrix](findings/provider-adjudication.csv)
- [Claim-to-source map](findings/claim-source-map.csv)
- [Rayls access-visibility matrix](findings/rayls-access-visibility-matrix.csv)
- [Rayls Public Chain RPC observation](findings/rayls-public-chain-rpc-verification.md)
- [Rayls chain ID distinctions](findings/rayls-chain-identifiers.md)
- [Source registers](sources/)

## Evidence labels

- **OFFICIAL CLAIM:** stated by a provider or project source; not automatically independently verified.
- **SOURCE OBSERVATION:** directly inspected in a repository, documentation page, configuration, or source revision.
- **OBSERVED:** directly observed in a runtime, RPC response, interface, or reproducible check.
- **INFERENCE:** analytical interpretation from identified evidence.
- **UNKNOWN:** not established in the reviewed scope.
- **NOT FOUND:** not located within the stated search scope; not proof of non-existence.

A provider's architecture documentation, source-code inspection, public-chain RPC response, and independently inspected customer deployment are different evidence classes. Do not promote one into another.

## Scope boundary

The provider comparison is bounded, not an exhaustive market census. No named customer production deployment for the direct private-chain candidates was independently audited in this research. Private network membership, read visibility, transaction submission, contract permissions, EVM execution, and transaction confidentiality are treated as separate properties.

Nothing in this repository constitutes a production security audit, cryptographic audit, penetration test, or confirmation of a named customer's deployment configuration.
