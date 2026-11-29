# Rayls Enygma Public — transaction privacy

**Status:** official visibility documentation inspected; a new 29 November shielded Private Send was completed and its public receipt independently checked through Explorer and RPC.

## Visibility matrix (documented behavior)

| Party | Can see | Cannot see |
|---|---|---|
| Anyone / explorer | Registered account address, public keys, username; shield/unshield address, token and amount; occurrence of shielded payment, relayer, gas fee, nullifiers, commitments and encrypted notes | Sender, recipient, amount and spent notes for shielded payment; token moved in shared vault |
| Recipient | Amount and token of each payment received | Sender identity from the note |
| Sender | Its own payments | Other accounts' balances and payments |
| Relayer | Publicly visible information, token used for its pricing, gas fee paid to it | Sender, recipient and amount of a shielded payment |
| Auditor | Every shielded transaction decrypted: sender, recipient, amount, token; invites/claims and Foundation fees | Spend keys; cannot spend or move users' funds |

## Observed 29 November Private Send

The wallet recording/screenshots show a shielded Send of 2 USDr from the sender account labelled `@anara` to the registered recipient account labelled `@kittynim`. The recipient wallet's Activity displayed `Received +2 USDr` and the matching transaction hash.

- Transaction: `0x2d5f8c61aef541b21197a02c3cffa4d8ed582e4fed6cd0da158d5e7c95bfe235`
- Block: 26,046,698
- Timestamp: 2026-11-29 09:55:35 WIB
- Outer method: `relay`
- Outer sender: relayer `0xa5f0C684...19DA0Ac8`
- Outer destination: EnygmaRelay `0x57029f958917C80Db8cce0ab02d380fE9778B6c3`
- Receipt status: success
- Public receipt: 13 logs including Nullifier, Commitment, EncryptedNote, Transfer, and FeeSettled events.

The public transaction's `from` field is the relayer, not the sender wallet account. The usernames and 2 USDr amount are corroborated by the wallet UI and recipient Activity, not directly decoded from the public relay sender field.

The receipt includes two Nullifier events, four Commitment events, and four EncryptedNote events across the SharedVault and ERC20CoinVault emitters. It also includes a PriceUsed event and the RLS fee events. The vaultId fields are recorded in the transaction evidence JSON; they should not be interpreted as ERC-20 token IDs.

## Fee observation

The wallet showed a total application fee of 154.56 RLS: 134.40 RLS gas component plus 20.16 RLS Rayls Foundation component. The on-chain `FeeSettled` event reports the exact same amount split. A separate EVM execution fee is calculated from gas used and effective gas price; it is a different fee layer and must not be conflated with the application-level `FeeSettled` amount.

## Important boundary

Shielding, unshielding and registering are public activities. When public tokens move into or out of a vault, the address, token and amount are visible on-chain. A shielded payment is different: its sensitive payment details are hidden from public observers, while encrypted note data and commitments remain visible.

## Evidence

1. [Who sees what in Enygma Public](https://docs.rayls.com/docs/enygma-public-who-sees-what)
   - Codespace retrieval: HTTP 200; 196,863 bytes.
   - SHA-256: 17704cffaf946d917d32ec35d77b6b2c00acf2aa368b835903ca6aff9e04c0d2.
2. [How Enygma Public works](https://docs.rayls.com/docs/how-enygma-public-works)
3. [29 November Private Send transaction audit JSON](../../../rayls-enygma/enygma-public-private-send-audit-2026-11-29.json)
4. [29 November UserRegistry auditor-escrow audit JSON](../../../rayls-enygma/enygma-public-user-registry-auditor-escrow-2026-11-29.json)

## Classification and limitations

- Official documentation claim: public observers can see ciphertext/commitment/nullifier-related data, but not the private parties and values of a shielded payment.
- Independently observed: the 29 November wallet flow and recipient UI showed a 2 USDr shielded payment was sent and received.
- Independently verified on-chain: the relay receipt succeeded and emitted the stated cryptographic and fee events.
- Independently verified on-chain: both accounts have registered UserRegistry entries and auditor-encrypted ciphertext records.
- Not independently verified: successful auditor decryption of this specific payment.
- Documentation claims are not the same as an independent decryption test.
- Do not infer that every on-chain action is private: shield, unshield, and registration are explicitly public.
