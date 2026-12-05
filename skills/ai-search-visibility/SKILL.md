---
name: ai-search-visibility
description: Check whether ChatGPT, Perplexity, Gemini, Claude and Google AI Overviews mention, recommend and cite a brand for buyer questions, against competitors. Use for "does ChatGPT recommend us", GEO/AEO audits, AI share of voice, or tracking AI answers over time.
---

# AI search visibility for a brand

Uses `wisekit/ai-search-visibility-tracker` through the Apify MCP server.

## Connect (once)
`https://mcp.apify.com/?tools=wisekit/ai-search-visibility-tracker` (Claude Code: `claude mcp add --transport http apify "<that URL>"`). The user signs in to Apify. Each answer checked is billed: Perplexity $0.02, ChatGPT $0.05, Claude $0.10, Gemini $0.11, Google AI Overview $0.015 (questions with no overview are free); the optional sentiment verdict is $0.005. Failed checks are free. Set `maxBudgetUsd` to cap a run.

## Run
Call `wisekit--ai-search-visibility-tracker` with:
```json
{"brandName": "Acme", "brandDomain": "acme.com", "competitors": ["Rival | rival.com"], "prompts": ["What is the best CRM for a small agency?"], "engines": ["chatgpt", "perplexity", "google-aio"], "brandSentiment": true, "maxBudgetUsd": 1}
```
Give the same `monitorName` on later runs to see change since the last run.

## Turn rows into an answer
For each engine, report whether the brand was mentioned, its rank in the answer, whether its site was cited, and which competitors came up. Quote short parts of the answer as evidence. Remember that one run is a sample: AI answers vary, so suggest `repeats` or a weekly schedule before drawing firm conclusions.

## Limits
ChatGPT, Gemini, Claude and Perplexity are read through their official APIs, not the consumer chat apps, so answers can differ from what a signed-in user sees.
