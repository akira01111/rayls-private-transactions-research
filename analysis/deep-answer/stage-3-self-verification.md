# Stage 3 — Enygma Public self-verification

Status: **completed for the user-run shielded Private Send and public receipt verification on 2026-11-29.** The separate authorized auditor-decryption confirmation remains pending and is not required to claim that the Private Send transaction succeeded.

## Test environment

- Wallet: https://enygma-testnet.rayls.com
- Network: Rayls Public Chain Testnet
- Chain ID: 7295799
- Explorer: https://testnet-explorer.rayls.com
- Tokens: test USDr and test RLS with no real value
- Documented testnet auditor: Rayls

Sources:
- [Try Enygma Public on testnet](https://docs.rayls.com/docs/try-enygma-public-on-testnet)
- [Enygma Public](https://docs.rayls.com/docs/enygma-public)

## Completed user-run transaction

- Sender wallet label: @anara
- Recipient wallet label: @kittynim
- Asset / amount: 2 USDr
- Mode: Shielded
- Sender UI: "Sent 2 USDr privately"
- Recipient UI: Activity showed "Received +2 USDr"
- Transaction hash: `0x2d5f8c61aef541b21197a02c3cffa4d8ed582e4fed6cd0da158d5e7c95bfe235`
- Block: 26,046,698
- Timestamp: 2026-11-29 09:55:35 WIB
- Outer transaction method: `relay`
- Receipt status: success
- Receipt log count: 13

## Completed public audit

- [Transaction and receipt audit record](../rayls-enygma/enygma-public-private-send-audit-2026-11-29.json)
- [UserRegistry auditor-encrypted record audit](../rayls-enygma/enygma-public-user-registry-auditor-escrow-2026-11-29.json)

The receipt contains:
- one PriceUsed event;
- two Nullifier events;
- four Commitment events;
- four EncryptedNote events;
- one RLS Transfer event; and
- one FeeSettled event.

The wallet's 154.56 RLS fee breakdown (134.40 RLS plus 20.16 RLS) matches the on-chain FeeSettled event. A separate EVM execution fee is recorded separately in the audit JSON.

## UserRegistry read-only result

Both accounts are registered in selected UserRegistry `0xA473291FFb33e2276F364fAE169f03c4406719e9`:

| Username | Address | Registered | ML-KEM ciphertext | AES ciphertext |
|---|---|---:|---:|---:|
| @anara | `0x0c5b369ad7d0c4e051a2887575f7fc85e0ccd0b5` | true | present, 1,088 bytes | present, 92 bytes |
| @kittynim | `0x680d90983da58bcb7d127e3421193274e84e0efc` | true | present, 1,088 bytes | present, 92 bytes |

This proves non-empty encrypted auditor records exist in the selected on-chain registry. It does not prove that the auditor has successfully decrypted either account's record.

## Remaining auditor verification

- [ ] Obtain authorized Rayls confirmation through the testnet Auditor View that the 29 November transaction can be decrypted and reveals sender, recipient, asset, amount, and timestamp.
- [ ] Preserve a redacted screenshot or CSV response if supplied by Rayls.

This is an authorization-dependent verification. Do not request, expose, or use private auditor credentials.

## Evidence and safety boundaries

- Use test tokens only; do not bridge or spend real-value assets for this exercise.
- Never share a seed phrase, passkey, spending key, viewing key, or private auditor credentials in chat or repository evidence.
- A public explorer inspection verifies public transaction evidence, not successful auditor decryption.
- Account labels are wallet-UI evidence. The public relay transaction's sender is the relayer; do not claim the public `from` address is @anara.
- No private key, personalKey, or ciphertext content is included in this record.
