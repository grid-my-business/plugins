---
name: competitor-analysis
description: 'Compares a Google Business Profile with its tracked local competitors and with the businesses that actually win its keywords on the map. It combines the competitor list (rating, reviews, average position, recent changes), the top performers of a keyword scan, and the own profile, then lists the gaps and a plan to close them. Use when someone asks who my competitors are, how do I compare with competitors, why does a competitor outrank me, who is winning my keyword, what are my competitors doing, or what changed for my competitors recently.'
---

# Competitor analysis

## Overview

This skill finds the businesses that take your customers in Google Maps, compares them with your profile on rating, reviews, and rank, and turns the gaps into actions. It uses tools of the Grid My Business MCP server. The tracked competitor list and the scan top performers are different sets, so the skill reads both.

## Before you start

1. If the conversation already has a workspaceId and profileId, reuse them.
2. Otherwise call `list_workspaces`. If there is more than one workspace, ask which one. Then call `list_business_profiles` with that `workspaceId` and match the business by name (use `searchTerm`). If several profiles match, ask which one.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in, then stop.

## Workflow

1. Call `get_business_profile` with `profileId`. Read `name`, `rating`, `totalReviews`, `gmbScore`, `avgPosition.last30Days`, and `avgPosition.monitoredKeywords`. This is the baseline for every comparison.
2. Call `list_competitors` with `profileId` and `sortBy` set to `avgPosition` and `sortDir` set to `asc` (lower is better; rivals without rank data come last). Read `name`, `rating`, `totalReviews`, `avgPosition.last30Days`, `avgPosition.monitoredKeywords`, `isActive`, and `recentChanges` (`date`, `changes`). By default only monitored competitors are listed (`showMonitoringOnly` is true). If `total` is 0, set `showMonitoringOnly` to false and call again. If it is still 0, say no competitors are tracked yet and use step 3 and 4 only.
   - Take the top 5 by average position. Page with `pageIndex` only if the user asks for more.
3. Call `list_keywords` with `profileId` and `sortBy` set to `lastScanned`. Pick the keyword the user named (use `searchTerm`), or the monitored keyword with the newest `lastScanned`. Read the `monitored` flag of each row; do not make a second call to find monitored keywords. If no keyword is monitored, take the newest `lastScanned` and say so. Read `keywordId`, `keyword`, `avgPosition`, `lastScanned`, `gridSize`, `distance`, `distanceUnit`. One keyword text can have several `keywordId` values (one per grid configuration). If so, ask which configuration to use, or default to the newest `lastScanned`. Name the grid size and distance you used in the answer. In the keyword tools `distanceUnit` is a number: 0 means km and 1 means miles.
4. Call `get_keyword_detail` with `profileId`, `keywordId`, `date` set to that keyword's `lastScannedDate`, and `limit` 10. Read `scan` (`keyword`, `scanDate`, `gridSize`), `topPerformers` (`name`, `averageRank`, `appearances`, `rating`, `reviewCount`), and `insights` (`gapAnalysis`, `competitiveStrengths`, `actionItems` with `label`, `description`, `impact`).
   - `averageRank` is the mean over all pins where a missing pin counts as 21. `appearances` is the number of pins where the business is in the top 20, out of `scope.totalCoordinates`.
   - Find the business itself in `topPerformers` by `name`. If it is not there, say it is outside the top performers of this keyword.
5. Cross-check the two lists. Match names between `list_competitors` and `topPerformers`:
   - In both lists: a tracked rival that really wins. Priority one.
   - In `topPerformers` only: an untracked rival. Tell the user to consider adding it at https://app.gridmybusiness.com, because you can only read data here.
   - In `list_competitors` only: tracked, but not winning this keyword. Lower priority, or they win other keywords.
6. Optional, only when the user asks where a rival wins: call `get_keyword_grid` with `profileId`, `keywordId`, `date`, and `competitorsPerPin` 3. Read for each pin `row`, `col`, `rank`, and `competitors` (`rank`, `name`, `rating`, `reviewCount`). Count the pins where each named rival has rank 1, and name the zone (row 0 is north, col 0 is west). For the full map use the rank-grid-report skill.
7. Compare, diagnose, recommend. Build one table with the business and the top 5 rivals: `rating`, `totalReviews` (reviewCount), Average Position from `topPerformers` with `appearances` (a dash for a rival not in `topPerformers`), and the 30-day average from `list_competitors` in its own column. Never mix the two averages in one column. For each gap choose a concrete action:
   - Fewer reviews than the leaders: give the review gap as a number (for example "310 versus 96, a gap of 214") and a monthly target, then months = gap divided by target (214 / 15 = about 14 months). If the target does not close the gap in a sensible time, say it only narrows it.
   - When the scan and profile review counts differ, show the profile value and note the scan value in brackets.
   - Lower rating: point to the review themes (the review-insights skill) and the fixes for them.
   - Rival moved up or changed recently: read `recentChanges` and say what and when. A value shown as `{ changed: true }` changed but is too long to list; say only that it changed. Do not guess the cause when `changes` has no clear fields.
   - Rival wins one zone only: a service-area page and local posts for that zone.
   - Use `insights.gapAnalysis` and `insights.actionItems` as extra items and say they come from the scan analysis.
     End with the 3 highest-impact actions in priority order.

## Present the results

Prefer a visual when the host can render one: an interactive artifact, inline widget/canvas, or chart tool if available; otherwise a Mermaid/markdown table fallback. In a plain terminal use a compact table and an emoji/ASCII grid. Never rely on the visual alone: state the key numbers in text too.

Use these charts:

- Comparison: a grouped bar chart of `rating` and `totalReviews` for the business and the top 5 rivals. Highlight the business bar.
- Rank: a horizontal bar chart of average position (lower is better, 21 means not found). Mark the business.
- Rating against reviews: a scatter plot of `totalReviews` (x) and `rating` (y), one dot per business, when there are at least 4 businesses.
- Text fallback: one markdown table with a one-line summary per rival.

### Answer layout (worked example)

Every value below is an EXAMPLE, not real data.

```
Competitor comparison for Example Plumbing (EXAMPLE VALUES)
Keyword: "plumber near me", scan date 2026-11-28. Average Position and pins come from that scan. 30-day avg comes from the profile data.

| Business           | Rating | Reviews | Average Position (scan) | Pins in top 20 | 30-day avg |
|--------------------|--------|---------|-------------------------|----------------|------------|
| Sample Drain Co    | 4.8    | 310     | 2.1                     | 25 of 25       | 2.4        |
| Demo Drain Experts | 4.6    | 180     | 4.9                     | 22 of 25       | 5.2        |
| Example Plumbing   | 4.5    | 96      | 6.4                     | 21 of 25       | 6.8        |
| Other Rival Co     | 4.4    | 120     | -                       | -              | 3.9        |

Gaps: 214 fewer reviews than Sample Drain Co, and 0.3 lower rating.
Recent change: Demo Drain Experts changed on 2026-11-20 (see recentChanges).
Not tracked but winning: Test Plumbing Ltd (average position 3.5). Add it in the app.

Actions
1. Ask every customer for a review, with a goal of 15 reviews a month for 3 months.
2. Reply to every review in 48 hours.
3. Add the keyword's service areas to the profile and website.

Next, you could ask
- "Show the rank grid for plumber near me"
- "Analyse my reviews for Example Plumbing"
- "Run a full local SEO health check for Example Plumbing"
```

## Suggest next prompts

End every answer with a section titled "Next, you could ask" with 2 or 3 one-line prompts that use the real business, keyword, and competitor names from the result. Lead into other skills of this plugin, for example:

- rank-grid-report: "Show the rank grid for [keyword] for [business]".
- review-insights: "What do customers say about [business] in reviews?".
- local-seo-health-check: "Run a full local SEO health check for [business]".

## When something fails

| Message or case                                                                                                         | What to do                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `Access denied: profile <id> not found or you do not have access. Use list_business_profiles to get valid profile IDs.` | Call `list_business_profiles` again and pick a valid profile.                                                    |
| `Access denied: you are not a member of workspace <id>. Use list_workspaces to get valid IDs.`                          | Call `list_workspaces` and use one of its ids.                                                                   |
| `list_competitors` returns `total` 0                                                                                    | Retry with `showMonitoringOnly` false. If still 0, say no competitors are tracked and rely on `topPerformers`.   |
| `Keyword \`<id>\` not found for this profile. Use \`list_keywords\` to see available keywords.`                         | Call `list_keywords` again and pick a current keyword.                                                           |
| `No scan found for keyword on \`<date>\`.`                                                                              | Use `lastScannedDate` from `list_keywords`. Dates are UTC days.                                                  |
| `Profile does not have a Google place_id; coordinate ranking is unavailable.`                                           | Skip the scan comparison. Compare ratings and reviews from `list_competitors` only.                              |
| `avgPosition.last30Days` null for a rival                                                                               | Say the rival has no rank data in the window. Do not use 0.                                                      |
| HTTP 429 (rate limit)                                                                                                   | Wait the time in Retry-After. Free plans allow 30 calls per minute and 500 per day. Skip the optional grid call. |

## Rules

- The server is read-only. It cannot add or remove competitors, post, reply, or start scans. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com.
- Never invent numbers. Give the scan date or the date range for every number, and say that competitor averages are for the last 30 days. Quote a scan date and do not state its age unless you calculate it from today's date.
- A position of 21 or "20+" means not found in the top 20. Lower rank is better.
- `topPerformers` come from one keyword scan. Do not call them "all competitors".
- Keep tool calls low. Use one keyword per answer unless the user asks for more, and never more than 5 keywords without asking.
- Do not show internal ids (`keywordId`, `placeId`, competitor `id`) unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point", except in the label "Local 3-Pack Presence: N / M points". Say "Local 3-Pack".
- Compare facts only. Do not make claims about a competitor that the data does not show. For a tracked competitor with no `avgPosition` that is not in `topPerformers`, say only that it has no average position in the last 30 days; do not guess its business type or why.
- Do not name a business type from a competitor name (for example "restaurant"), and do not say a competitor "does not compete". Do not tell the user to remove a tracked competitor.
- When `recentChanges` is empty, say "no recorded changes"; do not name a time window. When you count untracked rivals that rank above the business, count every one in `topPerformers`, or say "at least N".
- Do not invent a monthly review target. State a review gap as a number of reviews only, unless the user gave a pace.
- State Local 3-Pack results as "Local 3-Pack Presence: N / M points". When an analysis text from a tool says "points" for pins, reword it to "pins".
- Grounding: every count you state ("N of M pins", "N reviews") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Do not say a target closes a gap unless the numbers prove it (gap divided by monthly target = months).
- Use place names, business names and directory names only when they appear in a tool result.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, analysis date, profile `updatedAt`). Do not label data with today's date.
- Do not suggest buying, filtering or gating reviews; ask every customer, not only happy ones.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
