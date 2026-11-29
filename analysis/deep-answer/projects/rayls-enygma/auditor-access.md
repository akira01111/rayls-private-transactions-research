# Rayls Enygma Public — auditor access

**Status:** official mechanism documented; live testnet registry and per-account encrypted-record presence independently checked by read-only RPC on 2026-11-29; specific auditor decryption not independently performed.

## Documented mechanism

- Each deployment has an auditor key.
- When an account registers, the wallet encrypts a copy of its view key to the deployment auditor public key using the documented ML-KEM-768 mechanism and stores an auditor-encrypted copy in the registry.
- The deployment auditor can use the corresponding authorized mechanism to open account view keys and inspect shielded transactions.
- The view key provides read/decrypt capability, not spend authority. Spending requires the account spend key.
- Official documentation identifies Rayls as the auditor on testnet.
- Relevant registry/shared-vault rules are upgradeable through the owner multisig; the mechanism should not be described as immutable.

## Independent read-only testnet registry check — 2026-11-29

The public Enygma wallet JavaScript asset exposed the UserRegistry ABI and its read functions, including:

- `ownerOfUsername(string)`
- `isRegistered(address)`
- `getAuditCiphertexts(address)`
- `auditorPublicKey()`
- `getAuditorAccounts()`
- `isAuditor(address)`

The selected `UserRegistry` address was `0xA473291FFb33e2276F364fAE169f03c4406719e9` (configured at block 23,212,003). It had contract bytecode, 554 registered users, a non-empty auditor public key (1,184 bytes), and an auditor-account array length of seven.

The two researched accounts returned:

| Username | Address | Registered | ML-KEM auditor ciphertext | AES auditor ciphertext |
|---|---|---:|---:|---:|
| @anara | `0x0c5b369ad7d0c4e051a2887575f7fc85e0ccd0b5` | true | present, 1,088 bytes | present, 92 bytes |
| @kittynim | `0x680d90983da58bcb7d127e3421193274e84e0efc` | true | present, 1,088 bytes | present, 92 bytes |

The selected registry returned seven auditor-account entries. Four addresses returned `isAuditor=true`; three returned false. Do not label all seven as active auditors. One of the four active-status addresses is `0x71AF09966CBED4434ccA97c40Fa38B8083548B95`.

The alternate configured `UserRegistryV1` candidate (`0x6Bd39b41f26b0A134869DEa79e3765Ce72363073`, configuration block 21,376,852) had code but returned no username match for these two accounts. It is retained as an alternate configured candidate, not silently substituted for the selected registry.

## What this test proves

- Both usernames resolve to distinct account addresses in the selected UserRegistry.
- Both account addresses return `isRegistered=true`.
- Each account has non-empty ML-KEM and AES auditor ciphertext records at the stated byte lengths.
- The selected registry has a non-empty auditor public key.
- Four of seven returned auditor-account entries pass the `isAuditor` status check.

The ciphertext contents and private `personalKey` values were not printed, copied, or committed. The check used read-only RPC calls; no transaction was sent.

## What this test does not prove

- Ciphertext presence and byte length do not prove that decryption succeeds.
- The test did not obtain, inspect, expose, or use private auditor credentials.
- The researcher did not perform an authorized Auditor View session.
- The legal owner/identity of auditor addresses was not independently established.
- The fact that a registry record exists does not by itself demonstrate an auditor has successfully opened it.

A specific decryption of the 29 November transaction or the two accounts still requires an authorized Rayls-side Auditor View verification.

## Evidence

1. [Who sees what in Enygma Public](https://docs.rayls.com/docs/enygma-public-who-sees-what)
   - Codespace retrieval: HTTP 200; 196,863 bytes.
   - SHA-256: 17704cffaf946d917d32ec35d77b6b2c00acf2aa368b835903ca6aff9e04c0d2.
   - Relevant official claims: deployment auditor, view-key encryption, and read-not-spend separation.
2. [Enygma Public](https://docs.rayls.com/docs/enygma-public)
3. [How Enygma Public works](https://docs.rayls.com/docs/how-enygma-public-works)
4. [29 November UserRegistry audit record](../../../rayls-enygma/enygma-public-user-registry-auditor-escrow-2026-11-29.json)
5. [29 November Private Send and receipt audit](../../../rayls-enygma/enygma-public-private-send-audit-2026-11-29.json)
