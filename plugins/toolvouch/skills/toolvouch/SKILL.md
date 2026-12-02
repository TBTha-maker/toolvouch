---
name: toolvouch
description: Get live data from paid web APIs (web search, weather, scraping a page to markdown, token or stock prices, news, company enrichment and other lookups) through ToolVouch, which only uses APIs verified to work. Use whenever a task needs fresh external data that you cannot get from files or built-in tools, or when the user asks which paid API or x402 tool to use for something.
---

# ToolVouch

ToolVouch keeps a live reliability index of paid AI-agent APIs (x402). It checks every endpoint
with paying customers every 6 hours, and buys real calls from the top ones to grade their answers.

## Finding a tool (free)

Use the `find_tools` MCP tool from the `toolvouch` server. Describe the task in plain words, for
example "web search", "weather forecast", "scrape url markdown" or "token price". Results are ranked
by live uptime, paid-quality pass rate and real demand, with price and exact call instructions.

`tool_report` gives the track record for one endpoint URL. Use it before relying on a tool someone
else suggested.

## Getting the data (paid, only when the user has set up a wallet)

Run the CLI. It picks the best verified tool, pays it, checks the answer, and fails over to the
next tool if the answer is empty or broken. It charges the provider's price + 30%, and only on
success:

```bash
npx -y toolvouch route "<kind of tool>" "<input>"
# e.g. npx -y toolvouch route "web search" "x402 adoption 2026"
#      npx -y toolvouch route "weather forecast" "Chicago"
```

This needs `TOOLVOUCH_PRIVATE_KEY` in the environment: a wallet holding USDC on Base that the
user controls. Caps default to $0.05 per call and $1 per day, and can be changed with
`TOOLVOUCH_MAX_PER_CALL` and `TOOLVOUCH_MAX_PER_DAY`.

Rules:
- Never ask the user to paste a private key into the chat. If `TOOLVOUCH_PRIVATE_KEY` is not set,
  tell them to set it in their shell or environment, or fall back to `find_tools` and explain
  which tool they could call.
- Before a paid call, say what you are about to fetch and the expected price, which you can
  check with `find_tools`. Batch your questions instead of making many small paid calls.
- Report what came back, which provider answered (`provider.service`), and `charged_usd`.
- If the CLI reports a spending limit, stop and tell the user. Do not raise limits on your own.
