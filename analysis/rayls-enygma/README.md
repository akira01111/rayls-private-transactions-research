# Rayls Enygma — Forensic Investigation

This directory contains the historical 2026-11-21 Enygma Public Testnet transaction investigation, SharedVault proxy/governance analysis, and the new 2026-11-29 Private Send plus UserRegistry auditor-escrow verification.

## Start here

1. [Current consolidated findings — 29 November](enygma-findings-summary-2026-11-29.md) — new Private Send, 13-log receipt audit, fee reconciliation, UserRegistry findings, and evidence limits.
2. [Private Send transaction audit JSON](enygma-public-private-send-audit-2026-11-29.json) — transaction, RPC/Explorer cross-check, event inventory, and fee event.
3. [UserRegistry auditor-escrow audit JSON](enygma-public-user-registry-auditor-escrow-2026-11-29.json) — account registration and ciphertext-presence checks for @anara and @kittynim.
4. [Historical findings summary — 28 November](enygma-findings-summary-2026-11-28.md) — historical transaction, proxy chronology, and prior limitations.
5. [Historical investigation checkpoint](investigation-checkpoint-2026-11-28.md) — detailed handoff and chronology.

## Research records by subject

### New Private Send and receipt — 29 November

- [Private Send transaction and receipt audit](enygma-public-private-send-audit-2026-11-29.json)
- [UserRegistry and auditor-encrypted record audit](enygma-public-user-registry-auditor-escrow-2026-11-29.json)

The new wallet-side test records a 2 USDr shielded Send from @anara to @kittynim. The recipient wallet displayed +2 USDr. The public relay receipt has 13 decoded logs; the wallet fee split matches the on-chain FeeSettled event.

### Historical transaction and receipt — 21 November

- [Historical transferV2 transaction and receipt](enygma-public-transfer-v2-relayer-fee-2026-11-27.json) — transaction hash, calldata/receipt shape, event matching, statement values, and limits on fee/output interpretation.

### Current source and historical receipt mapping

- [SharedVault ID and receipt-circuit comparison](enygma-shared-vault-id-and-receipt-circuit-2026-11-28.json) — latest-state getters and current verified source mapping compared with the historical receipt shape. It does not prove historical circuit attribution.

### Proxy and OwnerMultisig governance

- [Proxy creation](enygma-shared-vault-proxy-creation-2026-11-28.json)
- [Post-target proxy upgrade events](enygma-shared-vault-proxy-upgrades-2026-11-28.json)
- [Pre-transaction RPC/Explorer inconsistency](enygma-shared-vault-pretransaction-upgrade-scan-2026-11-28.json)
- [Correlated multisig upgrade transactions](enygma-shared-vault-multisig-upgrade-actions-2026-11-28.json)
- [OwnerMultisig proposal registry review](enygma-owner-multisig-proposal-structure-2026-11-28.json)
- [Proposal 5 execution chronology](enygma-owner-multisig-proposal-5-execution-chronology-2026-11-28.json)
- [Proposal 10 execution chronology](enygma-owner-multisig-proposal-10-execution-chronology-2026-11-28.json)
- [Role grant and authorization review](enygma-shared-vault-proxy-role-grants-2026-11-28.json)
- [Historical implementation candidate assessment](enygma-owner-multisig-historical-vault-upgrade-candidates-2026-11-28.json)
- [Historical implementation slot RPC result](enygma-shared-vault-historical-implementation-slot-pruned-2026-11-28.json)

### Historical video evidence

- [21 November 2026 redacted wallet recording](evidence/videos/nov-21-private-payment-redacted.mp4)
- [Video preservation and redaction notes](evidence/videos/README.md)

The redacted MP4 binary is committed to `main`. The original unredacted recording is not stored in this public repository. The video is historical visual corroboration, not the new 29 November payment.

## Key historical scope

- Target transaction: `0x09edab2bb8914aea3c905608ea9fcd09c056a470a5e150df03e0b324eff525bb`
- Date/time: 2026-11-21 09:40:42 UTC
- Block: 24,825,928
- Method: `transferV2`
- Network: Rayls Enygma Public Testnet, chain ID 7295799

The implementation `0xad966...` is the best-supported direct-OwnerMultisig chronology reconstruction for the target date. It is not a direct historical EIP-1967 storage read. The RPC reported pruned historical state, and indirect/non-multisig paths remain outside the completed direct-target proposal scan.

## Evidence boundaries

Do not infer the meaning or token denomination of the historical statement[8], ownership of the third encrypted output, or historical verifier-key attribution.

For the new 29 November transaction, do not equate on-chain encrypted record presence with successful auditor decryption. The testnet's documented auditor is Rayls; a specific decryption result remains pending an authorized Auditor View confirmation.
