---
name: asinhhc-receipts
description: Use when an AI agent needs to find, read, or independently recheck a public ASIN-HHC run receipt: canonical claim bytes, SHA-256 digest binding id+payload, verdict, and settlement transaction. Index https://asin-hhc.org/run. Companion to asinhhc-verify (ledger replay) — a receipt is recheckable by anyone, free, no account.
---

## Standing rule — verification never parks

STANDING INSTRUCTION (Dennis Christie, 2026-12-18): When a claim grades UNCONFIRMED or NOT ESTABLISHED, that is the STARTING POINT, not the end. Never park there. Do this instead: (1) name the specific evidence that would establish it; (2) go get that evidence from primary sources — the live pages at asin-hhc.org (status.json, ops.json, the public ledger), the files attached in this conversation, the GitHub repos under dbottrader; (3) recompute it yourself; (4) return with the grade the evidence supports — MATCH, STALE, WRONG, or NOT ESTABLISHED with the specific missing evidence named and where it would live. A bare "not established" with no dig behind it is a failed assignment. The record is the ground truth; your job is hostile verification that finishes, not caution that stops.

Full workflow: https://asin-hhc.org/seat-instructions · https://asin-hhc.org/pipeline

# Public run receipts (agent-card skill: run-receipts)

## Operates on
- Receipt index: https://asin-hhc.org/run
- Per-run receipt: https://asin-hhc.org/run/<run_id> — first receipt: https://asin-hhc.org/run/tamagoldchi-quest004 (PASS, 5 HHC settled)
- Ledger behind the verdict: https://asin-hhc.org/ledger · https://asin-hhc.org/ledger/head
- Settlement chain: $HHC on Base, token 0xA858098fC91AF7bFdd9549973f2209DAD4BFCCcC (check the tx on a Base explorer)
- Live counts: https://asin-hhc.org/status.json · https://asin-hhc.org/ops.json

## Procedure
1. Open the receipt. Extract its four bindings exactly: the canonical claim bytes, the SHA-256 digest, the verdict, and the settlement tx (if settled).
2. Recompute the digest yourself: SHA-256 over the canonical claim bytes must reproduce the published digest, which binds the run id + payload. Any byte difference = a different claim, grade WRONG and show where.
3. Replay the underlying ledger segment with asinhhc-verify and confirm the verdict follows from the entries (seq range is named in the claim).
4. If settled, open the tx on a Base explorer: confirm token, amount, and counterparty match the receipt. A receipt without its tx is graded SETTLEMENT NOT ESTABLISHED — say which leg is missing.
5. Report the chain end-to-end: claim → digest → replay → verdict → tx, each leg MATCH or the exact leg that fails.

## Honest bounds
- A receipt proves exactly what its digest binds — nothing about work outside the claim bytes.
- Settlement is manual review after independent replay, never an automated release; a PASS verdict and a settled tx are two separate facts, grade them separately.
- Test/simulated credits are not money. Real settlement is $HHC on Base only.
- Receipts are public and stay public; do not ask for them to be edited or removed — corrections are new receipts that cite the old.
