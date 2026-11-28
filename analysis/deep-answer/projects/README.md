# Project Evidence

This directory contains the project-specific evidence records used by the Deep Answer comparison.

| Project | Why it is included | Evidence index |
|---|---|---|
| Ethereum | Public-chain transparency baseline; privacy is provided by application/protocol mechanisms rather than one universal base-layer confidentiality model. | [Ethereum](ethereum/README.md) |
| Canton Network | Shared synchronization with encrypted stakeholder views and application/party-scoped permissions. | [Canton](canton/README.md) |
| R3 Corda | Permissioned DLT comparator with peer-to-peer transaction distribution and configurable notary disclosure/trust boundaries. | [Corda](corda/README.md) |
| Rayls Enygma Public | Public-chain shielded-payment case with visible cryptographic artifacts and a documented deployment auditor path. | [Rayls Enygma Public](rayls-enygma/README.md) |

Each project folder separates network model, transaction privacy, auditor access, and deployment status. Do not assume that similarly named features have identical scope across projects.

## Version and deployment cautions

- Ethereum Mainnet status does not prove a particular privacy application is production-ready.
- Canton's Daml contract observers and Participant Node Observation permission are distinct mechanisms.
- Corda privacy/network findings refer to Corda 5.2; the regulator observer-node tutorial refers to Enterprise 4.10.
- Rayls Public Chain Mainnet is distinct from the Enygma Public testnet pilot and Enygma Sovereign.
