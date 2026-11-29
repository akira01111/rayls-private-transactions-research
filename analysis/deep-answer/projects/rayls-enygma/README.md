# Rayls Enygma Public — Deep Answer evidence

**Deployment status:** Enygma Public is a testnet pilot, not a production deployment claim.

This project record combines official product documentation with a user-run 29 November shielded Private Send and read-only on-chain evidence.

- [Network model](network-model.md)
- [Transaction privacy](transaction-privacy.md)
- [Auditor access](auditor-access.md)
- [29 November Private Send and receipt audit](../../../rayls-enygma/enygma-public-private-send-audit-2026-11-29.json)
- [29 November UserRegistry auditor-escrow audit](../../../rayls-enygma/enygma-public-user-registry-auditor-escrow-2026-11-29.json)
- [29 November consolidated findings](../../../rayls-enygma/enygma-findings-summary-2026-11-29.md)

## Current evidence status

- A shielded 2 USDr Send from the wallet labelled `@anara` to the registered wallet labelled `@kittynim` is corroborated by both wallet UIs.
- The relay transaction receipt succeeded and contains 13 decoded logs.
- The wallet's 154.56 RLS fee split matches the on-chain `FeeSettled` event.
- Both accounts are registered in the selected UserRegistry and have non-empty ML-KEM and AES auditor ciphertext records.
- Successful decryption of a specific account or transaction through an authorized Auditor View has not been independently verified.

Scope warning: the current testnet findings do not establish the historical implementation or exact configuration for the separate 21 November 2026 transaction investigated in the forensic research.
