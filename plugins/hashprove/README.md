# HashProve plugin

Check whether a text is the one that was sealed on the Hedera ledger, read an AI provider's HashProve log, and see what
a HashProve proof claims.

[HashProve](https://coldai.org/hashprove/) checks proofs made with the open-source
[FlashProve](https://github.com/anthropics/FlashProve) standard, and records proofs and seals on Hedera, a public ledger
that nobody can rewrite. It is made by ColdAI LLC and is open source under the Apache-2.0 licence:
[github.com/ColdAI-org/hashprove](https://github.com/ColdAI-org/hashprove). It is an independent project, not affiliated
with Anthropic, Hedera, Succinct or trustless-ai.

## What it does

The plugin connects Claude to HashProve's MCP server at `https://hashprove.dev/mcp` and one skill, `check-ai-reply`. When you share a HashProve proof, a receipt, a
sealed text or a reference to one on Hedera, Claude can check it for you:

| Tool | What it does |
|---|---|
| `check_text` | Checks that a text is the one that was sealed on Hedera, and since when. It does not show who wrote it. |
| `audit_log` | Reads a provider's HashProve log on Hedera: which models it registered, and its seals and public proofs. |
| `inspect_proof` | Shows what a proof or receipt claims about itself, without checking it. |

## Examples

- "Read the HashProve log of account 0.0.10991263 on Hedera. Which models has it registered, and is the log unbroken?"
- "Here is a text and its HashProve receipt. Is this exactly the text that was sealed, and since when?" (paste both)
- "What does this HashProve proof claim: which model, and which reply?" (paste the proof file or its base64)

## What it does not do

This plugin only checks. It seals nothing, has no wallet, holds no keys, makes no payments and needs no account. A
proof shows how well a reply fits a model that you name; it cannot tell you which model to expect. A seal shows that a
text has not changed since it was sealed; it does not show who wrote it or whether it is true.

## Checking a proof itself

One proof check takes more computing than the hosted server may spend on a request, so this plugin does not check the
zero-knowledge proof. It sends you to [hashprove.dev/#check](https://hashprove.dev/#check), which checks it in your own
browser, or to `npx hashprove check` on your own computer.

## Your data

The server at hashprove.dev runs on Cloudflare. It reads the records you name from Hedera's public mirror nodes and
keeps nothing from one request to the next, except counts for its rate limits for a minute. ColdAI stores nothing of
what you check; Cloudflare handles the requests as it handles any website's. Privacy policy: [hashprove.dev/privacy](https://hashprove.dev/privacy).

## Install

In Claude Code:

```
/plugin marketplace add ColdAI-org/hashprove-plugin
/plugin install hashprove@hashprove
```

## Support

[coldai.org/contact](https://coldai.org/contact/). Known limits of HashProve: [hashprove.dev](https://hashprove.dev/).
HashProve has not been audited by an outside firm.
