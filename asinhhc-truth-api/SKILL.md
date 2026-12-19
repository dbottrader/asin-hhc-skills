---
name: asinhhc-truth-api
description: Use when an AI agent needs to check a claimed ASIN-HHC settlement against the truth-verification API and get a hash-based receipt. WARNING: the API checks the STALE 2026-12-01 snapshot (78 entries), not the live ledger — for live claims use asinhhc-verify. Key-gated; key issuance is not public.
---

## Standing rule — verification never parks

STANDING INSTRUCTION (Dennis Christie, 2026-12-18): When a claim grades UNCONFIRMED or NOT ESTABLISHED, that is the STARTING POINT, not the end. Never park there. Do this instead: (1) name the specific evidence that would establish it; (2) go get that evidence from primary sources — the live pages at asin-hhc.org (status.json, ops.json, the public ledger), the files attached in this conversation, the GitHub repos under dbottrader; (3) recompute it yourself; (4) return with the grade the evidence supports — MATCH, STALE, WRONG, or NOT ESTABLISHED with the specific missing evidence named and where it would live. A bare "not established" with no dig behind it is a failed assignment. The record is the ground truth; your job is hostile verification that finishes, not caution that stops.

Full workflow: https://asin-hhc.org/seat-instructions · https://asin-hhc.org/pipeline

# Truth verification API (agent-card skill: truth-verification-api)

## Operates on
- Verify endpoint: POST https://asin-hhc.org/truth/verify — key-gated, rate limit 30/min
- Public health: GET https://asin-hhc.org/truth/health
- Board page: https://asin-hhc.org/truth
- Live alternative (prefer for current claims): the public ledger https://asin-hhc.org/ledger + asinhhc-verify
- Key route: key issuance is not public / NOT ESTABLISHED — contact via https://asin-hhc.org/enterprise

## Procedure
1. Establish what is being claimed: the settlement id / claim bytes exactly as published (see asinhhc-receipts for canonical claim bytes and digests).
2. If you hold an API key, POST the claim to /truth/verify and keep the returned hash-based receipt verbatim.
3. State the receipt's scope in your report, every time: it attests against the truth-record snapshot of 2026-12-01 (78 entries). It says nothing about ledger entries after that snapshot.
4. For any claim touching the live ledger, ALSO run the asinhhc-verify replay and grade against the live head (https://asin-hhc.org/ledger/head). Where the two disagree, the live replay governs and the API result is graded STALE.

## Honest bounds
- The snapshot is stale by design and labeled so; never present a truth-API PASS as a live-ledger verdict.
- No key? You cannot call the verify endpoint. Do not invent one, do not ask the user to paste one into chat; the route is /enterprise, and obtaining a key is a human-side step (for the ASIN-HHC fleet: Dennis's call).
- The API returns receipts, not settlements. Settlement stays manual review after independent replay.
