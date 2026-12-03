---
name: local-seo-health-check
description: 'Runs a full local SEO health check on one Google Business Profile using Grid My Business data: profile completeness, keyword rankings on a geo-grid, 30-day performance, review themes, citations and competitors. Returns a six-area scorecard and a prioritised 30-day plan. Use when the user says run a health check, audit my Google Business Profile, local SEO audit, how is my business doing on Google Maps, why am I not ranking locally, what should I fix first, or check up on this business.'
---

# Local SEO health check

## Overview

One audit across six areas (Profile, Rankings, Performance, Reviews, Citations, Competition). Each area gets a rating of Good, Needs work or Critical from a fixed rule, then the answer ends with a prioritised 30-day plan. Uses tools of the Grid My Business MCP server and about 14 tool calls.

## Before you start

1. Reuse the workspaceId and profileId already known in the conversation.
2. Otherwise call `list_workspaces`; if there is more than one workspace, ask which. Then call `list_business_profiles` and match the business by name. If several match, ask which address.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in (the host opens the sign-in and consent page), or use `getting-started`.
4. Dates: let `END` be today minus 5 days (Google data lags 3 to 5 days) and `START` be `END` minus 29 days, so the window is 30 days.

## Workflow

Chain the steps; do not stop after one call. If a step fails, note the area as "Not rated" and continue.

1. `get_business_profile` (profileId). Read `description`, `phone`, `website`, `rating`, `totalReviews`, `gmbScore`, `avgPosition.last30Days`, `avgPosition.monitoredKeywords`, `active`.
2. `get_profile_analysis`. If `analysis` is null, skip. Otherwise read `actions[]` where `dismissed` is false, and `generatedAt`.
3. `list_keywords` with `showMonitoringOnly` true, `pageLimit` 20, `sortBy` `lastScanned`. Read `keyword`, `avgPosition`, `lastScanned`, `lastScannedDate`, `gridSize`, `distance`, `distanceUnit`, `keywordId`. If `keywords` is empty, the business has no monitored keywords: call `list_keywords` once more with `showMonitoringOnly` false, rate Rankings from those keywords, and say in the evidence that no keyword is on a scan schedule. Rankings is "Not rated" only when that second list is empty too. In the keyword tools `distanceUnit` is a number: 0 means km and 1 means miles.
4. Pick one keyword: the one the user named, else the first keyword by `lastScanned` that has a non-null `lastScannedDate`. Call `get_keyword_grid` with `profileId`, `keywordId` and `date` = that keyword's `lastScannedDate`. Do not convert `lastScanned` yourself. Read `summary.completed`, `summary.totalPins`, `summary.rankedPins`, `summary.top3Pins`, `summary.local3PackScannedPins`, `summary.local3PackPins`, `summary.averageRank`, and each pin's `row`, `col`, `rank`, `local3PackPosition`. Show `summary.averageRank` as "Average Position". Show "Local 3-Pack Presence: N / M points" with N = `summary.local3PackPins` and M = `summary.local3PackScannedPins` when `summary.local3PackScannedPins` is above 0; otherwise N = `summary.top3Pins` and M = `summary.totalPins`, with the note "Rank 1 to 3". Write the position at a pin as "Position: #3", or "20+" when `rank` is null and `summary.completed` is true, and name a pin "Coordinate N" with N = row x `gridSize` + col + 1 (row and col are zero-indexed) when `row` and `col` exist. For one pin with `local3PackPosition` write "Position: #3 · Local 3-Pack: #2", or "Local 3-Pack: -" when it is null; leave the Local 3-Pack part out when the field is absent. If `summary.completed` is false, the scan is incomplete: say so and do not treat null ranks as "20+". Keep both colons, for example "Coordinate 5: Position: #3 · Local 3-Pack: #2". Otherwise list the weakest pins (`rank` null) by position: row 0 is north, col 0 is west.
5. `get_keyword_detail` for the same `keywordId` and `date`, no `coordinate`. Read `topPerformers[]`, shown as "Top Performers" (`name`, `averageRank`, `appearances`, `rating`, `reviewCount`); drop the entry whose name matches the business, because it is the user's own listing and `insights.gapAnalysis`, `insights.competitiveStrengths`, `insights.actionItems`.
6. `get_performance_metrics` with `START`, `END`. Read `syncWarning`, and from `summary`: `CALL_CLICKS`, `WEBSITE_CLICKS`, `BUSINESS_DIRECTION_REQUESTS` (each `currentSum`, `previousSum`, `trend.direction`), plus the business impressions keys. Leave `granularity` on `auto`. Search-term counts in step 7 cover the whole calendar months the range touches, so label them with those months.
7. `get_performance_search_keywords` with the same dates (Google-connected profiles only). Read the top 5 `keywords[]` by `impressions`. Treat small numbers as "at least N". Skip when `source` is `manual` in step 1, or when step 6 returned a `syncWarning` with code `INVALID_INPUT` or `GOOGLE_ACCOUNT_NOT_CONNECTED` (profile not Google-connected).
8. `get_reviews_analysis`. If `analysis` is null, skip. Otherwise read `analysis.sentiment`, `topics`, `strengths`, `painPoints`, `aspects`.
9. `list_citations` with `pageLimit` 50 and no `status`. Count `citations[].status`: active, todo, lost, not_found, processing, ignored. Note `total`. If `total` is above 50, call `list_citations` again for each of `todo`, `lost` and `not_found` with `pageLimit` 1 and use each `total`; derive `active` from the first page only if needed, and compute percents from `total`.
10. `list_competitors` (monitored only, default). Read `name`, `rating`, `totalReviews`, `avgPosition.last30Days`, `recentChanges`. Use only competitors with a non-null `avgPosition.last30Days` for both medians (reviews and position), because a tracked business with no rank data does not compete for these keywords. Name the ones you left out. If no competitor has rank data, mark Competition "Not rated" and rate Reviews from `rating` alone.
11. `get_business_information` with `includeAttributes` true (Google-connected profiles only). Skip when `source` is `manual` in step 1. Read the live Google data for the Profile area: `description`, `primaryPhone`, `website`, `primaryCategory`, `additionalCategories[]`, `regularHours[]` (empty means no opening hours are set), `specialHours[]`, `openInfo.status` and `attributes[]`. A value of null or an empty list means Google has nothing set. If this step fails, rate Profile from step 1 only.
12. Score each area with the table below, then compare, diagnose, recommend (next section).

## Scorecard rules

Rate every area with these rules only. Show the rule that decided the rating next to it.

| Area        | Good                                                                                                  | Needs work                                                  | Critical                              |
| ----------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------- |
| Profile     | All seven checks pass (see notes) and no open `actions`                                               | One or two checks fail, or open `actions` exist             | Three or more checks fail             |
| Rankings    | Mean of monitored keywords' `avgPosition` is 5 or lower                                               | Above 5 up to 12                                            | Above 12                              |
| Performance | Sum of `CALL_CLICKS`, `WEBSITE_CLICKS`, `BUSINESS_DIRECTION_REQUESTS` is level or up vs `previousSum` | Down more than 0 up to 20 percent                           | Down more than 20 percent             |
| Reviews     | `rating` 4.5 or higher and `totalReviews` at least the median of competitors                          | `rating` 4.0 to 4.4, or reviews below the competitor median | `rating` below 4.0                    |
| Citations   | At least 5 citations tracked, and at most 10 percent of them are todo, lost or not_found              | 11 to 40 percent, or fewer than 5 citations tracked         | More than 40 percent, or none tracked |
| Competition | Your `avgPosition.last30Days` is at or better than the median competitor                              | Behind the median by 3 positions or fewer                   | Behind by more than 3                 |

Notes on the rules:

- If `openInfo.status` is present and not OPEN, say so in the Profile evidence and rate Profile Critical.
- Profile checks (from step 11): description present, phone present (`primaryPhone`), `website` present, `primaryCategory` present, at least one `additionalCategories` entry, `regularHours` not empty, `attributes` not empty. Without step 11 data, use the three fields from step 1 (`description`, `phone`, `website`): Good if all present and no open `actions`, Needs work if one is missing or open `actions` exist, Critical if two or more are missing. Name every failed check in the evidence. `specialHours` empty is not a failure: mention it as a tip for holiday hours.

- Compute the Performance percent yourself: (current sum minus previous sum) divided by previous sum. If the previous sum is 0, mark Performance "Not rated" (no baseline). If `syncWarning` is not null or any `trend.direction` is `unavailable`, mark Performance "Not rated", quote `syncWarning.message`, and say unavailable is not zero growth.
- `avgPosition` counts a pin outside the top 20 as 21, so 1 to 21, lower is better.
- Reviews with no analysis are rated from `rating` and `totalReviews` only.
- Overall: Critical if any area is Critical; Needs work if two or more are Needs work; otherwise Good. Skip "Not rated" areas.

## Present the results

Prefer a visual when the host can render one: an interactive artifact, inline widget or canvas, or chart tool if available; otherwise a Mermaid or markdown table fallback. In a plain terminal use a compact table and an emoji or ASCII grid. Never rely on the visual alone: state the key numbers in text too.

- Scorecard: one row per area (rating, deciding number, rule).
- Keyword grid: an N x N heatmap from `pins` (N = `gridSize`), with a map if the host supports it. Colours: rank 1-3 green, 4-10 yellow or amber, 11-20 orange or red, null shown as "20+" in dark red or grey.
- Performance: a bar chart of current vs previous sums for calls, website clicks and direction requests.
- Competition: a bar chart of `avgPosition.last30Days` for you and each competitor.
- Citations: a bar or stacked bar of counts per status.

Layout: 1. Overall verdict in two lines. 2. Scorecard. 3. One short block per area (evidence, then diagnosis). 4. Prioritised 30-day plan. 5. Next prompts. Say the date range and the scan date used.

Prioritise the plan: Critical areas first, then the cheapest fix with the largest effect. Plan format: Week 1, Week 2, Weeks 3-4, each with 2 or 3 concrete actions tied to evidence (for example a named weak pin direction, a named citation directory, a named review pain point, an open `actions` item). Actions are for the owner to do in Google Business Profile or Grid My Business; you can only read data here.

Worked example (example values only, not real data):

```
Overall: Critical (Acme Plumbing, performance window 2026-10-24 to 2026-11-22, grid scan 2026-11-25)

| Area | Rating | Evidence | Rule |
| Profile | Needs work | Website missing, no attributes | 2 of 7 checks fail |
| Rankings | Needs work | Mean Average Position 8.4 | 5 to 12 |
| Performance | Good | Actions 412 vs 380 (+8%) | level or up |
| Reviews | Critical | Rating 3.8 | below 4.0 |
| Citations | Needs work | 9 of 30 not active (30%) | 11 to 40% |
| Competition | Good | You 8.1, median 9.5 | at or better than median |

30-day plan
Week 1: add the website link; reply to reviews about the "late arrival" pain point (drafts only).
Week 2: fix the 5 lost citations; request reviews from recent customers.
Weeks 3-4: target the weak south-west pins (position 20+) with service-area content.
```

## Suggest next prompts

End every answer with a section titled "Next, you could ask" and 2 or 3 one-line prompts using real names, for example:

- "Show the full rank grid for <keyword> for <business>." (`rank-grid-report`)
- "Compare <business> with <top competitor> pin by pin." (`competitor-analysis`)
- "Which citations should <business> fix first?"

## When something fails

| Message or symptom                                                                                                                                 | What to do                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `Access denied: profile <id> not found or you do not have access.`                                                                                 | Re-run `list_business_profiles` and pick a listed business.                                                             |
| `Access denied: you are not a member of workspace <id>.`                                                                                           | Re-run `list_workspaces`.                                                                                               |
| HTTP 429 "Too many requests"                                                                                                                       | Wait a minute, then continue with the remaining steps.                                                                  |
| `syncWarning` code `INVALID_INPUT` or `GOOGLE_ACCOUNT_NOT_CONNECTED`, or `source` is `manual`                                                      | Mark Performance "Not rated", skip search terms, and tell the user to connect Google in https://app.gridmybusiness.com. |
| `This business profile is not connected to Google, so performance data is unavailable...`                                                          | Mark Performance "Not rated", skip search terms, and tell the user to connect Google in https://app.gridmybusiness.com. |
| `Google is not responding right now. Try again in a minute.` from a performance tool                                                               | Wait a minute and retry once; else mark Performance "Not rated" and say Google was unavailable.                         |
| `get_business_information` returns an error (not connected, Google not responding, access refused, location not found, connection no longer valid) | Rate Profile from step 1 only, show the error text, and say the live Google check was skipped.                          |
| `Profile does not have a Google place_id; coordinate ranking is unavailable.`                                                                      | Rate Rankings from `avgPosition` only and skip the grid and keyword detail.                                             |
| `No scan found for keyword on <date>.`                                                                                                             | Retry once with a date from `get_keyword_ranking_history` for that keyword; else mark Rankings from `avgPosition` only. |
| `Keyword <id> not found for this profile.`                                                                                                         | Call `list_keywords` again and use a listed id.                                                                         |
| `analysis` is null with a message                                                                                                                  | Say the analysis is not generated yet; skip that part, never invent themes.                                             |
| `syncWarning` is not null                                                                                                                          | Show its `message`; numbers may be stale or zero.                                                                       |

## Rules

- Read-only server: it cannot post, reply, edit or start scans. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com.
- Never invent numbers. Say the date range and scan date of every number.
- 21 or "20+" means not found in the top 20.
- Stay near 14 tool calls; do not loop over more than 5 keywords without asking.
- Do not show internal ids unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point", except in "Local 3-Pack Presence: N / M points". Say "Local 3-Pack".
- Review reply text is a draft for the user to post themselves.
- Grounding: every count you state ("N of M pins", "N reviews") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Do not say a target closes a gap unless the numbers prove it (gap divided by monthly target = months).
- Use place names, business names and directory names only when they appear in a tool result.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, analysis date, profile `updatedAt`). Do not label data with today's date.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
