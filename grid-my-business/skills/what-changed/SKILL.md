---
name: what-changed
description: 'Shows what changed for a Google Business Profile since the last profile audit and over a recent period (default the last 30 days against the 30 days before): profile score, rating, reviews, photos, posts, keyword ranks, calls, website clicks, direction requests and what tracked competitors changed. Gives a short verdict (better, worse, mixed or cannot tell), a before and after table, what did not move, and the top 3 next actions, with every change computed from the data and actions only inferred, never claimed. Use when someone asks what changed, what changed since last time, did my changes work, did my work help, is it getting better, what moved this month, am I improving, what happened since the last audit, did the new photos or posts help, or what did my competitors change.'
---

# What changed

## Overview

This skill answers "what changed since last time, and did my actions help?" for one business. It uses two honest time frames: since the previous profile audit, and a recent period the user picks (default the last 30 days against the 30 days before). There is no log of posts, photos or profile edits, so the skill only infers actions from metric changes and says "the data suggests", never "you did". It uses tools of the Grid My Business MCP server and about 4 to 7 tool calls (2 of them are setup calls when the ids are not known yet).

## Before you start

1. If the conversation already has a workspaceId and profileId, reuse them.
2. Otherwise call `list_workspaces`. If there is more than one workspace, ask which one. Then call `list_business_profiles` with that `workspaceId` and match the business by name (use `searchTerm`). If several profiles match, ask which one.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in, then stop.
4. Set the recent period. The default length `N` is 30 days; use the length the user names (maximum 182 days). `TODAY` is the date in the system context.
   - Rank window: `R_END` = `TODAY`, `R_START` = `R_END` minus (2 x `N` minus 1) days. The earlier half is the previous period, the later `N` days are the recent period.
   - Performance window: `P_END` = `TODAY` minus 5 days, `P_START` = `P_END` minus (`N` minus 1) days. Google data for the last 3 to 5 days is incomplete, so the window ends early and a lag does not look like a drop.

## Workflow

Chain the steps; do not stop after one call. If a step fails, note it and continue with what you have.

1. Call `get_profile_analysis` with `profileId`. If the result has `analysis: null` (with `message`), there is no audit: say so and skip the audit frame. Otherwise read `generatedAt`, `previousGeneratedAt`, `score` (`prev`, `curr`), `metrics` (`rating`, `reviews`, `photos`, `posts`, `position`, each `prev` and `curr`), `checks` (`key`, `status`, `facts`) and `actions` (`action`, `description`, `dismissed`). Do not read or quote `insights`; if its text gives a different number, use the structured field and do not mention the difference. `metrics.position` is the 30-day average position of the business, rounded, not one keyword. On a manual profile, `score.prev` and `score.curr` are both null: leave out the score row and say the profile score applies only to Google-connected profiles.
2. Call `get_keyword_ranking_history` with `profileId`, `startDate` = `R_START` and `endDate` = `R_END` (always set both; the default is only 5 days). Use only `rankHistory` points with `status` `results`; show a `failed` point as "!" and a `no_results` point as "-", and do not read either as a drop in rank. Each entry has `keyword`, `keywordId`, `gridSize`, `distance`, `distanceUnit` and `rankHistory` (`date`, `rank`). Keep the points where `rank` is not null; a rank above 21 (older scans) counts as 21. One keyword text can have several `keywordId` values (one per grid); keep them apart and name the grid, for example "7 x 7 at 3 km" (`distanceUnit` 0 is km, 1 is miles). The owner's plan can limit how far back scans are visible.
3. Call `get_performance_metrics` with `profileId`, `startDate` = `P_START` and `endDate` = `P_END`. The tool compares with the `N` days directly before `P_START`, so no second call is needed. Read `syncWarning`, and from `summary` the keys `CALL_CLICKS`, `WEBSITE_CLICKS`, `BUSINESS_DIRECTION_REQUESTS`, `BUSINESS_IMPRESSIONS_DESKTOP_MAPS`, `BUSINESS_IMPRESSIONS_DESKTOP_SEARCH`, `BUSINESS_IMPRESSIONS_MOBILE_MAPS` and `BUSINESS_IMPRESSIONS_MOBILE_SEARCH`, each with `currentSum`, `previousSum` and `trend.direction`. Do not use `TOTAL_ENGAGEMENT`; it includes impressions.
4. Call `list_competitors` with `profileId` and `pageLimit` 20. Read `name`, `total` and `recentChanges` (`date`, `changes`). `sortBy` `lastChanged` sorts by the date the competitor was added, not by change date, so filter the changes yourself. The server keeps only the last 90 days of changes and at most 5 per competitor; say so when you show them. If `total` is above 20, say only the first 20 competitors were read.
5. Only if `metrics` is null or `metrics.rating.curr` or `metrics.reviews.curr` is null, call `get_business_profile` with `profileId` and read `rating` and `totalReviews` as the current values (no before value). If `rating` is null and `totalReviews` is 0, treat the review count as no data, not 0, because the tool sends 0 when the count is missing.
6. Build the answer with the rules below.

Setup is 0 or 2 calls and steps 1 to 5 are 4 or 5 calls, so 4 to 7 calls in total.

## Change rules

Use only these rules. Write the rule or the sum next to every number you show. A null value is "no data", never zero.

**Audit frame (since the previous audit)**

- Period: `previousGeneratedAt` to `generatedAt` (dates only).
- If `previousGeneratedAt` is null or a `prev` value is null, that value has one audit only: say "progress cannot be measured yet" once, and show the `curr` values in one line, not as a table of "no data".
- Change = `curr` minus `prev`. Rating and score: higher is better. Position: lower is better. Reviews, photos and posts are running totals, so a rise means new items arrived. A fall means items were removed; do not say by whom.
- Checks hold the current status only. Count pass and fail, and never say a check went from fail to pass.

**Recent-period frame (per keyword)**

- Before = the last kept point dated in the previous period. After = the last kept point dated in the recent period. Change = After minus Before, with both dates in the Period column.
- If there is no point in the previous period but 2 or more in the recent period, use the first and last recent points and say so.
- With one point in total, or none in the recent period, the change cannot be measured for that keyword; list it under "did not move" as "one scan only" or "no scan in the recent period".
- Show at most 5 keywords. Sort the measured keywords by the absolute change, largest first, with ties broken by the latest After date. Then add unmeasured keywords by the latest point date. Count every measured keyword in the verdict, also the ones not shown, and say "N keywords measured, 5 shown".

**Recent-period frame (performance)**

- Customer actions = `CALL_CLICKS` + `WEBSITE_CLICKS` + `BUSINESS_DIRECTION_REQUESTS`, for `currentSum` and for `previousSum`. Impressions = the sum of the 4 impression keys, the same way. Show the sum.
- Percent change = (current minus previous) divided by previous x 100, rounded to a whole number. Not measurable when previous is 0 ("no baseline"), when `trend.direction` is `unavailable` on a key in the sum, or when `syncWarning` is not null (say the Google sync failed and show its `message`).
- If `trend.direction` is `unavailable` on any key in a sum, the previous value is no data. Write "no data" in Before and Change, never 0, show only the current sum, and put the row under "What did not move" as "no comparison available".

**What counts as moved**

- Score: 1 or more. Rating: 0.1 or more. Keyword rank and position: 1 or more (lower is better). Customer actions and impressions: an absolute raw percent of 10.0 or more, checked before rounding (show the rounded value). Reviews, photos and posts: any change. Smaller changes go to "did not move".

**Verdict**

- Verdict signals: score, position, each measured keyword rank (also those not shown), customer actions and impressions. Count each measured signal as improved, worsened or not moved.
- Better: improved > worsened and improved >= 2. Worse: worsened > improved and worsened >= 2. Cannot tell: fewer than 2 measured signals. Mixed: all other cases. When improved and worsened are both 0, write "mixed (no clear change: 0 improved, 0 worse, N not moved)". When only one side is above 0, write the counts so the reader sees nothing went the other way.
- Write the count next to the verdict, for example "better (4 improved, 1 worse)".

**Inferring actions (never claiming them)**

- Photos up: "the data suggests new photos were added (by the owner or by customers)". Posts up: "the data suggests new posts were published". Reviews up: "net N more reviews (new minus removed)". Posts unchanged: "no new posts in the audit period".
- When a metric is 0 or did not move and a failing check gives a possible reason (for example a missing phone number or website in its `facts`), write "likely because ...", never "cannot occur" or a plain "because".
- Did it help: if effort values rose (photos, posts, reviews) in the audit period and a verdict signal improved in the same or a later period, say "the data suggests the work lined up with [signal]; the dates of the uploads are not known, so it does not prove the cause". Never say a change caused a rank move.

**Competitor changes**

- Keep `recentChanges` with a `date` on or after `R_START` plus `N` days (the start of the recent rank period). In each row, show a field only when `old` and `new` are both present and differ (for example `reviews_count` 120 to 131). Skip a pair where either side is null, "No data" or "Not ranked", and skip a pair where old equals new. `avgPosition30Days`, `avgPositionMonitored`, `local3PackPresence30Days` and `local3PackPresenceMonitored` are in every row, changed or not. If no row has a real change, say "no changes found in the 5 newest records per competitor", not "no changes recorded". A text change has only `change`; say the field changed (for example "category changed"). Use `overall.change` as the summary when the field list is unclear. Show at most 5 lines, newest first.
- Show only the filtered changes. Do not add competitor ratings, review counts or positions in this section, and do not call any competitor the strongest or the leader; a comparison belongs to competitor-analysis.

**Next actions (top 3)**

- Take the open `actions` (`dismissed` false) in the order the tool returns them; failed checks are already in this list, sorted by priority. Use each key once.
- Tie each action to its reason: a failing check with a number from `facts` (`count`, `added`, `total`, `percent`, `lost`, `todo`, or the number of `missing` items), the open action itself, or a worsening number from the table.
- If fewer than 3 open actions exist, add one per worsening keyword or performance number.
- Plain words for keys: `collect_reviews` collect more reviews, `publish_posts` publish posts, `publish_photos` publish photos, `add_citations` add citations, `citations_follow_up` fix lost or to-do citations, `reply_to_reviews` reply to reviews, `monitor_keywords` monitor keywords, `local3pack_presence` get into the Local 3-Pack, `add_services` add services, `add_media` add a logo and cover photo, `add_basic_info` add the missing basic information, `update_special_hours` set special hours. Write only the plain words; a raw key (in backticks or not) is never shown to the user.

## Present the results

Keep it short for a busy owner. In this order:

1. The answer in two lines: the verdict with its count, and the one change that matters most. The reply starts with these two lines, with no title or heading above them. The verdict line describes the data, for example "What changed for [business]: mixed (1 improved, 1 worse)"; never write "your work gave" or "your changes caused".
2. "What moved": one table with columns Metric, Before, After, Change, Period. Audit rows use the audit period; keyword and performance rows use their dates. Write every date in full as YYYY-MM-DD, in the Period column only; Before and After cells hold the value alone. Put the "the data suggests" and "did it help" lines directly under the table, with no separate heading.
3. "What did not move": one short list, including values that cannot be measured yet. Put the audit line here with the check count, for example "checks: 10 pass, 2 fail (current status, 2026-11-27)".
4. "What competitors changed": at most 5 lines, or "no changes found in the 5 newest records per competitor".
5. "Next 3 actions": numbered, each with its reason. The owner does them in Google Business Profile or Grid My Business.
6. "Next, you could ask".

Prefer a visual when the host can render one: an interactive artifact, inline widget or canvas, or chart tool if available; otherwise a Mermaid or markdown table fallback. In a plain terminal use a compact table. Never rely on the visual alone: state the key numbers in text too.

Worked example (EXAMPLE VALUES, not real data), `TODAY` 2026-12-03, `N` 30:

```
What changed for Example Bakery: better (4 improved, 1 worse).
Biggest change: "bakery near me" moved from 9 to 6 (-3, better).

| Metric | Before | After | Change | Period |
| Profile score | 58 | 64 | +6 | audit 2026-10-20 to 2026-11-19 |
| Average position | 9 | 7 | -2, better | audit 2026-10-20 to 2026-11-19 |
| Reviews | 40 | 47 | +7 | audit 2026-10-20 to 2026-11-19 |
| Photos | 22 | 30 | +8 | audit 2026-10-20 to 2026-11-19 |
| "bakery near me" (7 x 7 at 3 km) | 9 | 6 | -3, better | 2026-10-28 to 2026-11-27 |
| "birthday cake" (5 x 5 at 2 km) | 12 | 13 | +1, worse | 2026-10-30 to 2026-11-29 |
| Customer actions | 15+31+40 = 86 | 18+30+52 = 100 | +14 (+16%) | 2026-09-30 to 2026-10-29 vs 2026-10-30 to 2026-11-28 |

The data suggests 8 new photos were added (by the owner or by customers) and there are net 7 more reviews (new minus removed).
The data suggests this work lined up with the better position; the dates of the uploads are not known, so it does not prove the cause.

What did not move: posts 1 to 1 (no new posts); rating 4.5 to 4.5; impressions 2550 to 2400 (-6%); checks: 10 pass, 2 fail (current status, 2026-11-19).
What competitors changed: Sample Cakes, 2026-11-21, reviews_count 120 to 131 (last 90 days, max 5 per competitor).

Next 3 actions
1. Publish posts (check failing: 0 added since the last audit).
2. Collect more reviews (open action).
3. Check "birthday cake": it went from 12 to 13.
```

Verdict count in the example: improved are score, position, "bakery near me" and customer actions (4); worse is "birthday cake" (1); impressions did not move (5.9 percent is under 10.0). 2 keywords measured, 2 shown.

## Suggest next prompts

End every answer with a section titled "Next, you could ask" with 2 or 3 one-line prompts that use the real business, keyword and competitor names from the result. A prompt contains no number that is not in a tool result or the user's message. Lead into other skills of this plugin, for example:

- rank-grid-report: "Show the rank grid for [keyword that worsened] for [business]".
- ranking-forecast: "Forecast my rankings for [keyword] for [business]".
- competitor-analysis: "Compare [business] with [competitor that changed]". Only when a competitor change is shown; otherwise suggest another prompt.
- review-goal-calculator: "How many reviews does [business] need to catch [competitor]?".
- local-seo-health-check: "Run a full local SEO health check for [business]".

## When something fails

| Message or case                                                                                                                                                  | What to do                                                                                                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `Access denied: profile <id> not found or you do not have access. Use list_business_profiles to get valid profile IDs.`                                          | Call `list_business_profiles` again and pick a valid profile.                                                |
| `Access denied: you are not a member of workspace <id>. Use list_workspaces to get valid IDs.`                                                                   | Call `list_workspaces` and use one of its ids.                                                               |
| `analysis` is null with a message                                                                                                                                | Say the profile audit is not generated yet; use the recent-period frame only.                                |
| `score`, `metrics` or `checks` is null                                                                                                                           | The audit is older and did not record them. Say progress cannot be measured for them.                        |
| `rankings` empty with `This profile does not have a Google place_id...`                                                                                          | Say there is no ranking data; skip the keyword rows.                                                         |
| `This business profile is not connected to Google, so performance data is unavailable...`                                                                        | Skip the performance rows and say the profile must be connected to Google in https://app.gridmybusiness.com. |
| `Google is not responding right now. Try again in a minute.`                                                                                                     | Skip the performance rows and say to ask again in a minute.                                                  |
| `syncWarning` is not null, or every `trend.direction` is `unavailable`                                                                                           | Show the warning; do not count the performance rows in the verdict.                                          |
| `Date must be ISO 8601 YYYY-MM-DD`, `Date must be a real calendar date`, `startDate must be on or before endDate` or `Date range cannot exceed 365 days (got N)` | Recompute the dates (YYYY-MM-DD, start before end, `N` at most 182).                                         |
| `list_competitors` `total` is 0                                                                                                                                  | Say no competitors are tracked and skip that section.                                                        |
| HTTP 429 (rate limit)                                                                                                                                            | Wait the time in Retry-After, then try again once.                                                           |

## Rules

- The server is read-only. It cannot post, reply, add photos, add or monitor a keyword, start a scan, or edit the profile. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com for those actions.
- Never invent numbers. Every number is read from a tool or computed with a rule in Change rules, with the sum shown. A null is "no data", never zero.
- There is no log of posts, photos or edits. Say "the data suggests", never "you did" or "you posted". A check status is current only.
- `rank`, `averageRank` and `avgPosition` count a pin outside the top 20 as 21, so they range from 1 to 21 and lower is better. Show 21 as "20+".
- Keep tool calls low: about 4 to 7 calls in total (2 of them setup calls when the ids are not known yet), at most 5 keywords in the table.
- Give at most 5 actions (default 3). Do not offer extra work the user did not ask for (no "I can also make a page").
- Do not show internal ids (`keywordId`, `scanId`, `placeId`) unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point", except in the label "Local 3-Pack Presence: N / M points". Say "Local 3-Pack" and "Lead Gen Widget".
- Grounding: every count you state ("N of M pins", "N reviews") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Use a monthly target only when the user gives one; then months = gap divided by target, with the sum shown. Do not make up a target or a pace of reviews.
- Use place names, business names and directory names only when they appear in a tool result. Copy business, keyword and competitor names exactly as the tool returns them; do not shorten them.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, analysis date, profile `updatedAt`). Do not label data with today's date.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
