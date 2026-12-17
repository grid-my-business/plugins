---
name: ranking-forecast
description: 'Forecasts where a Google Business Profile will likely rank for its tracked keywords in 30, 60 and 90 days, from the rank trend of past scans, the work done on the profile since the last audit, the open actions and the gap to the businesses that win each keyword. Gives three scenarios per keyword (no change, current pace, do the open actions) with the arithmetic and a confidence label, never a promise. Use when someone asks to forecast my rankings, predict my rank, where will I rank next month, how long until I reach the top 3 or the Local 3-Pack, is my work paying off, will my rankings improve if I do these actions, or what rank can I expect.'
---

# Ranking forecast

## Overview

This skill estimates the future average position of up to 3 keywords of one business. Each number comes from a tool result or from the arithmetic written below, so the user can check it. It combines three things: the rank trend from past scans, the effort shown by the profile audit (score, metrics, checks, open actions), and a ceiling set by the business that wins the keyword today. It uses tools of the Grid My Business MCP server and about 9 to 12 tool calls (2 of them are setup calls when the ids are not known yet).

## Before you start

1. If the conversation already has a workspaceId and profileId, reuse them.
2. Otherwise call `list_workspaces`. If there is more than one workspace, ask which one. Then call `list_business_profiles` with that `workspaceId` and match the business by name (use `searchTerm`). If several profiles match, ask which one.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in, then stop.
4. Note the keyword the user named, if any, and the look-back window. The default window is 90 days: `END` is today and `START` is `END` minus 89 days. If the user asks for another window, use it (maximum 365 days).

## Workflow

Chain the steps; do not stop after one call. If a step fails, note it and continue with what you have.

1. Call `list_keywords` with `profileId`, `sortBy` set to `lastScanned` and `pageLimit` 20. Read `keywordId`, `keyword`, `avgPosition`, `monitored`, `lastScannedDate`, `gridSize`, `distance`, `distanceUnit` and `total`.
   - If the user named keywords, filter with `searchTerm`. If none was named, take the 3 most recently scanned keywords with `monitored` true (then any keyword with a `lastScannedDate`). Do not forecast more than 3 keywords without asking.
   - One keyword text can have several `keywordId` values (one per grid configuration). Treat each `keywordId` as its own keyword and say its grid, for example "7 x 7 at 5 km". In the keyword tools `distanceUnit` is a number: 0 means km and 1 means miles.
   - If `total` is 0, say there are no tracked keywords and point to https://app.gridmybusiness.com to add one. Stop.
2. Call `get_keyword_ranking_history` with `profileId`, `startDate` = `START`, `endDate` = `END` (always set both; the default is only 5 days) and `keywordIds` = the chosen keyword ids, so the result holds only those keywords. Match each entry to step 1 by `keywordId`. From `rankHistory` keep the points where `status` is `results` (their `rank` is a number). A point with `status` `failed` is a failed scan: show it as "!" and do not use it. A point with `status` `no_results` is shown as "-" and is not used either. `rank` is a whole number (the rounded pin average); use these points for the trend and for Now, not for the ceiling test. A rank above 21 (older scans) counts as 21. The owner's plan can limit how far back scans are visible: if the first point is much later than `START`, say the plan's scan history may hide older scans. Call the kept points `n`, the first one `(d1, r1)` and the last one `(dL, rL)`.
3. Call `get_profile_analysis` with `profileId`. If `analysis` is null, there is no audit: say so and skip the effort part. Otherwise read `generatedAt`, `previousGeneratedAt`, `score` (`prev`, `curr`), `metrics` (`rating`, `reviews`, `photos`, `posts`, `position`, each `prev` and `curr`), `checks` (`key`, `status`, `facts`), and `actions` where `dismissed` is false.
4. Call `get_business_profile` with `profileId` only if `metrics` is null or `metrics.rating.curr` or `metrics.reviews.curr` is null. Read `rating` and `totalReviews` for the gaps in step 7.
5. For each chosen keyword with a `lastScannedDate`, call `get_keyword_grid` with `profileId`, `keywordId`, `date` = `lastScannedDate` and `competitorsPerPin` 0. Read `summary.completed`, `summary.totalPins`, `summary.rankedPins`, `summary.top3Pins`, `summary.local3PackScannedPins`, `summary.local3PackPins` and `summary.averageRank`. Local 3-Pack Presence is `summary.local3PackPins` / `summary.local3PackScannedPins`, written "N / M points", when `summary.local3PackScannedPins` is above 0; otherwise it is `summary.top3Pins` / `summary.totalPins` with the note "Rank 1 to 3". If `lastScannedDate` is null, skip this call and the next one for that keyword. If `summary.pinsWithResults` is 0, that scan failed and its history point shows 21 only because it has no results: drop the point of that date from the kept points, recompute `n`, `(d1, r1)` and `(dL, rL)`, say that the scan on that date failed, and skip step 6 for it. A 21 between better ranks can be a failed scan too; say so as a possible cause, not as a fact.
6. For the same keyword and date, call `get_keyword_detail` with `profileId`, `keywordId`, `date` and `limit` 5, no `coordinate`. Read `topPerformers` (`placeId`, `name`, `averageRank`, `appearances`, `rating`, `reviewCount`). Drop the entry whose `placeId` equals the `placeId` of the step 2 result; it is the user's own listing. Match by name only when that `placeId` is missing, and then say the match is by name. The first remaining entry is the top performer.
7. Compute the trend, ceiling, gaps and scenarios with the rules below. Then build the action list.

Setup is 0 or 2 calls, steps 1 to 4 are 3 or 4 calls, and steps 5 and 6 add 2 calls per keyword, so 3 keywords is 9 to 12 calls. Each `No scan found` retry adds 1 call.

## Forecast rules

Use only these rules. Write the rule or the sum next to every number you show.

**Trend baseline (per keyword)**

- If `dL` minus `d1` is less than 30 days, treat it as no trend (the same as `n` below 3) and say the scans cover too short a period.
- If `n` is 3 or more: days = `dL` minus `d1` in days. Change per day = (`rL` minus `r1`) divided by days. Change per 30 days = change per day x 30. A negative change is an improvement, because a lower rank is better. Use the first and last point only, and say so ("first to last point").
- Projection at 30, 60 and 90 days after `dL`: `rL` + change per day x 30 (or 60, 90). Clamp to 1 to 21 and round to one decimal. Say the projection counts from `dL`, the date of the last scan in the window, not from today.
- If there is no trend (`n` below 3, or less than 30 days): say there is not enough scan history for a trend, give no projected number, and recommend turning on monitoring for that keyword in https://app.gridmybusiness.com so scans run on a schedule.

**Effort evidence (once per business)**

- Period: `previousGeneratedAt` to `generatedAt`.
- Score: `score.prev` to `score.curr`, and the difference.
- Metrics: for each of rating, reviews, photos, posts and position, `prev` to `curr` and the difference. For position, a lower `curr` is better.
- If `previousGeneratedAt` is null, or a `prev` value is null, say progress cannot be measured yet for that value (one audit only). Show `curr` alone.
- Checks: count `status` pass and fail, and list the failing `key` values in plain words (for example `collect_reviews` is "collect more reviews", `publish_posts` is "publish posts", `add_citations` is "add citations"). Add a number from `facts` when one is there (`count`, `total`, `percent`, `lost`, `todo`; for `missing`, the number of items in the list).
- Remaining levers: the `action` and `description` of each open action (`dismissed` false).

**Ceiling and gaps (per keyword)**

- Ceiling = the `averageRank` of the top performer from step 6. Compare it with the business's own `summary.averageRank` from step 5 (same 2-decimal basis) when the grid date equals `dL`, else with `rL`. If the business is already at or better than the ceiling, the ceiling is that own value (hold the lead).
- Review gap = top performer `reviewCount` minus your reviews (`metrics.reviews.curr`, else `totalReviews`). Rating gap = top performer `rating` minus your rating. State both as facts. If a gap is 0 or negative, say you match or lead on that value. If the top performer has no `reviewCount` or `rating`, say that gap is unknown.
- If step 6 failed or returned no other business, there is no ceiling: scenario 3 gets the direction only.

**Three scenarios (per keyword)**

| Scenario            | Value at 30, 60, 90 days                                                                                                                                                                                                                                                                                 | Basis to write next to it                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| No change           | `rL` at every horizon. If the change per 30 days is positive (rank getting worse), use the Current pace values.                                                                                                                                                                                          | "Holds the last rank" or "trend continues"      |
| Current pace        | The trend projection. Never better than the ceiling: if a value is below the ceiling, use the ceiling.                                                                                                                                                                                                   | "First to last point, X per 30 days"            |
| Do the open actions | A range: from the Current pace value at that horizon to the ceiling, written as "ceiling to pace" (for example "3.1 to 7.4"). If pace is already at the ceiling, write "at the limit: [ceiling], the average position of [top performer] on [date]", not as a forecast value. Label it "possible range". | The open actions and the review and rating gaps |

- When there is no trend: No change is `rL` (the last kept point) when `n` is 1 or more. When `n` is 0, use `summary.averageRank` of the latest grid and name it as the grid average. With no point and no grid, write "not available". Current pace is "not available"; Do the open actions shows only the ceiling and the direction ("could move toward 2.4, the rank of [top performer]"), no number per horizon.
- What-if request: when the user names their own plan (for example "10 new reviews"), keep the three scenario rows and their labels; add the plan to the Do the open actions row label and keep "possible range". Show the new review count (current plus N) and the new review gap to the top performer with the sum. Do not compute a new star rating; say that the `review-goal-calculator` skill does that.
- Do the open actions is always a range or "at the limit", never one forecast number. Never give a date when the business "will reach" a rank.
- Days until an average position of 3: only when there is a trend, it improves and `rL` is worse than 3. Days = (`rL` minus 3) divided by the absolute change per day, rounded to whole days, "at the current pace". Say that an average position of 3 is not the same as being in the Local 3-Pack at every pin, and give today's Local 3-Pack Presence by the rule of step 5. If `rL` is 3 or better, say the average is already in the top 3. If 3 is better than the ceiling, say the trend alone does not reach it while the top performer holds `averageRank`.

**Confidence (per keyword)**

- High: `n` is 6 or more, `dL` minus `d1` is 60 days or more, and the latest grid has `summary.completed` true.
- Medium: `n` is 3 or more, `dL` minus `d1` is 30 days or more, the High rule is not met, and the latest grid is complete.
- Low: no trend, or `summary.completed` false, or no grid for the latest scan.

## Present the results

Prefer a visual when the host can render one: an interactive artifact, inline widget or canvas, or chart tool if available; otherwise a Mermaid or markdown table fallback. In a plain terminal use a compact table. Never rely on the visual alone: state the key numbers in text too.

- Per keyword: one table with rows for the three scenarios and columns Now, 30 d, 60 d, 90 d, Basis. Now is `rL` with its date `dL`; if `n` is 0, Now is `summary.averageRank` of the latest grid with its date. Use the same Now value in all three rows. Then the confidence label and its reason.
- Chart: a line chart per keyword with the `rankHistory` points as a solid line, then the No change and Current pace projections as dashed lines, and Do the open actions as a shaded band between pace and ceiling. Put the Y axis in reverse (1 at the top, 21 at the bottom), because lower is better. Mark the ceiling as a flat line with the top performer's name.
- Without a chart, list the history points as "date: rank" and the table only.
- Effort block: one table of metrics (prev, curr, change) with the audit period, then the check count and failing checks.

Layout: 1. A two-line answer (direction and confidence for the main keyword). 2. Effort since the last audit. 3. One block per keyword (table, chart, ceiling and gaps). 4. Prioritised actions. 5. The estimate note. 6. Next prompts.

Worked example (EXAMPLE VALUES, not real data):

```
Forecast for Example Plumbing, window 2026-09-05 to 2026-12-03
"plumber near me" (7 x 7 at 5 km): likely improving, confidence Medium (5 scans over 70 days).

Effort since the last audit (2026-10-20 to 2026-11-20): score 61 to 68 (+7), reviews 88 to 96 (+8),
posts 2 to 6 (+4), position 9 to 8 (-1, better). Checks: 9 pass, 3 fail (collect more reviews,
publish photos, add citations).

| Scenario | Now | 30 d | 60 d | 90 d | Basis |
| No change | 8 | 8 | 8 | 8 | holds the last rank |
| Current pace | 8 | 6.3 | 4.6 | 2.9 | first to last point: 12 on 09-08, 8 on 11-17, -1.7 per 30 days |
| Do the open actions (possible range) | 8 | 2.4 to 6.3 | 2.4 to 4.6 | 2.4 to 2.9 | open actions; gap to Sample Drain Co |

Ceiling: Sample Drain Co, average position 2.4 on 2026-11-17. Review gap 310 - 96 = 214. Rating gap 4.8 - 4.5 = 0.3.
Average position of 3: at -1.7 per 30 days, (8 - 3) / (1.7 / 30) = about 88 days at the current pace.
Local 3-Pack Presence today: 12 / 49 points; an average of 3 is not the Local 3-Pack at every pin.

Actions
1. Collect more reviews (check failing; gap 214 reviews).
2. Publish photos (check failing).
3. Add citations (check failing; open action "Add citations").

This is an estimate, not a promise: rankings also depend on competitors and on Google.
```

Prioritise the actions: first the failing checks that match a gap with the top performer (reviews, rating), then the other failing checks, then the open actions. Each action names the check, the open action or the gap behind it. The owner does them in Google Business Profile or Grid My Business; this server cannot.

Always end the forecast with one line: "This is an estimate, not a promise: rankings also depend on competitors and on Google."

## Suggest next prompts

End every answer with a section titled "Next, you could ask" with 2 or 3 one-line prompts that use the real business, keyword and competitor names from the result. Lead into other skills of this plugin, for example:

- rank-grid-report: "Show the rank grid for [keyword] for [business]".
- competitor-analysis: "Compare [business] with [top performer]".
- review-insights: "What do customers say in reviews of [business]?".
- local-seo-health-check: "Run a full local SEO health check for [business]".
- performance-report: "How did calls and direction requests change in the last 30 days for [business]?".

## When something fails

| Message or case                                                                                                                                           | What to do                                                                                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `Access denied: profile <id> not found or you do not have access. Use list_business_profiles to get valid profile IDs.`                                   | Call `list_business_profiles` again and pick a valid profile.                                                               |
| `Access denied: you are not a member of workspace <id>. Use list_workspaces to get valid IDs.`                                                            | Call `list_workspaces` and use one of its ids.                                                                              |
| `rankings` empty with `This profile does not have a Google place_id...`, or `Profile does not have a Google place_id; coordinate ranking is unavailable.` | There is no ranking data at all: no trend and no ceiling. Skip steps 5 and 6 and give only the effort part, confidence Low. |
| `rankHistory` empty or all `rank` null for a keyword                                                                                                      | Treat it as `n` = 0: no trend, recommend monitoring the keyword.                                                            |
| `Invalid date format` or `Date range cannot exceed 365 days (got N)`                                                                                      | Fix the dates (YYYY-MM-DD, max 365 days).                                                                                   |
| `analysis` is null with a message                                                                                                                         | Say the profile audit is not generated yet; skip the effort part and use `get_business_profile` for the gaps.               |
| `score`, `metrics` or `checks` is null                                                                                                                    | The audit is older and did not record them. Say progress cannot be measured and use what is there.                          |
| `No scan found for keyword on <date>.`                                                                                                                    | Retry once with the last `date` of that keyword's `rankHistory`; else skip the ceiling for that keyword.                    |
| `Keyword <id> not found for this profile.`                                                                                                                | Call `list_keywords` again and use a listed id.                                                                             |
| `summary.completed` is false                                                                                                                              | The latest scan is incomplete. Set confidence Low and say so.                                                               |
| HTTP 429 (rate limit)                                                                                                                                     | Wait the time in Retry-After, then forecast fewer keywords.                                                                 |

## Rules

- The server is read-only. It cannot start a scan, add or monitor a keyword, or edit the profile. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com for those actions.
- Never invent numbers. Every number is read from a tool or computed with a rule in Forecast rules, with the sum shown.
- A forecast is an estimate, not a promise. Never say the business "will" reach a rank; say "at the current pace" or "possible range".
- No scenario is better than the ceiling. Do the open actions is always a range or "at the limit", never one forecast number.
- `rank`, `averageRank` and `avgPosition` count a pin outside the top 20 as 21, so they range from 1 to 21 and lower is better. Show 21 as "20+".
- Keep tool calls low: at most 3 keywords without asking, about 9 to 12 calls in total (2 of them setup calls when the ids are not known yet).
- Do not show internal ids (`keywordId`, `scanId`, `placeId`) unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point" for a grid pin, except in the label "Local 3-Pack Presence: N / M points". Say "Local 3-Pack".
- Grounding: every count you state ("N of M pins", "N reviews") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Use a monthly target only when the user gives one; then months = gap divided by target, with the sum shown. Do not make up a target or a pace of reviews.
- Use place names, business names and directory names only when they appear in a tool result.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, analysis date, profile `updatedAt`). Do not label data with today's date.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
