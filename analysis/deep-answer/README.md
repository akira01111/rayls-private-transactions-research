# Deep Answer — Comparative Research

**Research question:** How can financial institutions make private transactions on a public blockchain?

This workstream compares Ethereum, Canton Network, R3 Corda, and Rayls Enygma Public across five dimensions. It is the comparative track; the transaction-level Enygma forensic investigation is maintained separately in [analysis/rayls-enygma](../rayls-enygma/README.md).

## Project evidence

| Project | Network model | Transaction privacy | Auditor access | Deployment status |
|---|---|---|---|---|
| [Ethereum](projects/ethereum/README.md) | Reviewed | Reviewed | Reviewed | Reviewed |
| [Canton Network](projects/canton/README.md) | Reviewed | Reviewed | Reviewed | Reviewed |
| [R3 Corda](projects/corda/README.md) | Corda 5.2 reviewed | Corda 5.2 reviewed | Enterprise 4.10 example reviewed separately | Version-bounded |
| [Rayls Enygma Public](projects/rayls-enygma/README.md) | Reviewed | Official documentation plus user-run shielded Send inspected | Registry escrow presence verified; independent decryption remains pending | Testnet pilot |

## Cross-project comparisons

The five-dimension synthesis is recorded in:

- [Network model](comparisons/network-model.md)
- [Transaction privacy](comparisons/transaction-privacy.md)
- [Auditor access](comparisons/auditor-access.md)
- [Deployment status](comparisons/deployment-status.md)
- [Final comparison and relevance](comparisons/final-comparison.md)

The final comparison is complete within the documented evidence scope. It does not claim independent audits of named institutional deployments or independent decryption of Rayls' testnet auditor path. See the [comparison index](comparisons/README.md).

## Research synthesis and article

- [Institutional motivation](institutional-motivation.md)
- [Answer synthesis](answer-synthesis.md)
- [Article draft](article-draft.md)

The article remains a working draft. Before submission, its opening should answer the question directly, material claims should have inline source links, and the external quest format must be checked.

## Stage 3 — Enygma self-verification

[Stage 3 checklist](stage-3-self-verification.md) is **complete for the 29 November user-submitted shielded Private Send and public on-chain audit**. The authorized auditor-decryption confirmation remains pending and is explicitly excluded from the completed claims.

## Current status

- **Stage 1 — scope:** established.
- **Stage 2 — comparator research:** comparison completed within the stated source/version boundaries.
- **Stage 3 — self-verification:** shielded Send, recipient UI, transaction receipt, event inventory, fee reconciliation, and account-level encrypted auditor-record presence completed. Authorized auditor decryption remains unverified.
