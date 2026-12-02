# ToolVouch for Claude Code

Verified paid APIs for AI agents, inside Claude Code.

[ToolVouch](https://toolvouch.tbyuh88.workers.dev) checks 10,000+ x402 paid APIs every 6 hours.
It also buys real calls to grade the top tools. This plugin gives Claude two abilities:

- **Find a working tool for any task, free.** Uses the `find_tools` MCP tool, which ranks tools
  by live uptime, paid-quality pass rate and real demand.
- **Get the data in one paid call.** Uses `npx toolvouch route`. ToolVouch picks a verified
  API, pays it, checks the answer and fails over if the answer is bad. You pay the provider's
  price + 30%, and only on success.

## Install

```
/plugin marketplace add TBTha-maker/toolvouch
/plugin install toolvouch@toolvouch
```

Paid routing needs a wallet with USDC on Base, set in your environment (never paste a key into
chat):

```bash
export TOOLVOUCH_PRIVATE_KEY=0x...
export TOOLVOUCH_MAX_PER_CALL=0.05   # optional, default 0.05
export TOOLVOUCH_MAX_PER_DAY=1       # optional, default 1
```

## Other agents
- **OpenClaw / Bankr Skills:** `install the toolvouch skill from https://github.com/TBTha-maker/toolvouch/tree/main/openclaw/toolvouch`
- **ElizaOS:** `import { toolvouchPlugin } from "toolvouch/elizaos"` (in `toolvouch` 0.2.0+)

## Also available
- npm: `npm install toolvouch`, or the CLI: `npx toolvouch find "web search"`
- Python: `pip install toolvouch`
- MCP (any client): `https://toolvouch.tbyuh88.workers.dev/mcp`
- TokenVouch, honeypot and rug checks for Base tokens: https://tokenvouch.tbyuh88.workers.dev
- Setup for every framework: https://toolvouch.tbyuh88.workers.dev/developers

MIT licensed.
