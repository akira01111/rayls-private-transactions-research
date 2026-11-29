# Rayls Enygma — Forensic Investigation

This directory contains the transaction-level investigation of one historical Enygma Public Testnet transaction and the SharedVault proxy/governance records associated with it.

## Start here

1. [Consolidated findings summary](enygma-findings-summary-2026-11-28.md) — conclusions, evidence classes, limits, and article direction.
2. [Investigation checkpoint](investigation-checkpoint-2026-11-28.md) — detailed handoff and chronological record.

## Research records by subject

### Transaction and receipt

- [Historical transferV2 transaction and receipt](enygma-public-transfer-v2-relayer-fee-2026-11-27.json) — transaction hash, calldata/receipt shape, event matching, statement values, and limits on fee/output interpretation.

### Current source and receipt mapping

- [SharedVault ID and receipt-circuit comparison](enygma-shared-vault-id-and-receipt-circuit-2026-11-28.json) — latest-state getters and current verified source mapping compared with the historical receipt shape. It does not prove historical circuit attribution.

### Proxy and OwnerMultisig governance

- [Proxy creation](enygma-shared-vault-proxy-creation-2026-11-28.json)
- [Post-target proxy upgrade events](enygma-shared-vault-proxy-upgrades-2026-11-28.json)
- [Pre-transaction upgrade scan limitation](enygma-shared-vault-pretransaction-upgrade-scan-2026-11-28.json)
- [Correlated multisig upgrade transactions](enygma-shared-vault-multisig-upgrade-actions-2026-11-28.json)
- [OwnerMultisig proposal registry review](enygma-owner-multisig-proposal-structure-2026-11-28.json)
- [Proposal 5 execution chronology](enygma-owner-multisig-proposal-5-execution-chronology-2026-11-28.json)
- [Proposal 10 execution chronology](enygma-owner-multisig-proposal-10-execution-chronology-2026-11-28.json)
- [Role grant and authorization review](enygma-shared-vault-proxy-role-grants-2026-11-28.json)
- [Historical implementation candidate assessment](enygma-owner-multisig-historical-vault-upgrade-candidates-2026-11-28.json)
- [Historical implementation slot RPC result](enygma-shared-vault-historical-implementation-slot-pruned-2026-11-28.json)

## Historical video evidence

- [21 November 2026 wallet recording — preservation and redaction notes](evidence/videos/README.md)

The public-safe MP4 has been prepared locally with the visible Enygma Spend and Enygma View key fields obscured. **The MP4 binary is not yet present in this GitHub repository**; upload it at the documented path after downloading the redacted artifact. Do not upload the original unredacted recording.

## Key historical scope

- Target transaction: 0x09edab2bb8914aea3c905608ea9fcd09c056a470a5e150df03e0b324eff525bb
- Date/time: 2026-11-21 09:40:42 UTC
- Block: 24,825,928
- Method: transferV2
- Network: Rayls Enygma Public Testnet, chain ID 7295799

The implementation 0xad966... is the best-supported direct-OwnerMultisig chronology reconstruction for the target date. It is not a direct historical EIP-1967 storage read. The RPC reported pruned historical state, and indirect/non-multisig paths remain outside the completed direct-target proposal scan.

## Evidence cut-off and activity type

The transaction is historical (21 November). The follow-up investigation dated 27–28 November consists of read-only Explorer/RPC/source reviews. It is not evidence that a new payment was submitted on those later dates.

Do not infer the meaning or token denomination of statement[8], ownership of the third encrypted output, historical verifier-key attribution, or successful auditor decryption from the current evidence.
