# HashProve for Claude

Check which AI model wrote a reply, and whether a text is the one that was sealed on the Hedera ledger.

[HashProve](https://coldai.org/hashprove/) checks proofs made with Anthropic's open-source
[FlashProve](https://github.com/anthropics/FlashProve), and records proofs and seals on Hedera, a public ledger that
nobody can rewrite. It is made by ColdAI LLC and is open source under the Apache-2.0 licence:
[github.com/ColdAI-org/hashprove](https://github.com/ColdAI-org/hashprove). It is an independent project, not affiliated
with Anthropic, Hedera, Succinct or trustless-ai.

## What it does

The plugin adds HashProve's MCP server and one skill, `check-ai-reply`. When you share a HashProve proof, a receipt, a
sealed text or a reference to one on Hedera, Claude can check it for you:

| Tool | What it does |
|---|---|
| `check_proof` | Checks a HashProve proof: how well an AI reply fits one particular model. You name the model, from a source you trust. |
| `check_text` | Checks that a text is the one that was sealed on Hedera, and since when. It does not show who wrote it. |
| `audit_log` | Reads a provider's HashProve log on Hedera: which models it registered, and its seals and public proofs. |
| `inspect_proof` | Shows what a proof or receipt claims about itself, without checking it. |

## What it does not do

This plugin only checks. It seals nothing, has no wallet, holds no keys, makes no payments and needs no account. A
proof shows how well a reply fits a model that you name; it cannot tell you which model to expect. A seal shows that a
text has not changed since it was sealed; it does not show who wrote it or whether it is true.

## How it runs, and your data

Claude starts the server on your own computer with `npx -y hashprove@0.1.1 mcp`, which downloads that exact version of
the [hashprove package](https://www.npmjs.com/package/hashprove) from npm. It needs Node.js 22.15 or newer. Proofs are
checked on your computer, with Succinct's own SP1 verifier. To read the ledger, the server asks Hedera's public mirror
nodes (mainnet.mirrornode.hedera.com, or testnet if you ask for it) for the records you name. Nothing else is sent anywhere, and ColdAI receives
nothing. Privacy policy: [hashprove.dev/privacy](https://hashprove.dev/privacy).

## Install

In Claude Code:

```
/plugin marketplace add ColdAI-org/hashprove-plugin
/plugin install hashprove@hashprove
```

## Support

[coldai.org/contact](https://coldai.org/contact/). Known limits of HashProve: [hashprove.dev](https://hashprove.dev/).
HashProve has not been audited by an outside firm.
