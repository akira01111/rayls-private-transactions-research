# Enygma Public Testnet — Private Send and DvP Experiment Plan

**Plan date:** 2026-11-29  
**Environment:** Rayls Public Chain testnet, chain ID 7295799  
**Wallet:** https://enygma-testnet.rayls.com  
**Explorer:** https://testnet-explorer.rayls.com  
**Status:** plan only; no result is claimed until the user signs, submits, and verifies the transactions.

## Purpose

Run two separate user-controlled experiments:

1. **Required Stage 3:** a new shielded private Send from Account A to registered Account B. Use test USDr as the payment asset so the experiment differs from the historical 2026-11-21 RLS payment.
2. **Additional experiment:** a private DvP offer in which Account A offers test USDr for test RLS from Account B, then Account B accepts.

The DvP result must not substitute for the Stage 3 private Send unless the official quest brief explicitly changes the requirement.

## Safety and test boundaries

- Use test tokens only. Rayls says the testnet tokens have no value and the testnet may be reset.
- The user must approve every wallet action with their own passkey. An assistant or researcher must not sign or submit on the user's behalf.
- Never save or share seed phrases, passkeys, spend keys, view keys, nullifier keys, or auditor credentials.
- Use separate browser profiles/sessions for Accounts A and B so the two account contexts are not accidentally switched.
- Keep screenshots clear of key material and passkey dialogs.
- The wallet's live fee preview is authoritative for the amount requested at signing time. Document the preview; do not assume a fee from an older recording.

## Preflight — both accounts

1. Open the official Enygma Public testnet wallet in two separate browser profiles or sessions.
2. Confirm Account A and Account B can both sign in.
3. Confirm both accounts are registered. A shielded payment recipient must already be registered.
4. Record only research labels such as "Account A — sender" and "Account B — recipient"; do not place key material in notes.
5. Inspect public and shielded balances in both accounts.

For the later DvP test:
- Account A needs shielded USDr for the offered leg and enough shielded RLS for gas.
- Account B needs shielded RLS for the requested leg and additional shielded RLS for gas.
- Keep the amounts small and within the balances shown by the wallet. No exchange ratio is prescribed by this plan.

## Experiment 1 — Stage 3 private Send (required)

### A. Prepare the sender balance

1. In Account A, open **Assets**.
2. If necessary, use **Shield** to move a small amount of public test USDr into the shielded balance.
3. Ensure Account A has enough shielded RLS for the Send gas. If RLS is only public, shield a small amount first.
4. Review the wallet's fee preview before approving any shield operation. Shielding/unshielding are public operations; the chain reveals the address, token, and amount.

### B. Send privately

1. In Account A, select **Send**.
2. Select Account B by its registered username.
3. Enter a small test USDr amount.
4. Review the preview before signing:
   - public information, including the fact the transaction occurs and the relayer/gas/cryptographic artifacts;
   - information hidden from public observers;
   - information available to the deployment auditor.
5. Confirm the recipient and amount. The official visibility documentation says a recipient sees the token and amount received but not the sender identity from the note; the auditor can read the shielded transaction.
6. The user signs with Account A's passkey and submits.

### C. Inspect and preserve evidence

1. Copy the successful transaction hash.
2. Open the transaction in the Rayls testnet Explorer.
3. Record chain, status, block, timestamp, method/selector, from/to, relayer, gas, and visible logs/events.
4. Identify Nullifier, Commitment, and EncryptedNote events where present. Match values only when the receipt/log data support an exact match.
5. In Account B, confirm the shielded USDr receipt in the wallet/Activity.
6. Compare the wallet preview with what the public Explorer actually reveals.
7. Fill `analysis/deep-answer/stage-3-self-verification.md` from the new transaction. Keep the 2026-11-21 historical transaction separate.

## Experiment 2 — Private DvP (additional, after Experiment 1)

### A. Confirm both sides can fund the trade and fees

1. Account A must have enough shielded USDr for the offered side and shielded RLS for its gas.
2. Account B must have enough shielded RLS for the requested side and additional shielded RLS for gas.
3. Do not proceed if the wallet's fee preview shows insufficient shielded RLS.

### B. Create the offer from Account A

1. Open the DvP action from Account A's wallet home screen.
2. Select the registered Account B as the single counterparty for this offer.
3. Choose **USDr** as the token Account A gives and enter a small amount.
4. Choose **RLS** as the token Account A asks to receive and enter the amount Account B will provide.
5. Leave the default one-day deadline for the first test, or choose a deadline at least ten minutes in the future. Do not use a short deadline that may expire while the recipient switches sessions.
6. Review the terms, counterparty, deadline, public/hidden/auditor preview, and gas shown by the wallet.
7. The user signs with Account A's passkey and selects **Offer privately**.

Expected pending state from the official description: Account A's offered balance becomes **Under offer**; Account B sees an incoming offer. No settlement has happened yet.

### C. Accept from Account B

1. Switch to Account B's separate browser session.
2. Open the DvPs/incoming-offer view.
3. Select the offer from Account A and check the requested RLS amount and USDr amount to be received.
4. Review the acceptance preview and shielded RLS gas.
5. Select **Accept privately**.
6. The user signs with Account B's own passkey.

Expected completed state from the official description: both sides settle together in one on-chain acceptance call; Account A gives USDr and receives RLS, while Account B gives RLS and receives USDr.

### D. Inspect and preserve DvP evidence

Record the offer transaction and acceptance/settlement transaction separately. Preserve:
- hashes, blocks, timestamps, status, method/selector, and public events/logs;
- the DvPs tab before and after acceptance;
- the **Under offer** state before acceptance;
- the final balances and Activity/Swapped entries in both accounts;
- each account's privacy preview;
- what the Explorer shows and does not show.

Do not conclude that the DvP is private merely from a successful swap. Compare the actual public record with the official preview and the visibility claims below.

## Official visibility claims to test against observations

| Audience | Official DvP description |
|---|---|
| Public Explorer | Offer occurrence, deadline, and whether it later settled, was edited, or taken back; not the parties, tokens, or amounts. |
| Relayer | No more than the public; neither account address is in the relayed transactions. |
| Counterparty | Offer terms and identity of the offer creator. |
| Auditor | Both parties, both tokens, and both amounts, including past offers. The Rayls Foundation holds the auditor key on this testnet pilot. |

These are official product claims, not independently established results of this planned experiment.

## Feature scope and limitations

- A DvP offer goes to one registered account.
- The default offer lifetime is one day; the minimum selectable future deadline is ten minutes; no-end is also documented.
- A pending offer can be edited or taken back according to the official announcement.
- Offers by link and a DvP-specific fee output inside the proofs are listed as roadmap, not current features.
- Gas for each DvP step is shown and paid from shielded RLS.
- The official DvP announcement uses illustrative test accounts and quantities. They are not a required exchange ratio or economic recommendation.
- No independent auditor decryption is performed or claimed.

## Required evidence classification

Separate:
- direct wallet observation;
- direct Explorer/RPC observation;
- official documentation claim;
- comparison between the two;
- unresolved discrepancy.

Do not infer hidden amounts, ownership, or auditor decryption from public ciphertexts. Do not mark Stage 3 complete until Experiment 1 is successful and its evidence is inspected and saved.
