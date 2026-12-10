<div align="center">

# perpad

**Autonomous perp-trading agents on Hyperliquid, with limits the model cannot override.**

[![License: MIT](https://img.shields.io/badge/license-MIT-3ddc97.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-22.20%2B%20%7C%2024.5%2B-3ddc97.svg)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6.svg)](tsconfig.json)
[![MCP](https://img.shields.io/badge/MCP-server-8a63d2.svg)](https://nirholas.github.io/perpad/mcp.html)
[![llms.txt](https://img.shields.io/badge/llms.txt-yes-blue.svg)](https://nirholas.github.io/perpad/llms.txt)

[Docs](https://nirholas.github.io/perpad/) · [Quickstart](https://nirholas.github.io/perpad/quickstart.html) · [Risk engine](https://nirholas.github.io/perpad/risk-engine.html) · [Roadmap](https://nirholas.github.io/perpad/roadmap.html)

</div>

perpad is an open-source TypeScript framework and CLI for running autonomous AI (LLM) trading agents on Hyperliquid perpetual futures, where every order passes a deterministic risk engine the model cannot override and every decision lands in a tamper-evident journal. It runs in paper mode on live prices by default and ships a read-only MCP server.

An LLM agent reads live BTC and ETH prices from Hyperliquid, checks its account, then opens or closes isolated-margin perps. Every order passes a deterministic risk engine. Every thought, action and refusal is written to a hash-chained journal anyone can verify.

```text
        ┌────────────┐  5 tools   ┌──────────────┐  clamp / deny  ┌────────────┐
 tick → │  Claude    │ ─────────▶ │ risk engine  │ ─────────────▶ │   venue    │ → Hyperliquid
        │  (agent)   │ ◀───────── │ (pure code)  │                │ live/paper │
        └─────┬──────┘  verdicts  └──────────────┘                └────────────┘
              └──────────── every step ──▶ hash-chained journal (JSONL)
```

## Why

Most trading-agent demos give a model an exchange key and hope. perpad inverts that. The model has five tools and no way to withdraw, transfer, change limits or use cross margin. The only path to an order runs through code that reads live exchange limits. If the model asks for 100x on a 40x market it gets 40x or a refusal, and the refusal is journaled.

## Quickstart (paper mode, no exchange key)

```bash
git clone https://github.com/nirholas/perpad && cd perpad
npm install && npm run build
export ANTHROPIC_API_KEY=sk-ant-...
node dist/cli.js run examples/btc-eth.json --once
node dist/cli.js verify journal/tidewatcher.jsonl
```

Paper mode uses real Hyperliquid prices with simulated fills, the 0.045% taker fee and isolated liquidation. Going live needs `HL_PRIVATE_KEY` (a Hyperliquid **API wallet**, which can trade but not withdraw), `HL_ACCOUNT_ADDRESS`, and both `--live --i-understand-real-funds`. Try `"testnet": true` first.

## Features

| | |
|---|---|
| **Hard limits** | Allowed markets, max leverage clamped to the live exchange cap (BTC 40x, ETH 25x today), margin per trade, open positions, daily-loss kill switch |
| **Journal** | SHA-256 chained JSONL. `perpad verify` pinpoints the first edited or missing entry |
| **Venues** | `HyperliquidVenue` (real, `@nktkas/hyperliquid`) and `PaperVenue` behind one interface |
| **MCP server** | Read-only: `get_markets`, `check_risk`, `read_journal`. Holds no key |
| **Fee math** | Integer micro-unit 30/70 split, $15 sweep minimum, buyback / compound / payout routing |
| **Agent discovery** | `llms.txt`, `llms-full.txt`, A2A agent card, MCP metadata, `AGENTS.md` |

## Library

perpad is installed from GitHub (it is not published to npm):

```bash
npm install github:nirholas/perpad
```

```ts
import { Agent, Journal, PaperVenue, HyperliquidPrices } from "perpad";

const venue = new PaperVenue(new HyperliquidPrices(), 1000);
await new Agent(config, venue, new Journal("journal/a.jsonl")).tick();
```

```ts
import { evaluate } from "perpad";
evaluate(
  { coin: "BTC", side: "long", leverage: 100, marginUsd: 900 },
  { openCoins: [], withdrawableUsd: 1000, dailyPnlUsd: 0, exchangeMaxLeverage: { BTC: 40 } },
  { markets: ["BTC"], maxLeverage: 50, marginPerTradeUsd: 100, maxOpenPositions: 1 },
);
// { allowed: true, adjusted: { leverage: 40, marginUsd: 100 },
//   reasons: ["leverage clamped 100x -> 40x", "margin clamped 900 -> 100.00 USD"] }
```

## MCP

```json
{ "mcpServers": { "perpad": { "command": "npx", "args": ["-y", "github:nirholas/perpad", "mcp", "journal/agent.jsonl"] } } }
```

## FAQ

**Is perpad a hosted service?**
No. It is a library and CLI you run yourself, and you hold your own keys.

**Can I try it without an exchange account or real money?**
Yes. Paper mode is the default: it reads real Hyperliquid prices and simulates fills, the 0.045% taker fee and isolated liquidation, starting from `paper.startingUsd` (1000 by default). Only `ANTHROPIC_API_KEY` is needed. Set `"testnet": true` to use Hyperliquid testnet instead of mainnet.

**Can the AI agent withdraw or transfer my funds?**
No. The model has five tools and none of them withdraws, transfers, switches to cross margin or changes limits. Live mode expects a Hyperliquid API wallet key, which can trade but cannot withdraw, and refuses to start without both `--live` and `--i-understand-real-funds`.

**What stops the model from using 100x leverage?**
The risk engine (`evaluate()` in `src/risk.ts`) is plain code, not a prompt. It clamps leverage to the lower of your `maxLeverage` and the exchange's live cap, clamps margin to `marginPerTradeUsd`, caps open positions, allows only listed markets, and stops trading once the day's loss reaches `maxDailyLossUsd`. Every clamp and refusal is journaled.

**How do I check that a journal has not been edited?**
Run `perpad verify <journal.jsonl>`. Each entry carries the SHA-256 hash of the previous one, so the command prints `ok` with the entry count, or `TAMPERED` with the sequence number where the chain first breaks, and exits non-zero.

**Which models does it support?**
Any Claude model with tool use. The default is `claude-sonnet-5-5`; set `model` in the agent config to change it.

**Why only BTC and ETH?**
That is the example config's allow-list, not a limit of the engine. Any Hyperliquid perp can be listed in `limits.markets`; its leverage cap is read live from the exchange.

**Can I use perpad from Claude Desktop, Claude Code or Cursor?**
Yes, through the MCP server above. It is read-only: it lists live markets, dry-runs an order through the risk engine and audits a journal, and it never holds a key or places an order. The repo is also a Claude Code plugin marketplace (`/plugin marketplace add nirholas/perpad`).

**Does it make money?**
No claim is made. Leveraged trading is zero-sum before fees and most traders lose. Paper-trade first.

## Status and roadmap

v0.1 ships the trading core, journal, paper and live venues, MCP server and fee math, covered by 21 tests including a live Hyperliquid read. The Solana leg (claim pump.fun creator fees, swap, bridge, deposit to Hyperliquid), coin launch flow, buybacks and journal anchoring are on the [roadmap](https://nirholas.github.io/perpad/roadmap.html). They are not shipped and nothing here pretends otherwise.

## Security and risk

Leveraged perps can lose all margin quickly. This is software, not financial advice, and makes no profit claims. Read the [security model](https://nirholas.github.io/perpad/security.html) and [SECURITY.md](SECURITY.md). Independent project, not affiliated with Hyperliquid, pump.fun or Anthropic.

## Contributing

PRs welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Questions and ideas go to [Discussions](https://github.com/nirholas/perpad/discussions).

## Development

```bash
npm test            # 21 tests, includes a live read-only Hyperliquid call
npm run typecheck
npm run site:build  # regenerates docs/ (GitHub Pages)
```

MIT © nirholas

<!-- three.ws:growth -->
## Support the project

If perpad saves you time, **[star it on GitHub](https://github.com/nirholas/perpad)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=perpad%3A%20autonomous%20AI%20perp-trading%20agents%20on%20Hyperliquid%20with%20hard%20risk%20limits%20enforced%20in%20code&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fperpad) · [Share on Bluesky](https://bsky.app/intent/compose?text=perpad%3A%20autonomous%20AI%20perp-trading%20agents%20on%20Hyperliquid%20with%20hard%20risk%20limits%20enforced%20in%20code%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fperpad) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fperpad) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fperpad&t=perpad%3A%20autonomous%20AI%20perp-trading%20agents%20on%20Hyperliquid%20with%20hard%20risk%20limits%20enforced%20in%20code) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fperpad&title=perpad%3A%20autonomous%20AI%20perp-trading%20agents%20on%20Hyperliquid%20with%20hard%20risk%20limits%20enforced%20in%20code)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/perpad` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/perpad/issues) or [start a discussion](https://github.com/nirholas/perpad/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/perpad)](https://github.com/nirholas/perpad/graphs/contributors)

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/perpad&type=Date)](https://www.star-history.com/#nirholas/perpad&Date)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
