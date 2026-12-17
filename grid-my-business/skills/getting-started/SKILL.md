---
name: getting-started
description: 'Connects the user to Grid My Business, explains the sign-in, picks the workspace and business, and shows what the plugin can do with example prompts for every skill. Use when the user says get started, how do I connect Grid My Business, sign in to Grid My Business, what can you do with my Google Business Profile, which businesses do I have, which workspace am I in, show me the menu, or when no Grid My Business tools seem to be connected.'
---

# Get started with Grid My Business

## Overview

This skill gets the user connected, confirms which workspace and business to work on, and shows a menu of what the plugin can do. The Grid My Business server is read-only: it reads data and never posts, replies, edits or starts scans.

## Before you start

1. Check whether tools of the Grid My Business MCP server are available (for example `list_workspaces`). If none are, go to "Sign in" below and stop there.
2. Reuse any workspaceId or profileId already known in the conversation.

## Workflow

1. Call `list_workspaces`. Read `workspaces[].name`, `role`, `default` and `total`.
   - One workspace: use it and say its name.
   - Several: ask which one, and mark the `default` one as the suggested choice.
2. Call `list_business_profiles` with the chosen workspace as `workspaceId` (use `pageLimit` 50). Read `profiles[].name`, `address`, `rating`, `totalReviews`, `gmbScore`, `avgPosition`, `active` and `total`.
   - If `total` is above 50, ask for a business name and call again with `searchTerm`.
3. Match the business the user named by name. If several profiles match (same name, different address), ask which address. If none match, show the closest names.
4. Summarise the chosen business in one line: name, address, `rating` with `totalReviews`, `gmbScore`, and `avgPosition` (last 30 days, 1 to 21, lower is better; empty means no monitored keywords yet).
5. Recommend one skill from the menu below that fits the user's goal. If the goal is unclear, recommend `local-seo-health-check` first: it is the fastest full picture. If the user named no business, skip steps 3 and 4, show the table and menu, and say in one sentence to start with `local-seo-health-check`.

## Sign in

When no Grid My Business tools exist, tell the user:

1. Add the Grid My Business connector (MCP server) from the plugin, or enable it in the host's connector list.
2. On first use the host opens the Grid My Business sign-in and consent page (app.gridmybusiness.com, path `/mcp/authorize`).
3. Sign in with the same account used in Grid My Business, then choose Allow. The access is read-only.
4. Come back and repeat the request. Never ask for a password, token or API key in chat.
5. If the page says the client is already linked to another account, sign out of Grid My Business in the browser, then retry with the right account.

## What this plugin can do

| Skill                       | What it gives you                                       | Example prompt                                                             |
| --------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------- |
| `local-seo-health-check`    | Full audit with a scorecard and a 30-day plan           | "Run a local SEO health check for Acme Plumbing."                          |
| `what-changed`              | What moved since last time, and what to do next         | "What changed for Acme Plumbing since last time?"                          |
| `portfolio-triage`          | Which businesses need attention first                   | "Which of my businesses need attention this week?"                         |
| `rank-grid-report`          | Keyword rankings, trend, and a geo-grid of pins         | "Show the rank grid for 'emergency plumber' for Acme Plumbing."            |
| `keyword-opportunities`     | Keywords close to the Local 3-Pack, untracked searches  | "Which keywords is Acme Plumbing close to the Local 3-Pack for?"           |
| `ranking-forecast`          | Likely rank in 30, 60 and 90 days, with the sums        | "Forecast my rankings for Acme Plumbing."                                  |
| `competitor-analysis`       | Who beats you and where                                 | "Which competitors beat Acme Plumbing and why?"                            |
| `review-insights`           | Review themes, pain points, reply drafts                | "What do customers complain about in Acme Plumbing reviews?"               |
| `review-goal-calculator`    | Reviews needed for a rating or to catch a competitor    | "How many 5-star reviews does Acme Plumbing need to reach 4.8?"            |
| `performance-report`        | Calls, direction requests, website clicks, search terms | "How did Acme Plumbing perform last month compared with the month before?" |
| `lead-gen-widget-follow-up` | Leads from the Lead Gen Widget and outreach drafts      | "List new leads from my Lead Gen Widget this week."                        |

The `local-seo-health-check` skill also reads the live Google profile data (hours, categories, attributes) of Google-connected businesses with `get_business_information`.

What Google Business Profile alone cannot show: your rank on a grid of pins around the business, competitors per pin, citation status, AI review analysis, and period trends.

## Present the results

Prefer a visual when the host can render one: an interactive artifact, inline widget or canvas, or chart tool if available; otherwise a Mermaid or markdown table fallback. In a plain terminal use a compact table. Never rely on the visual alone: state the key numbers in text too. Here: show workspaces and businesses as a table (name, address, rating, reviews, avg position), then the menu above.

## Suggest next prompts

End every answer with a section titled "Next, you could ask" and 2 or 3 one-line prompts that use the real business name, for example:

- "Run a local SEO health check for <business name>."
- "Show the rank grid for my top keyword for <business name>."
- "Compare <business name> with its top competitors."

## When something fails

| Message or symptom                                                 | What to do                                                                                                                |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| No Grid My Business tools available                                | Follow "Sign in" above.                                                                                                   |
| `Access denied: you are not a member of workspace <id>.`           | Call `list_workspaces` again and pick a listed workspace.                                                                 |
| `Access denied: profile <id> not found or you do not have access.` | Call `list_business_profiles` again and pick a listed business.                                                           |
| HTTP 429 or "Too many requests"                                    | Wait a minute and ask for less. Limits: Free 30 calls per minute and 500 per day; paid 120 per minute and 10,000 per day. |
| `profiles` is empty                                                | The workspace has no businesses yet. Point the user to https://app.gridmybusiness.com to add one.                         |

## Rules

- Read-only server: it cannot post, reply, edit or start scans. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com for those actions.
- Never invent numbers. State the date range or scan date of every number.
- Keep tool calls low because of rate limits.
- Do not show internal ids unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point", except in the label "Local 3-Pack Presence: N / M points". Say "Local 3-Pack" and "Lead Gen Widget".
- Grounding: every count you state ("N of M pins", "N reviews") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Do not say a target closes a gap unless the numbers prove it (gap divided by monthly target = months).
- Use place names, business names and directory names only when they appear in a tool result.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, analysis date, profile `updatedAt`). Do not label data with today's date.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
