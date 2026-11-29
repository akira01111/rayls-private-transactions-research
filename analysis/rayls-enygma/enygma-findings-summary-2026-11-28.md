# Rayls Enygma — Consolidated Findings

**Evidence cut-off:** 2026-11-28  
**Scope:** the 2026-11-21 historical Enygma Public Testnet transaction and the read-only source, proxy, and OwnerMultisig investigation conducted on 2026-11-27 and 2026-11-28.

## Executive finding

The Enygma evidence shows how a shielded transaction can leave a verifiable public trace without exposing its plaintext payment contents to ordinary observers. The historical transaction receipt contains a Nullifier, three Commitments, and three EncryptedNote events. Follow-up work mapped those artifacts against current verified source and reconstructed the SharedVault proxy's direct OwnerMultisig upgrade chronology.

The strongest historical implementation conclusion is **0xad966... as the best-supported chronology reconstruction for 2026-11-21**. It is not a direct historical storage-slot observation: the RPC reports that historical state at the target block is pruned, and the investigation does not rule out every indirect or non-multisig administrative path.

These findings are suitable for a research-led article about institutional privacy on public/shared blockchains. They should not be presented as a diary of a new testnet attempt.

## 1. Historical transaction: what is directly observable

- **Transaction:** `0x09edab2bb8914aea3c905608ea9fcd09c056a470a5e150df03e0b324eff525bb`
- **Network:** Rayls Enygma Public Testnet, chain ID 7295799
- **Date/time:** 2026-11-21 09:40:42 UTC (16:40:42 WIB)
- **Block:** 24,825,928
- **Method:** `transferV2`, selector `0xaacd552c`
- **Result:** successful
- **Receipt shape:** one input, three outputs, ten statement elements
- **Public logs:** one Nullifier, three Commitment, and three EncryptedNote events

The decoded statement's Nullifier and three commitment values match their corresponding event values. Statement[7] converts to the SharedVaultProxy address. This is strong evidence of the public transaction and emitted cryptographic artifacts; it does not independently reveal a plaintext sender, recipient, amount, token identity, or the owner of each encrypted output.

Statement[8] contains the integer `4416000000000000000`. The current generated source layout places a fee-like field at offset 8, but the historical source/circuit binding, token denomination, decimals, and total-fee interpretation are not established. It must remain an observed integer, not a verified RLS fee.

The transaction used `transferV2`, not `partialWithdrawWithRelayerFee`. The comments for that separate function cannot be used to assert ownership or purpose of output 3 in this transaction.

## 2. Supplied video: how it should be classified

The user-supplied MP4 is approximately 185.53 seconds long, 1280×720, H.264. Sampled frames show a wallet transfer flow displaying a 6 RLS amount, a completion/receipt view, and the Explorer transaction page with the same historical transaction hash.

This is **visual corroboration for the 2026-11-21 historical flow**, not an additional chain transaction. The wallet UI's sender/recipient labels are not independently bound to on-chain identities by the transaction receipt. A redacted public copy is now committed at [evidence/videos/nov-21-private-payment-redacted.mp4](evidence/videos/nov-21-private-payment-redacted.mp4) on 2026-11-29 (commit `f1c545a`). The original unredacted recording is not stored in the public repository.

The Stage 3 self-verification checklist therefore remains pending if the current quest specifically requires a new self-submitted payment. Do not represent the historical video or transaction as a new transaction completed this week.

## 3. Current SharedVault source versus historical receipt

The Explorer-associated implementation `0x937471b6acdad0c77d6874d0546d6009e09cd3f0` was verified on 2026-11-27. Its current source:

- maps a receipt with one input, three outputs, and ten statement elements to `VK_ID_ERC20_JOINSPLIT_RELAYER` (current slot 3);
- checks the vault address at statement[7]; and
- checks the ciphertext hash at the final statement position.

The historical receipt has the same shape and statement[7] matches the proxy address. This is an exact shape/source comparison. It does **not** prove that slot 3 or this source version was used on 2026-11-21 because historical proxy state and deployed verifier history were not available.

Latest-state getters return `getVaultId() = 2`, `getAssetContractAddress() = 0x0`, and `getNumberOfAssetIdentifiers() = 1`. Those are current-state observations. `vaultId` is not the ERC-20 token ID, and these getters do not identify the specific token represented by the historical notes.

## 4. SharedVault proxy and upgrade governance

SharedVaultProxy was created on 2026-10-30 at block 21,568,375. Its creation transaction emitted `Upgraded(address)` with initial implementation `0x0a3a9f0e41937d330a8734c3276557f1ec9ad62f`.

The direct OwnerMultisig chronology confirmed by proposal getter data and transaction-specific logs is:

| Proposal | Execution date (UTC) | Block | Implementation |
|---:|---|---:|---|
| 5 | 2026-11-04 17:03:01 | 22,380,723 | `0x3a3f95cf53d4a0bd99d9afb3c785cd969cefdf39` |
| 10 | 2026-11-11 21:25:01 | 23,399,976 | `0xad9667049f14d1757d147f652c41dc241c57091c` |
| Historical transfer | 2026-11-21 09:40:42 | 24,825,928 | target transaction |
| 13 | 2026-11-26 22:08:28 | 25,699,353 | `0x9644667cc096964bafb6a533d57873544fbfb956` |
| 16 | 2026-11-27 00:22:17 | 25,714,062 | `0x937471b6acdad0c77d6874d0546d6009e09cd3f0` |

The current OwnerMultisig proposal getter returned 24 entries; IDs 0–23 were scanned. Ten proposals directly target SharedVaultProxy (3, 4, 5, 10, 13, 14, 16, 17, 21, 22). Four contain direct upgrade actions (5, 10, 13, 16); six contain direct `grantRole` actions (3, 4, 14, 17, 21, 22).

### Role authorization review

All six direct proxy grant proposals were decoded and their role hashes/grantees were matched to transaction-specific `RoleGranted` logs.

- Proposals 3 and 4, executed before the historical transfer, granted `DEFAULT_DVP_ROLE`.
- Proposals 14 and 22, executed after the target transaction, use the `SETTLER_ROLE` hash in later verified implementations.
- Proposals 17 and 21, also post-target, granted `DEFAULT_DVP_ROLE`.
- The reviewed `0xad966...` source gates UUPS upgrades with `DEFAULT_OWNER_ROLE`.
- None of the six reviewed direct proxy grant proposals granted `DEFAULT_OWNER_ROLE`.

Together, the confirmed direct upgrade chronology and scoped role review support `0xad966...` as the best-supported reconstruction at the historical target date.

## 5. What remains unresolved

The research does not establish:

1. the historical EIP-1967 implementation-slot value at block 24,825,927/24,825,928 — the RPC returned `state at block #24825928 is pruned`;
2. whether an indirect or non-multisig administrative path changed the proxy outside the 24-entry direct proposal scan;
3. the deployed verifier key/circuit actually used at the historical block;
4. the specific ERC-20 token ID, denomination, or decimals for the historical encrypted notes;
5. the meaning of statement[8] as a historical fee or the owner of the third output note; or
6. independent successful decryption through the deployment auditor key.

The RPC range scan and Explorer address-level log endpoint also failed to expose the known creation `Upgraded(address)` event that is present in the transaction-specific Explorer record. Those range/index endpoints cannot be treated as a complete historical proxy upgrade history.

## 6. Recommended article direction

The article should retain the exact Deep Answer question:

**How can financial institutions make private transactions on a public blockchain?**

The central argument should be the separation of public verification from private transaction content, then compare how Ethereum, Canton, Corda, and Rayls Enygma distribute information and control auditor access. The Enygma transaction and proxy investigation should serve as a technical case study for:

- what a public observer can verify (Nullifier, Commitments, EncryptedNote events);
- what remains private or unproven from the public receipt alone;
- why source-version and verifier attribution matter; and
- why upgrade roles and auditor disclosure governance are part of the institutional privacy model.

Do not write a first-person “I tried the testnet” narrative. Do not turn a current-source match into a historical deployment claim, or claim production readiness for Enygma Public.

## 7. Repository evidence index

- [Historical transferV2 transaction and receipt review](enygma-public-transfer-v2-relayer-fee-2026-11-27.json)
- [Current SharedVault source and receipt-shape comparison](enygma-shared-vault-id-and-receipt-circuit-2026-11-28.json)
- [Proxy creation and initial implementation](enygma-shared-vault-proxy-creation-2026-11-28.json)
- [Post-target proxy upgrade events](enygma-shared-vault-proxy-upgrades-2026-11-28.json)
- [Pre-transaction RPC/Explorer inconsistency](enygma-shared-vault-pretransaction-upgrade-scan-2026-11-28.json)
- [OwnerMultisig proposal registry scan](enygma-owner-multisig-proposal-structure-2026-11-28.json)
- [Historical implementation candidate assessment](enygma-owner-multisig-historical-vault-upgrade-candidates-2026-11-28.json)
- [Role grant and authorization review](enygma-shared-vault-proxy-role-grants-2026-11-28.json)
- [Proposal 5 execution chronology](enygma-owner-multisig-proposal-5-execution-chronology-2026-11-28.json)
- [Proposal 10 execution chronology](enygma-owner-multisig-proposal-10-execution-chronology-2026-11-28.json)
- [Correlated post-target multisig upgrade transactions](enygma-shared-vault-multisig-upgrade-actions-2026-11-28.json)
- [Historical implementation slot RPC result](enygma-shared-vault-historical-implementation-slot-pruned-2026-11-28.json)
- [Investigation checkpoint](investigation-checkpoint-2026-11-28.md)

## 8. Investigation status

The 12 existing JSON records have been reviewed and their stale status/next-check fields have been reconciled. Current direct proposal decoding, execution-log checks, and six role-grant mappings are complete for the defined scope. The pre-transaction range scan remains blocked by RPC/Explorer historical indexing inconsistency, and direct historical storage state remains unavailable. Further work is conditional on obtaining a genuinely independent archive source or additional evidence.

The separate Stage 3 self-verification document remains pending user-submitted payment. This does not prevent the article from discussing the already documented technical findings; it only matters if the quest separately requires a fresh transaction.
