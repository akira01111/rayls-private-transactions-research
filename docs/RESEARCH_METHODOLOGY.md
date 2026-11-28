# Research Methodology

## Purpose

This document defines how claims are collected, classified, compared, and carried into the Deep Answer article and Enygma forensic records.

The repository is intended to support traceable research. It is not a security-audit certification, legal opinion, or proof that a named financial institution has deployed a particular architecture.

## Evidence classes

| Class | Meaning | Publication treatment |
|---|---|---|
| Direct observation | A transaction, receipt, log, RPC/API response, or source file was directly inspected. | State precisely what was observed and where. |
| Verified fact | A value or relationship is directly corroborated by evidence, such as a statement value matching an event log. | Publish with the supporting record or source. |
| Official documentation claim | The project states that a product or protocol behaves in a particular way. | Attribute the claim to the project; do not call it independently tested. |
| Current-source observation | Behavior or structure appears in a source version inspected at a recorded date. | State the source/version and do not assume the same code was active historically. |
| Reconstruction | Multiple dated observations support a historical sequence or best-supported explanation. | Label it as a reconstruction and retain unresolved alternative paths. |
| Inference | A reasoned interpretation that is not directly established. | Keep internal unless necessary; never present as a fact. |
| Unknown / not verified | Evidence is missing, unavailable, ambiguous, or insufficient. | Do not fill the gap by assumption. Omit the claim from public conclusions. |

## Source hierarchy and provenance

Prefer primary material:

1. Official product or protocol documentation.
2. Verified contract source code and versioned specifications.
3. Explorer transaction details, receipts, logs, and direct read-only RPC responses.
4. Reproducible local analysis and calculations.
5. Secondary material only where it adds context and can be checked.

For each important source, record publisher or contract identity, URL or on-chain identifier, retrieval/observation date, product/version/deployment scope, relevant file/lines/fields/events, and limitations.

An HTTP 200 response and a file hash identify a retrieved snapshot; neither alone proves every semantic claim in that snapshot. An HTTP 403 response body is an access error, not source content.

## Time and version boundaries

Keep separate:

- the date of a historical transaction;
- the date a source file or contract implementation was inspected;
- the date an official document was retrieved; and
- the date a later configuration or upgrade was observed.

A current verified implementation is not automatically the implementation that executed an older transaction. A production base chain does not make every application on it a production deployment. Do not merge product versions or editions.

## On-chain forensic rules

- Preserve transaction hash, chain, block, timestamp, method/selector, destination, calldata/receipt shape, and event emitter.
- Match decoded values to logs only where the exact values match.
- Treat encrypted notes as encrypted artifacts; do not claim plaintext content, ownership, or token denomination without separate evidence.
- Keep current source mapping distinct from historical deployed-circuit attribution.
- A pruned historical state response means the requested state is unavailable. It is not a zero value.
- If RPC and Explorer indexes omit a known transaction-specific event, do not infer that the event never occurred or that no upgrade happened.
- A proposal getter's current executed flag does not, by itself, prove execution time. Use transaction-specific logs and dated transaction records for chronology.

## Comparison rules

For every comparator, keep separate:

1. What is the base network model?
2. What information is private, and to which audience?
3. What can counterparties, validators, notaries, synchronizers, relayers, or auditors see?
4. What authority accompanies a read permission?
5. What is the deployment status of the base network and the specific application?
6. Which product/version does the evidence describe?

Do not treat Ethereum privacy tools as one uniform model. Do not conflate Canton Daml observers with Participant Node Observation permission. Do not use the Corda Enterprise 4.10 observer example as proof of a Corda 5.2 deployment. Do not conflate Rayls Enygma Public with Enygma Sovereign.

## Publication gate

Before a claim enters the article:

- confirm that a source directly supports it;
- classify it correctly;
- add a source link near the relevant sentence;
- preserve version, date, and deployment scope;
- remove unsupported claims rather than padding them with speculation; and
- check that the conclusion does not go beyond the evidence.

Never place seed phrases, passkeys, private keys, viewing keys, spending keys, or private auditor credentials in this repository.
