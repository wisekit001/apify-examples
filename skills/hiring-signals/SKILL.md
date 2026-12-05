---
name: hiring-signals
description: Find companies that are hiring for a role right now, straight from their own career boards (Greenhouse, Lever, Ashby, Workable, Teamtailor, Personio). Use when asked "which companies are hiring X", "find open Y jobs at startups", "who just opened sales roles", or to watch a list of companies for new and closed jobs.
---

# Hiring signals from company career boards

Uses the Apify Actor `wisekit/ats-job-feed` through the Apify MCP server.

## Connect (once)
Add the MCP server `https://mcp.apify.com/?tools=wisekit/ats-job-feed` (Claude Code: `claude mcp add --transport http apify "https://mcp.apify.com/?tools=wisekit/ats-job-feed"`). The user signs in to Apify. Runs are billed to their Apify account: $0.001 per job row plus $0.002 per board read. Boards that can't be read are free. Free-plan accounts get a smaller preview per run.

## Search by keyword (no company list)
Call the tool `wisekit--ats-job-feed` with:
```json
{"searchDirectory": true, "keywords": ["account executive"], "countries": ["US"], "postedWithinDays": 7, "maxBoards": 200, "maxJobs": 200}
```
Each run reads up to `maxBoards` boards from a directory of 15,000+ public boards, starting where the last run stopped, so repeat runs cover new boards.

## Watch named companies
```json
{"companies": ["greenhouse:yourcompany", "https://jobs.lever.co/othercompany"], "monitorName": "my-watchlist", "onlyChanges": true}
```
The first run saves a baseline. Later runs return only new and closed jobs.

## Turn rows into an answer
Group the rows by `companyName`. Report, for each company, how many matching roles there are, a few titles, locations and `remote`, and the newest `postedAt`. Link `jobUrl`. Give pay ranges only when `salaryText` is present, and never invent them.

## Limits
These are public job-board feeds only. Workday is not searched. Job descriptions are as published, with emails and phone numbers removed.
