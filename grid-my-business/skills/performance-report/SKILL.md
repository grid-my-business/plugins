---
name: performance-report
description: 'Builds a Google Business Profile performance report for one business: impressions by surface (Maps vs Search, mobile vs desktop), customer actions (calls, website clicks, directions, bookings, conversations), the change against the previous period, and the search terms people used to find the business, including terms that bring impressions but are not tracked yet. Use when someone asks how their profile is performing, how many calls or website clicks they got, whether views are going up or down, what people search to find them, or asks for a monthly or quarterly performance report. Works only for Google-connected profiles.'
---

# Performance report

## Overview

Shows how a business performed on Google over a date range, compares it with the period before, and finds search terms the business gets seen for but does not track yet. Uses tools of the Grid My Business MCP server.

## Before you start

1. Reuse the workspaceId and profileId already known in this conversation.
2. Otherwise call `list_workspaces`. If there is more than one workspace, ask which one. Then call `list_business_profiles` with that workspaceId and match the business by name. If several profiles match, ask which one.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in, then stop.
4. Choose the date range. If the user gave one, use it. Otherwise use the last 3 full calendar months, ending on the last day of the last complete month (today is in the system context: if today is 2 December 2026, the range is 2026-09-01 to 2026-11-30). The range must be 365 days or less. If `endDate` is within 7 days of today, say that the current-period totals and the trend are provisional, because Google data is incomplete for about 7 days.

## Workflow

1. Call `get_performance_metrics` with `profileId`, `startDate`, `endDate`. A range up to 90 days gives daily buckets and a longer range (max 365 days) gives monthly buckets. For day-level detail on a long period, call it once per 90-day range and ask the user first.
2. Read `syncWarning` first. If it is not `null`, Google sync failed (for example access lost or location not verified). Say so with the `message`, warn that numbers may be stale or zero, and remember that trend direction `unavailable` is not zero growth. If every trend is `unavailable` and `syncWarning` is `null`, the previous period could not be synced: say the comparison is missing. Offer to continue with caution or stop.
3. Read `summary`. Each key (a metric name) has `currentSum`, `previousSum`, `trend` and `hasData`. The previous period is the same-length window directly before `startDate`, so the comparison is built in: no second call is needed. `trend.change` is an absolute difference, not a percentage. Work out the percentage yourself as (currentSum minus previousSum) divided by previousSum, and skip it when previousSum is 0 or `trend.direction` is `unavailable`.
4. Build the impressions view from four keys: `BUSINESS_IMPRESSIONS_MOBILE_MAPS`, `BUSINESS_IMPRESSIONS_MOBILE_SEARCH`, `BUSINESS_IMPRESSIONS_DESKTOP_MAPS`, `BUSINESS_IMPRESSIONS_DESKTOP_SEARCH`. Add them for the total. Add Maps (mobile plus desktop) and Search (mobile plus desktop) to show the surface split, and mobile against desktop to show the device split.
5. Build the actions view from `CALL_CLICKS`, `WEBSITE_CLICKS`, `BUSINESS_DIRECTION_REQUESTS`, `BUSINESS_BOOKINGS` and `BUSINESS_CONVERSATIONS`. Include `BUSINESS_FOOD_ORDERS` and `BUSINESS_FOOD_MENU_CLICKS` only if `hasData` is true. Do not use `TOTAL_ENGAGEMENT` as the action count: it includes impressions.
6. Read `history` for the trend line. Each entry has `timestamp`, `granularity` (`DAY` or `MONTH`), `totalEngagement` and `metrics`. Plot the impressions keys and the actions keys per `timestamp`. Ignore the last 3 to 5 days of a daily series, and treat the last monthly bucket as provisional when it ends within 7 days of today: Google data arrives late and is provisional for about 7 days, so zeros near today are lag, not a drop.
7. Call `get_performance_search_keywords` with `profileId`, `startDate`, `endDate`. Read `keywords` (each has `keyword` and `impressions`, sorted by impressions, up to about 100) and `total`, and check `syncWarning` again. The data is monthly: Google reports whole months, and a range inside one single month also includes the previous month, so say the counts can span two months. Low-volume terms carry Google's privacy threshold value, so a small number means "at least N", not an exact count.
8. Call `list_keywords` with `profileId` (use `pageLimit` 50, and a second page with `pageIndex` 1 only if `total` is larger than 50; if `total` is larger than 100 the join is partial, so say so). Read the `keyword` field of each tracked keyword.
9. Join the two lists. Compare in lower case and ignore plural and word-order differences when it is obvious they mean the same search. Mark each search term as tracked or not tracked. A broad term is not tracked when only a longer variant is tracked, and the reverse. The terms that are not tracked but have high impressions are the unique insight: Google Business Profile shows the search terms, but only Grid My Business can then show where the business ranks for them on a geo-grid.
10. Compare, diagnose, recommend. Decide from the numbers:
    - Impressions up, actions flat or down: the listing is seen but does not convert. Recommend checking the primary category, photos, hours, the website link and the call button, and reading reviews.
    - Impressions down: check `trend.since`, check the lag window, and check whether Maps or Search dropped. Recommend a rank check on the top search terms.
    - Mobile far above desktop: stress mobile call and directions actions.
    - Top untracked terms: recommend adding the top 3 to 5 as tracked keywords, with the term text, so rankings are measured from now on.
    - Tracked keywords that do not appear in the search terms: they may be too narrow or too competitive. Say it as a possibility, not a fact.

## Present the results

Prefer a visual when the host can render one: an interactive artifact, inline widget/canvas, or chart tool if available; otherwise a Mermaid/markdown table fallback. In a plain terminal use a compact table and an emoji/ASCII grid. Never rely on the visual alone: state the key numbers in text too.

Use these charts:

- Line chart of impressions over time from `history` (one line per surface, or one total line plus Maps and Search).
- Stacked bar or grouped bar for impressions by surface: Maps vs Search, mobile vs desktop.
- Bar chart comparing `currentSum` and `previousSum` for each action, with the percentage change as a label.
- Horizontal bar chart of the top 10 to 15 search terms by impressions, coloured by tracked and not tracked. With no chart tool, give a markdown table of the top 10 terms (one row per term, never merge two terms) and one text bar block.

Always state the date range, the previous-period range (same length, ending the day before `startDate`), and which numbers are provisional. A table of search terms must show "at least N" for small values.

### Worked example (example values only, not real data)

> **Example Cafe, 1 Sep to 30 Nov 2026 (previous period: 2 Jun to 31 Aug 2026)**
>
> | Measure                    | This period | Previous | Change   |
> | -------------------------- | ----------- | -------- | -------- |
> | Impressions (all surfaces) | 12,400      | 10,100   | up 23%   |
> | Calls                      | 180         | 210      | down 14% |
> | Website clicks             | 340         | 300      | up 13%   |
> | Direction requests         | 95          | 80       | up 19%   |
>
> Surfaces: Maps 61%, Search 39%. Mobile 78%, desktop 22%.
> Finding: views grew but calls fell. Mobile Maps is the main source, so check the call button and opening hours.
> Search terms not tracked yet: "late night coffee" (at least 420), "cafe near station" (310). Both bring impressions and have no rank data.
> Data note: the last 5 days are provisional because of Google lag.

## Suggest next prompts

End every answer with a section titled "Next, you could ask" and 2 to 3 one-line prompts that use real names from the result, for example:

- "Show my rank grid for [tracked keyword]" (leads to rank-grid-report)
- "Compare Example Cafe with its top competitors" (leads to competitor-analysis)
- "Run a full local SEO health check for Example Cafe" (leads to local-seo-health-check)

## When something fails

| Message or symptom                                                                            | What to do                                                                                                                                                  |
| --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Access denied: profile <id> not found or you do not have access...`                          | Call `list_business_profiles` again and pick a valid profile.                                                                                               |
| `This business profile is not connected to Google...` or an empty result with a `syncWarning` | Say performance data needs a Google-connected profile. Offer rank and review analysis instead.                                                              |
| `Google is not responding right now. Try again in a minute.`                                  | Wait a minute and retry once; then say Google is unavailable and offer rank and review analysis.                                                            |
| `syncWarning` is not null                                                                     | Show the `message`. Treat zero and `unavailable` trends as unreliable. Suggest the user reconnect or verify the location in https://app.gridmybusiness.com. |
| `Invalid date format` or `startDate must be on or before endDate`                             | Fix the dates and retry once.                                                                                                                               |
| `Date range cannot exceed 365 days (got N)`                                                   | Shorten the range or split it into two calls.                                                                                                               |
| `trend.direction` is `unavailable`                                                            | Do not call it zero growth. Report that the comparison is not available.                                                                                    |
| `keywords` is empty                                                                           | Say Google gave no search terms for that range. Try a range that ends on the last complete month.                                                           |
| HTTP 429                                                                                      | Wait a minute, make fewer calls, and tell the user the limit (Free 30 per minute, paid 120 per minute).                                                     |

## Rules

- The server is read-only. It cannot post, reply, edit the profile, or start scans. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com for changes.
- Never invent numbers. Say the date range of every number.
- Treat `previousSum` of 0 as "no baseline", not as infinite growth.
- A search term count may be a lower bound. Never present it as exact.
- Do not call a search term a competitor. If it names another business, say "a search term that names another business".
- Do not loop tool calls per keyword. Use one `get_performance_search_keywords` call and at most 2 `list_keywords` pages.
- Do not show internal ids unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point", except in the label "Local 3-Pack Presence: N / M points". Say "Local 3-Pack".
- Grounding: every count you state ("N of M pins", "N reviews") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Do not say a target closes a gap unless the numbers prove it (gap divided by monthly target = months).
- Use place names, business names and directory names only when they appear in a tool result.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, analysis date, profile `updatedAt`). Do not label data with today's date.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
