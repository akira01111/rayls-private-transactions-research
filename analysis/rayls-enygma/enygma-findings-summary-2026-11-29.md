# Rayls Enygma — Consolidated Findings and 29 November Verification

**Evidence cut-off:** 2026-11-29  
**Network:** Rayls Public Chain Testnet / Enygma Public Testnet, chain ID 7295799  
**Scope:** the historical 2026-11-21 transaction and proxy/governance review, plus a new user-performed shielded Private Send on 2026-11-29 and read-only RPC audits of its receipt and the UserRegistry auditor-escrow records.

## Executive finding

The research now contains two distinct transaction evidence sets:

1. A historical 2026-11-21 `transferV2` transaction used for forensic analysis of the SharedVault receipt and proxy-upgrade chronology.
2. A new 2026-11-29 shielded Private Send of 2 USDr from wallet account `@anara` to `@kittynim`, corroborated by the two wallet UIs and a successful relay receipt.

The new transaction produced 13 decoded receipt events. The receipt contains `Nullifier`, `Commitment`, and `EncryptedNote` events from both SharedVault and ERC20CoinVault, plus `PriceUsed`, an RLS `Transfer`, and `FeeSettled`. The wallet's 154.56 RLS fee breakdown matches the on-chain `FeeSettled` event exactly.

A separate read-only UserRegistry audit found that both `@anara` and `@kittynim` are registered and each has a non-empty ML-KEM auditor ciphertext (1,088 bytes) and AES auditor ciphertext (92 bytes). The selected registry also exposes a non-empty auditor public key. This establishes **on-chain encrypted auditor-record presence**, not successful auditor decryption.

The documented testnet auditor is Rayls. A specific live decryption by an authorized auditor remains unverified and is not claimed.

## 1. New Private Send — 29 November 2026

### Wallet-side observation

- Sender wallet label: `@anara`
- Recipient wallet label: `@kittynim`
- Asset and amount: `2 USDr`
- Wallet mode: `Shielded`
- Sender UI showed a private send completion.
- Recipient Activity showed `Received +2 USDr` with the matching transaction hash.

These usernames and the 2 USDr presentation are wallet-UI evidence. The public transaction's `from` field is the relayer, not the sender's account address. The account addresses are separately mapped by the selected UserRegistry record below.

### Public transaction and RPC verification

- **Transaction:** `0x2d5f8c61aef541b21197a02c3cffa4d8ed582e4fed6cd0da158d5e7c95bfe235`
- **Block:** 26,046,698
- **Timestamp:** 2026-11-29 02:55:35 UTC / 09:55:35 WIB
- **Network:** chain ID 7295799 (`0x6f5337`)
- **Outer transaction method:** `relay`
- **Relayer:** `0xa5f0C684EB49866a9f62f901Cd85f98a19DA0Ac8`
- **Outer destination:** EnygmaRelay `0x57029f958917C80Db8cce0ab02d380fE9778B6c3`
- **Receipt status:** `0x1` (success)
- **Gas used:** 2,444,573 / 2,981,692
- **Gas price / effective gas price:** 48 Gwei
- **Receipt logs:** 13
- **Explorer internal-transactions endpoint:** zero records returned
- **Explorer token-transfers endpoint:** one RLS transfer returned

Explorer and RPC independently returned matching transaction hash, block number, relayer sender, relay destination, gas usage, receipt status, and block timestamp. The relay calldata contains the nested SharedVault selector `0xaacd552c`, consistent with `transferV2`; the outer on-chain method remains `relay`.

### Receipt event inventory

| Log index | Event | Emitter / scope | Decoded summary |
|---:|---|---|---|
| 0 | `PriceUsed` | price-related contract `0x6769A5...1a56f3A` | pricing/oracle event |
| 1 | `Nullifier` | SharedVault proxy | vaultId 2, treeNumber 0 |
| 2–3 | `Commitment` ×2 | SharedVault proxy | two commitments, vaultId 2 |
| 4–5 | `EncryptedNote` ×2 | SharedVault proxy | two encrypted notes, vaultId 2 |
| 6 | `Nullifier` | ERC20CoinVault `0x97b5...b890795` | vaultId 1, treeNumber 0 |
| 7–8 | `Commitment` ×2 | ERC20CoinVault | two commitments, vaultId 1 |
| 9–10 | `EncryptedNote` ×2 | ERC20CoinVault | two encrypted notes, vaultId 1 |
| 11 | `Transfer` | RLS token | 20.16 RLS from relayer to `0x71AF...83548B95` |
| 12 | `FeeSettled` | EnygmaRelay | 154.56 RLS total; 134.40 RLS relayer part; 20.16 RLS treasury part |

The raw nullifier values, commitment values, and ciphertext contents are preserved in the user's local audit archive, not copied into this public evidence record. The table records the event types, emitters, and relevant decoded structure only. A vaultId is not an ERC-20 token identifier; this record does not infer token identity from vaultId alone.

## 2. Fee reconciliation

The wallet UI showed **154.56 RLS** total, split into 134.40 RLS gas component and 20.16 RLS Rayls Foundation component. The on-chain `FeeSettled` event decoded to the same total and split:

- `amount`: 154.56 RLS
- `relayerPart`: 134.40 RLS
- `treasuryPart`: 20.16 RLS

The RLS `Transfer` event records the 20.16 RLS transfer from the relayer to `0x71AF09966CBED4434ccA97c40Fa38B8083548B95`. That address also appears in the selected registry's auditor-account list and returns `isAuditor=true`. The address match is an observable correlation; it does not establish legal ownership or identity.

Separately, the EVM transaction fee derived from `gasUsed × effectiveGasPrice` is 117,339,504,000,000,000 wei (0.117339504 native units at 18 decimals). This execution-layer fee must not be conflated with, or added to, the Enygma `FeeSettled` application charge of 154.56 RLS. The public audit record does not assign a token denomination to the raw EVM fee beyond its native-unit representation.

## 3. UserRegistry and auditor-encrypted records

The public wallet JavaScript contains the UserRegistry ABI and the following read functions: `ownerOfUsername(string)`, `isRegistered(address)`, `getAuditCiphertexts(address)`, `auditorPublicKey()`, `getAuditorAccounts()`, and `isAuditor(address)`.

### Selected registry

- Registry key: `UserRegistry`
- Address: `0xA473291FFb33e2276F364fAE169f03c4406719e9`
- Configuration block: 23,212,003
- Bytecode: present
- Registered-user count: 554
- Auditor public key: present, 1,184 bytes (contents not copied)
- Auditor-account array length: 7

The separately configured `UserRegistryV1` candidate is `0x6Bd39b41f26b0A134869DEa79e3765Ce72363073` (configuration block 21,376,852). It has contract code and returned five users, two auditor-account entries, and no username match for the two test accounts. It is retained as an alternate configured candidate, not silently treated as the registry holding the two matching records.

### Account-level results

| Username | Account address | isRegistered | ML-KEM auditor ciphertext | AES auditor ciphertext |
|---|---|---:|---:|---:|
| `@anara` | `0x0c5b369ad7d0c4e051a2887575f7fc85e0ccd0b5` | true | present, 1,088 bytes | present, 92 bytes |
| `@kittynim` | `0x680d90983da58bcb7d127e3421193274e84e0efc` | true | present, 1,088 bytes | present, 92 bytes |

### Auditor-account status

The registry returned seven auditor-account entries. Four returned `isAuditor=true`; three returned `isAuditor=false`. Therefore the correct result is **seven entries, four currently passing the auditor-status check**, not seven active auditors.

The address `0x71AF09966CBED4434ccA97c40Fa38B8083548B95` is one of the four addresses returning true.

### What this proves — and what it does not

**Verified by read-only RPC:**
- both usernames resolve to different addresses in the selected UserRegistry;
- both addresses return `isRegistered=true`;
- each account has non-empty ML-KEM and AES auditor ciphertext records;
- the registry has a non-empty auditor public key;
- four of seven auditor-account entries return `isAuditor=true`.

**Not established:**
- ciphertext presence and size do not prove successful decryption;
- no private auditor key, personalKey, or ciphertext content was obtained or used;
- no authorized Auditor View session was performed by the researcher;
- the identity/legal ownership behind auditor addresses has not been independently established.

An authorized Rayls-side Auditor View confirmation is still required to demonstrate successful decryption of a specific account/transaction.

## 4. Historical 21 November investigation remains separate

The earlier transaction `0x09edab2bb8914aea3c905608ea9fcd09c056a470a5e150df03e0b324eff525bb` remains a separate historical case:

- Date/time: 2026-11-21 09:40:42 UTC
- Block: 24,825,928
- Method: `transferV2`
- Receipt: one Nullifier, three Commitments, three EncryptedNotes.

Its SharedVault proxy/governance findings and unresolved historical implementation attribution remain as recorded in the [2026-11-28 historical findings summary](enygma-findings-summary-2026-11-28.md). Do not merge the 21 November receipt into the 29 November 13-log receipt.

## 5. Research conclusions and limitations

The new user-run test establishes a functional shielded Send flow between two registered test accounts, corroborated by the recipient wallet UI and successful on-chain relay receipt. The public receipt exposes cryptographic artifacts and relay/fee metadata, while the wallet-side evidence shows the recipient receiving 2 USDr.

The new registry read establishes that both accounts have auditor-encrypted key records stored on-chain. It does not prove the auditor can decrypt them. The product's documented testnet auditor is Rayls; a successful independent decryption test remains pending authorized confirmation.

Enygma Public remains a **testnet pilot**. These observations must not be generalized into a claim that the product is production-ready or that every privacy/governance property has been independently audited.

## 6. Evidence index

- [29 November Private Send transaction audit JSON](enygma-public-private-send-audit-2026-11-29.json)
- [29 November UserRegistry auditor-escrow audit JSON](enygma-public-user-registry-auditor-escrow-2026-11-29.json)
- [Historical 21 November transaction and receipt](enygma-public-transfer-v2-relayer-fee-2026-11-27.json)
- [Historical SharedVault receipt/source comparison](enygma-shared-vault-id-and-receipt-circuit-2026-11-28.json)
- [Historical proxy/governance investigation](investigation-checkpoint-2026-11-28.md)
- [Video evidence preservation notes](evidence/videos/README.md)

## 7. Reproducibility and safety

The user executed a read-only Bash audit in Codespaces. The transaction audit called Explorer endpoints and read-only RPC methods (`eth_chainId`, `eth_getTransactionByHash`, `eth_getTransactionReceipt`, and `eth_getBlockByNumber`). The registry audit used read-only RPC `eth_call` against the configured registry candidates.

No transactions were submitted during either audit. No repository files were changed by the terminal audits. Private keys, personalKey values, and ciphertext contents were not printed or committed. The user-supplied wallet recording/screenshots and terminal outputs remain the evidence source for the UI observations and RPC outputs summarized here.
