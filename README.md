# Rayls Private Transactions Research

Research repository examining how financial institutions can use public blockchain infrastructure while preserving transaction confidentiality, auditability, and institutional control.

**This is a research and evidence repository, not an application or smart-contract codebase.** Its structure separates research tracks, supporting documentation, and source records rather than placing unrelated scripts and datasets in the repository root.

## Research question

> **How can financial institutions make private transactions on a public blockchain?**

The research compares four architectures against five dimensions: network model, transaction privacy, auditor access, deployment status, and institutional relevance.

## Research tracks

### 1. Deep Answer — comparative research

Compares Ethereum, Canton Network, R3 Corda, and Rayls Enygma Public.

- **Ethereum:** public-chain baseline; privacy is added by applications and protocols.
- **Canton Network:** shared synchronization with stakeholder-specific encrypted views.
- **R3 Corda:** permissioned application networks, peer-to-peer distribution, and notary trade-offs.
- **Rayls Enygma Public:** shielded payments on public-chain infrastructure, with documented deployment-level auditor access.

Start with the [Deep Answer index](analysis/deep-answer/README.md).

### 2. Rayls Enygma — forensic investigation

A separate, transaction-centred investigation covering calldata, receipts, Nullifier/Commitment/EncryptedNote events, source mapping, proxy implementation chronology, OwnerMultisig proposals, and role authorization.

The historical transaction examined is:

- **Transaction:** 0x09edab2bb8914aea3c905608ea9fcd09c056a470a5e150df03e0b324eff525bb
- **Date:** 2026-11-21
- **Block:** 24,825,928
- **Method:** transferV2
- **Network:** Rayls Enygma Public Testnet, chain ID 7295799

This transaction is a historical case study. It is not the user's new Stage 3 self-verification payment.

Start with the [Enygma findings summary](analysis/rayls-enygma/enygma-findings-summary-2026-11-28.md) and [investigation checkpoint](analysis/rayls-enygma/investigation-checkpoint-2026-11-28.md).

## Repository map

- **analysis/** — the two research workstreams and their evidence synthesis.
  - **deep-answer/** — the article, four project evidence folders, and five cross-project comparisons.
  - **rayls-enygma/** — historical transaction records, SharedVault source mapping, proxy/governance records, and investigation reports.
- **docs/** — research methodology and submission-readiness tracking.
- **sources/** — dated records derived from official documentation.
- **README.md** — repository overview and navigation.

Each major directory has an index README linking to its actual contents.

## Status at the 2026-11-28 evidence cut-off

| Workstream | Status | Boundary |
|---|---|---|
| Stage 1 — research scope | Established | Main question and five comparison dimensions are fixed. |
| Stage 2 — comparator research | Comparison complete within documented scope | No named institution's exact configuration is independently audited. |
| Article draft | Editorial work remains | Direct-answer opening, inline source links, and quest-format checks remain before publication. |
| Stage 3 — Enygma self-verification | **Pending** | A new private payment must be submitted by the user and checked in Explorer. |
| Enygma forensic Batch 01 | Scoped review completed | Historical implementation and some receipt semantics remain bounded by unavailable historical state. |

See [submission readiness](docs/SUBMISSION_READINESS.md) for the remaining pre-submission tasks.

## Evidence discipline

The research distinguishes:

- **Direct observation / verified fact:** transaction, receipt, log, RPC response, or source content directly inspected.
- **Official documentation claim:** a statement made by the relevant project; not automatically an independently tested result.
- **Current-source observation:** code inspected in a specific source version; historical applicability must be demonstrated separately.
- **Reconstruction:** a result assembled from multiple dated observations.
- **Inference:** an interpretation that is not directly established.
- **Unknown / not verified:** the available evidence is incomplete, ambiguous, or unavailable.

Key rules:

1. Do not promote official product claims to independently verified behavior.
2. Do not infer historical contract behavior from newer code without a dated link.
3. Do not treat missing results from an incomplete log/index endpoint as proof that an event did not occur.
4. Keep network status separate from the deployment status of an application running on that network.
5. Keep product editions and software versions distinct, especially Corda 5.2 versus Enterprise 4.10 and Enygma Public versus Enygma Sovereign.
6. Do not claim successful auditor decryption unless it has been separately and properly tested.

See [Research Methodology](docs/RESEARCH_METHODOLOGY.md) for the detailed rules.

## Navigation

- [Analysis index](analysis/README.md)
- [Deep Answer comparison](analysis/deep-answer/README.md)
- [Enygma forensic findings](analysis/rayls-enygma/README.md)
- [Research methodology](docs/RESEARCH_METHODOLOGY.md)
- [Submission readiness](docs/SUBMISSION_READINESS.md)
- [Official source records](sources/README.md)
