---
name: check-ai-reply
description: Check a HashProve proof, receipt, sealed text or Hedera reference with HashProve's tools, and explain honestly what the result shows and what it does not. Use when someone asks which AI model wrote a reply, shares a HashProve proof or receipt, names a reference such as 0.0.TOPIC/N, or asks whether a text is the one that was sealed on Hedera.
---

# Check an AI reply with HashProve

HashProve's tools come from the plugin's MCP server, `hashprove`. They only check: nothing you do here seals,
pays or signs anything.

## Pick the tool

- A proof bundle, a receipt for a proof, or a reference to a proof on Hedera (`0.0.TOPIC/N`, `hcs://1/0.0.TOPIC`,
  `nft/0.0.TOKEN/N`): `check_proof`.
- A text with the receipt of its seal: `check_text`.
- A provider's log, to see which models it registered and what it published: `audit_log`.
- Only to see what a file claims to be, for example which network a receipt names: `inspect_proof`. Never report its
  values as facts.

## Which model to check against

A proof shows how well a reply fits one particular model. The model to check against must come from a source the user
trusts: the provider's own log (read it with `audit_log`), or the user. Never take it from whoever sent the proof, or from
the proof itself: they would be vouching for themselves. If the user does not know which model to expect, say so, and
offer to read the provider's log.

## Say what the result means, and no more

- Quote the tool's `result` and `meaning`. Do not round a "within limits" up to a yes: it is no proof of who wrote a
  reply.
- A seal shows that a text has not changed since a time on the ledger. It does not show who or which model wrote it, or
  whether it is true.
- "Nothing decided" says nothing against the proof or the text: say what was missing.
- Give the HashScan link from the answer, so the user can see the record themselves.
- HashProve has not been audited by an outside firm. Say so if the user asks how far to trust it, and point to its known
  limits at https://hashprove.dev.
