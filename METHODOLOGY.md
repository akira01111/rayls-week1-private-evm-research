# Research Methodology

**Project:** Rayls Deep Answer — Week 1  
**Exact question:** What is a private EVM blockchain, and who offers one?  
**Scaffold date:** 3 December 2026 (Asia/Jakarta)  
**Status:** Initial methodology scaffold. Research criteria and conclusions remain subject to the ordered roadmap.

## 1. Research principles

1. Answer the selected Week 1 question; do not substitute the earlier private-transactions-on-a-public-blockchain question.
2. Prioritize primary documentation, official source repositories, release artifacts, explorers, RPC responses, standards, and reproducible technical observations.
3. Attribute vendor statements to the vendor. Documentation is evidence of what the provider says, not automatically evidence that a feature is deployed or independently works.
4. Preserve distinctions between private/public network access, permissioned/permissionless participation, transaction confidentiality, confidential execution, and privacy protocols.
5. Record contradictions and unknowns instead of silently reconciling them.
6. Make every material conclusion traceable to a source, inspection scope, date, version, and method.

## 2. Evidence status labels

- **VERIFIED** — the stated proposition is supported by evidence directly inspected within a stated scope. State what was inspected; do not imply broader coverage.
- **OFFICIAL CLAIM** — a provider or project source states the proposition, but it has not been independently established.
- **OBSERVED** — the researcher directly observed a repository, interface, explorer, runtime, response, or repeatable check. Describe the exact environment and observation.
- **INFERENCE** — an interpretation derived from identified evidence. Show the premises and uncertainty.
- **UNKNOWN** — the available evidence does not establish the proposition.
- **NOT FOUND** — the item was not located within the defined search scope. This is not proof of non-existence.

Use the more specific investigation outcomes when appropriate: **FOUND / SUPPORTED**, **NOT LOCATED IN REVIEWED SCOPE**, **INCONCLUSIVE**, **CONTRADICTED**, and **NOT APPLICABLE**.

## 3. Minimum record for each material claim

Every claim-ledger entry should include:

1. Claim ID and exact proposition.
2. Related research question or issue ID.
3. Source title, direct URL, and source class.
4. Exact section, page, file path, line range, API endpoint, block, transaction, or other locator.
5. Publication/update date and access date in UTC; record timezone where relevant.
6. Version, release, branch, tag, and commit SHA when applicable.
7. Short exact excerpt or raw observation sufficient to support the claim.
8. Evidence status, scope, and confidence rationale.
9. Method and command/query used.
10. Limitations and what the evidence does not establish.
11. What could falsify the claim or resolve remaining uncertainty.
12. Intended article/video use, if any.

Do not record a paraphrase alone when the source or raw output can be retained.

## 4. Source handling and provenance

- Prefer official project documentation and repositories linked from the project's own website or documentation.
- Establish repository ownership before inspecting code; do not substitute an unofficial fork.
- Record access failures (404, 403, 429, unavailable pages) as limitations, not proof that a feature is absent.
- A search result or snippet is a lead, not a reviewed source.
- For code, record repository URL, owner, default branch, release/tag, commit SHA, exact path, and line numbers.
- For RPC/explorer evidence, record network, chain ID, endpoint identity (never secrets), block number, timestamp, transaction hash where relevant, request method/parameters, and response.
- Prefer URLs, metadata, small relevant quotations, and hashes over copying large third-party documents into this repository.

## 5. Reproducibility

For every technical inspection, preserve:

- Exact command or query.
- Tool and version where relevant.
- UTC timestamp and local timezone context.
- Repository/source URL and precise revision.
- Unedited relevant output or a hash-linked artifact.
- Environment and access limitations.
- A clear statement of whether the action was read-only.

Separate raw observations from interpretation. Never claim a command was run by the assistant when it was only supplied for the user to run in Codespaces.

## 6. Technical safety boundaries

- Start with read-only inspection.
- Do not request or store private keys, seed phrases, passwords, personal access tokens, or production credentials.
- Do not deploy contracts, submit transactions, change permissions, rotate keys, or call mutating contract functions.
- Do not run install, build, or test scripts until their contents, dependencies, and expected effects have been inspected.
- Wallet actions and testnet transactions require an explicit plan and the user's approval.
- No commit, push, publication, repository deletion, or destructive edit without explicit user approval for that action.
- Do not modify or repurpose the earlier repository `akira01111/rayls-private-transactions-research`.

## 7. Research sequence

Follow the agreed sequence without skipping stages:

1. Read the complete handoff and its appended sources.
2. Verify GitHub access and the new Week 1 repository.
3. Establish the repository structure and methodology.
4. Define private EVM blockchain and provider qualification criteria from evidence.
5. Build the provider qualification matrix.
6. Verify provider candidates using primary documentation and source code.
7. Investigate Rayls Sovereign, Private Network, Public Chain, and Enygma architecture.
8. Investigate unresolved questions, including no-Hub deployment and auditor documentation.
9. Perform relevant read-only technical checks.
10. Complete the evidence ledger and research notes.
11. Evaluate findings and missing evidence.
12. Finalize the Medium article structure.
13. Design the YouTube Deep Answer video from the article and the same evidence.

## 8. Publication gate

Do not draft or finalize the article before the definition, provider qualification rules, key P0 evidence, and unresolved limitations have been reviewed. Do not present roadmap items as live capabilities, testnet demonstrations as production readiness, or privacy as anonymity/untraceability/mixer functionality. The exact quest question must be used as the article title, and its first two sentences must directly answer that question.

The YouTube video is an explanatory research output, not promotional content. Its diagrams, demonstrations, and claims must use the same evidence base as the article.
