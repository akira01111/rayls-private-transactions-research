# Rayls Enygma Investigation Checkpoint — 2026-11-28

**Status:** scoped transaction, receipt, current-source, proxy chronology, and OwnerMultisig review completed. Historical implementation attribution remains a best-supported reconstruction, not a direct historical storage observation.

## Purpose and scope

This checkpoint consolidates the evidence around the historical Enygma Public Testnet transaction:

- Transaction: `0x09edab2bb8914aea3c905608ea9fcd09c056a470a5e150df03e0b324eff525bb`
- Block: `24,825,928`
- Time: `2026-11-21 09:40:42 UTC` (`16:40:42 WIB`)
- Method: `transferV2` (`0xaacd552c`)
- Destination: SharedVaultProxy `0x9c5ad5e5ea5b5910e7fd1e1cc7b70ce0e4bf06c2`

This is a read-only forensic and source review conducted across 27–28 November. It is not evidence of a new transaction during those dates.

## 1. Transaction and public receipt

Explorer evidence records a successful `transferV2` call with one input, three outputs, and a ten-element statement. The decoded transaction evidence includes:

- one `Nullifier` event;
- three `Commitment` events;
- three `EncryptedNote` events;
- statement[3] matching the Nullifier value;
- statement[4–6] matching the three Commitment values; and
- statement[7] converting to the SharedVaultProxy destination address.

These observations show the public cryptographic artifacts emitted for this shielded transaction. They do not disclose the plaintext sender, recipient, amount, token identity, or ownership of each encrypted output.

Statement[8] contains the integer `4416000000000000000`. The current generated source layout places a fee-like field at offset 8, but the historical implementation/circuit binding is not proven. Do not describe this integer as a verified RLS amount, total fee, or proof of a relayer-owned third note.

The transaction invoked `transferV2`, not `partialWithdrawWithRelayerFee`. Comments for that separate function must not be transferred to this transaction.

## 2. User-supplied video evidence

The supplied MP4 is approximately 185.53 seconds, 1280×720, H.264. Sampled frames show a wallet flow with a 6 RLS transfer amount, a completion/receipt view, and the Explorer transaction page displaying the same historical transaction hash.

Classification: visual corroboration for the 2026-11-21 transaction flow only. The wallet UI can show labels and an amount, but those labels are not independently bound to sender/recipient identities in the public transaction. A redacted public copy is committed at [evidence/videos/nov-21-private-payment-redacted.mp4](evidence/videos/nov-21-private-payment-redacted.mp4) in commit `f1c545a43d65a8995b66eccd707a892fc6b32f25` (2026-11-29). The original unredacted video is not stored in this public repository. This is not a new transaction for the current week and does not replace a separate self-submitted payment if the current quest requires one.

## 3. Current source comparison

The Explorer-associated SharedVault implementation `0x937471b6acdad0c77d6874d0546d6009e09cd3f0` was verified on 2026-11-27. Its source maps the shape of one input, three outputs, and ten statement elements to the current `VK_ID_ERC20_JOINSPLIT_RELAYER` dispatch (slot 3), and checks the vault address at statement[7] and ciphertext hash at the final statement position.

The historical receipt has the same shape, and statement[7] matches the proxy address. This is an exact shape/source comparison, not proof that this verifier slot or source version was active on 2026-11-21. Historical implementation storage was pruned.

Current getters also show `getVaultId() = 2`, `getAssetContractAddress() = 0x0`, and `getNumberOfAssetIdentifiers() = 1`. These are latest-state observations, not a historical token identity. `vaultId` is not the ERC-20 token ID; the specific token used by the historical notes remains unknown.

## 4. Proxy creation and upgrade chronology

SharedVaultProxy was created successfully on 2026-10-30 at block 21,568,375. Its creation transaction emitted `Upgraded(address)` pointing to initial implementation `0x0a3a9f0e41937d330a8734c3276557f1ec9ad62f`.

Transaction-specific logs and the OwnerMultisig proposal scan establish this direct chronology:

| Proposal | Execution time (UTC) | Block | Implementation installed |
|---:|---|---:|---|
| 5 | 2026-11-04 17:03:01 | 22,380,723 | `0x3a3f95cf53d4a0bd99d9afb3c785cd969cefdf39` |
| 10 | 2026-11-11 21:25:01 | 23,399,976 | `0xad9667049f14d1757d147f652c41dc241c57091c` |
| Historical transfer | 2026-11-21 09:40:42 | 24,825,928 | target transaction |
| 13 | 2026-11-26 22:08:28 | 25,699,353 | `0x9644667cc096964bafb6a533d57873544fbfb956` |
| 16 | 2026-11-27 00:22:17 | 25,714,062 | `0x937471b6acdad0c77d6874d0546d6009e09cd3f0` |

The current `OwnerMultisig` getter returned 24 proposals; IDs 0–23 were scanned. Ten proposals directly target SharedVaultProxy: 3, 4, 5, 10, 13, 14, 16, 17, 21, and 22. Four are direct upgrade actions (5, 10, 13, 16); six are direct `grantRole` actions (3, 4, 14, 17, 21, 22).

## 5. Role review and historical implementation assessment

All six direct proxy `grantRole` proposals were decoded. Their calldata role hashes and grantees were matched against transaction-specific `RoleGranted` logs.

- Pre-target proposals 3 and 4 granted `DEFAULT_DVP_ROLE`.
- Post-target proposals 14 and 22 grant the role used as `SETTLER_ROLE` in later verified implementations.
- Post-target proposals 17 and 21 granted `DEFAULT_DVP_ROLE`.
- The reviewed `0xad966...` source gates UUPS upgrades with `DEFAULT_OWNER_ROLE`.
- None of the six reviewed direct proxy grants is a grant of `DEFAULT_OWNER_ROLE`.

**Best-supported reconstruction:** `0xad966...` was the implementation at the 2026-11-21 target date, based on confirmed proposal 10 chronology and the scoped role review.

**Not established:** a direct historical EIP-1967 slot value at block 24,825,927/24,825,928; historical role membership as a complete storage snapshot; or the absence of every indirect/non-multisig administrative path.

## 6. RPC / Explorer indexing limitation

The RPC `eth_getLogs` scan from the proxy creation block through the historical transaction block returned zero upgrade logs, including at the exact creation block. Yet the Explorer transaction-specific creation endpoint returned an `Upgraded(address)` event for that same creation transaction. The Explorer address-level logs endpoint also returned an empty page.

The tested range/index endpoints therefore cannot be treated as a complete historical upgrade log. The direct OwnerMultisig proposal review improves the chronology but does not resolve this indexing discrepancy or rule out paths outside the scanned proposal set.

The RPC's historical `eth_getStorageAt` request reported: `state at block #24825928 is pruned`. This is an unavailable historical state result, not a zero slot.

## 7. Publication boundaries

Supported for the article:

- a shielded transaction produces public cryptographic artifacts that can be checked on-chain;
- the receipt's Nullifier, Commitment, and EncryptedNote values can be cross-matched;
- the current verified source has a receipt-shape mapping matching the historical receipt shape, with historical source attribution explicitly limited;
- the direct OwnerMultisig upgrade chronology and role review support a best-supported historical implementation reconstruction; and
- upgrade authority and selectively governed auditor access are part of the institutional-control discussion.

Do not claim as established:

- the historical verifier slot or deployed circuit version;
- the token denomination/decimals or meaning of statement[8];
- the owner of the third encrypted output;
- a direct historical implementation-slot read;
- that all possible proxy upgrade routes have been excluded; or
- independent successful auditor decryption.

The article should be a research-led answer to **“How can financial institutions make private transactions on a public blockchain?”** It should compare privacy, auditor-access, and governance models. The November 21 transaction is one evidence-based Enygma case study, not a first-person testnet walkthrough.

## 8. Evidence index

- [Consolidated Enygma findings summary](enygma-findings-summary-2026-11-28.md)
- [Historical transferV2 / relayer-fee transaction review](enygma-public-transfer-v2-relayer-fee-2026-11-27.json)
- [Current SharedVault source and receipt-shape comparison](enygma-shared-vault-id-and-receipt-circuit-2026-11-28.json)
- [Proxy creation record](enygma-shared-vault-proxy-creation-2026-11-28.json)
- [Proxy upgrade events](enygma-shared-vault-proxy-upgrades-2026-11-28.json)
- [Pre-transaction RPC/Explorer scan limitation](enygma-shared-vault-pretransaction-upgrade-scan-2026-11-28.json)
- [OwnerMultisig proposal registry review](enygma-owner-multisig-proposal-structure-2026-11-28.json)
- [Historical upgrade candidate assessment](enygma-owner-multisig-historical-vault-upgrade-candidates-2026-11-28.json)
- [Role grant mapping](enygma-shared-vault-proxy-role-grants-2026-11-28.json)
- [Proposal 5 execution chronology](enygma-owner-multisig-proposal-5-execution-chronology-2026-11-28.json)
- [Proposal 10 execution chronology](enygma-owner-multisig-proposal-10-execution-chronology-2026-11-28.json)
- [Correlated post-target multisig upgrade transactions](enygma-shared-vault-multisig-upgrade-actions-2026-11-28.json)
- [Historical implementation slot response](enygma-shared-vault-historical-implementation-slot-pruned-2026-11-28.json)

## 9. Remaining checks

No further proposal decoding or transaction-specific confirmation is outstanding within the current direct OwnerMultisig scope. Reopen only if:

1. an independent archive provider can return historical EIP-1967 state or a complete pre-target upgrade history;
2. an independent source provides historical bytecode/verifier-registry evidence for the target block; or
3. authorized, independently verifiable evidence becomes available for token identity or encrypted-note ownership.

The current testnet self-verification checklist remains separate. The historical transaction and supplied video do not constitute a new current-week transaction.
