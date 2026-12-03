---
name: review-goal-calculator
description: 'Calculates how many more 5-star reviews a Google Business Profile needs to reach a target star rating or to catch a competitor on rating and review count, and how long that takes at the real review pace. Shows the exact sum for every number, a range for the rounded rating, and the review themes to fix first. Use when someone asks how many reviews do I need, how many 5-star reviews to get to 4.8 stars, how do I get my rating up, how long until I reach 4.5 stars, how many reviews to catch or beat a competitor, how many reviews does the top business have, or what review target should I set.'
---

# Review goal calculator

## Overview

This skill answers "how many more 5-star reviews do I need to reach X stars, or to catch competitor Y, and how long will it take?". Each number comes from a tool result or from the arithmetic written below, with the sum shown, so the user can check it. It uses tools of the Grid My Business MCP server and about 4 to 6 tool calls (2 more setup calls when the ids are not known yet).

## Before you start

1. If the conversation already has a workspaceId and profileId, reuse them.
2. Otherwise call `list_workspaces`. If there is more than one workspace, ask which one. Then call `list_business_profiles` with that `workspaceId` and match the business by name (use `searchTerm`). If several profiles match, ask which one.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in, then stop.
4. Note the goals the user gave: a target rating, a competitor name, a keyword, an average star value for new reviews (for example 4.6), and a pace (reviews per month). Never invent a target or a pace.

## Workflow

Chain the steps; do not stop after one call. If a step fails, note it and continue with what you have.

1. Call `get_business_profile` with `profileId`. Read `name`, `rating`, `totalReviews` and `updatedAt`. These are R and N. If `rating` is null, the rating is "no data" and `totalReviews` 0 is not a real count: say the profile has no rating yet, give only the no-review case below, and skip the rest of the arithmetic. If `rating` is not null but `totalReviews` is 0, the review count is unknown (the tool writes 0 when no count is stored): say "review count: no data", do not compute any rating goal, and ask the user for their current review count.
2. Call `list_competitors` with `profileId`, `sortBy` `avgPosition`, `sortDir` `asc` and `pageLimit` 10 (use `searchTerm` when the user named a competitor). Read `name`, `rating`, `totalReviews` and `avgPosition.last30Days`. A competitor with a null `avgPosition.last30Days` sorts last. The top tracked competitor is the first entry where `avgPosition.last30Days` and `rating` are both not null.
3. Only when the user named a keyword or asked about "the business that wins" a keyword: call `list_keywords` with `profileId` and `searchTerm`, take the `keywordId` and `lastScannedDate` of the match (one keyword text can have several `keywordId` values, one per grid; use the newest `lastScannedDate` and say its grid, for example "7 x 7 at 5 km"; in the keyword tools `distanceUnit` is a number: 0 means km and 1 means miles). Then call `get_keyword_detail` with `profileId`, `keywordId`, `date` = `lastScannedDate` and `limit` 5, no `coordinate`. Read `topPerformers` (`name`, `averageRank`, `rating`, `reviewCount`). The scan result has no own `placeId`, so drop the entry whose `name` matches the profile `name` and say the match is by name. The first remaining entry wins the keyword.
4. Call `get_profile_analysis` with `profileId`. If `analysis` is null, there is no audit: say so. Otherwise read `generatedAt`, `previousGeneratedAt` and `metrics.reviews` (`prev`, `curr`) for the pace, and `metrics.rating.curr`.
5. Call `get_reviews_analysis` with `profileId`. If `analysis` is null, skip the themes. Otherwise read `analysis.painPoints` (a list of short texts) and `generatedAt`.
6. Compute every goal with the rules below.

Goals: each target the user gave. If the user gave none, the default goal is the `rating` of the top tracked competitor from step 2, plus that competitor's review count; say "No target given, so the goal is [competitor], the top tracked competitor (average position X in the last 30 days)". If the user says "competitors" in the plural, use up to 2 tracked competitors that have an `avgPosition.last30Days`, best position first; skip competitors without one and say only that they have no average position in the last 30 days. If there is no tracked competitor and no keyword, ask the user for a target rating and stop.

## Goal rules

Use only these rules. Write the sum next to every number you show. R is your rating, N your review count, T the target rating.

T is a true average. Google shows the rating rounded to one decimal, so a shown target X is reached from about X - 0.05. When the user says "show 4.8 stars" or the target is a competitor's shown rating, also give n for T - 0.05 as "shown as X from about n2".

**Rating goal, all new reviews 5 stars**

- If R >= T: the goal is met. If R minus 0.05 is below T, say "met on the shown rating; the true average can be as low as R minus 0.05, so up to n_high more may be needed" (n_high from the range rule). When T is 5, do not compute n_high; say "met on the shown rating; a true 5.0 needs every review to be 5 stars, which the data cannot confirm".
- T above 5 is impossible. A true 5.0 is impossible unless R is 5, because old reviews below 5 and new 5-star reviews never average 5. A shown 5.0 needs T = 4.95. Say so.
- Else: n = ceil(N x (100T - 100R) / (500 - 100T)), computed in whole hundredths so there is no decimal noise (for example ceil(40 x 40 / 30) = ceil(53.33) = 54). Show this sum.
- Check every n, also in hundredths: 100R x N + 500 x n >= 100T x (N + n) must pass, and with n - 1 it must fail. Use the smallest n that passes. Show the check line as averages with 3 decimals.

**Range for the rounded rating**

- The stored rating is rounded to one decimal, so the true average is between R - 0.05 and R + 0.05. When R has one decimal, also compute n with R + 0.05 (n_low, clamp R + 0.05 to at most 5) and R - 0.05 (n_high). If R + 0.05 is T or more, n_low is 0.
- Write the result as "about n (between n_low and n_high)". When R has more decimals, use it as it is and give no range.

**Competitor goals**

- Match a competitor's rating: the rating goal with T = the competitor's `rating` (from `list_competitors`, else `topPerformers.rating`). If that rating is 5, use the 5.0 rule above. If it is null, say the competitor's rating is "no data". Always add the shown line with its full sum in the Goals section, also when n2 is 0 or 1: "Shown as [rating] from about n2: ceil(N x (100T - 5 - 100R) / (500 - 100T + 5)) = n2".
- Call the rating goal "match [competitor]'s rating", never "above" or "beat" it: while both shown ratings are equal, you only match. Say "lead on the true average" only together with "Google shows the same [rating] for both".
- Match a competitor's review count: gap = competitor count minus N, where the count is `totalReviews` from `list_competitors` or `reviewCount` from `topPerformers`. If the gap is 0 or negative, say you match or lead by that many. If the count is null, say "no data".
- The rating goal and the count goal overlap: n 5-star reviews count toward both. Say which goal needs more reviews.
- Every competitor goal is against the competitor's numbers today. Say: "This assumes [competitor] stays at [rating] and [count]; they also get new reviews, so the real time is longer."

**Mixed case (only when the user gives an average star value a for new reviews)**

- If a > T: n = ceil(N x (100T - 100R) / (100a - 100T)), with the same check and range rules (replace 500 by 100a).
- If a <= T: say that an average of a can never reach T, at any number of reviews.

**No reviews yet (N is 0 and `rating` is null)**

- The first review sets the rating. One 5-star review gives 5.0. Give no other rating sum.

**Time**

- Pace from the user (reviews per month): use it as it is.
- Else pace from the audit, only when `previousGeneratedAt`, `metrics`, `metrics.reviews.prev` and `metrics.reviews.curr` are not null: days = `generatedAt` minus `previousGeneratedAt`; pace = (curr - prev) / days x 30. Show the sum, for example (40 - 34) / 30 x 30 = 6.0, and call it "about N a month (review counts from the two audits; the counts can be some days older than the audit dates)". Compute months with the unrounded pace; round only the shown values.
- If the pace is 0 or negative, or there is no pace: write "cannot estimate" in the Time column, and put one direct question in the answer text, after the two-line answer: "How many reviews a month do you expect?". A placeholder in a next prompt does not replace this question.
- Months = reviews needed / pace, one decimal, with the sum shown. For a range, give months for n_low and n_high too. Say the time assumes the pace holds and, for a rating goal, that every new review is 5 stars (or averages a).

## Present the results

Prefer a visual when the host can render one: an interactive artifact, inline widget or canvas, or chart tool if available; otherwise a Mermaid or markdown table fallback. In a plain terminal use a compact table. Never rely on the visual alone: state the key numbers in text too.

Layout: 1. The answer in two lines, as the very first text of the reply: the first character of the reply is the answer line (no title, heading, progress, status or "I have the data" lines before it, and no lead-in such as "I calculated..." or "Answer:"), with the main goal: reviews needed and time. When a shown-rating line exists, the two lines give both: "Google shows X after about n2 more 5-star reviews; a true X needs n." 2. One result line per goal with its sum and check. 3. The goal table: Goal, Target, Reviews needed, Range, Time, with a "Shown as X" row (n2) for each shown-rating line. 4. A short "Where you stand" table: you and each compared competitor with rating and review count, and the source. Dates: profile `updatedAt` for you, `lastScannedDate` for a keyword winner, and for a tracked competitor the newest `recentChanges[].date` whose `changes` has `rating` or `totalReviews`, else write "date not given". 5. Assumptions (one line each). 6. At most 5 actions. 7. Next prompts.

Worked example (EXAMPLE VALUES, not real data):

```
Google shows Example Bakery at Sample Cakes' 4.7 stars after about 40 more 5-star reviews; a true 4.7 needs 54.
At your pace of 6.0 reviews a month that is 6.7 and 9.0 months. Matching their 120 reviews takes 80.

Goals
- Rating 4.7: ceil(40 x (470 - 430) / (500 - 470)) = ceil(40 x 40 / 30) = ceil(53.33) = 54.
  Check: (4.3 x 40 + 5 x 54) / 94 = 4.702; with 53: 4.699. Range: 47 (at 4.35) to 60 (at 4.25).
  Shown as 4.7 from about 40: ceil(40 x (470 - 5 - 430) / (500 - 470 + 5)) = ceil(40 x 35 / 35) = 40
  (true average 4.65). Range: 35 (at 4.35) to 46 (at 4.25).
- Review count 120: 120 - 40 = 80.
- Rating 4.7 if new reviews average 4.8: ceil(40 x 40 / 10) = 160 (range 140 to 180).
- Pace: (40 - 34) / 30 days x 30 = 6.0 a month (audits 2026-10-02 and 2026-11-01).

| Goal | Target | Reviews needed | Range | Time |
| Shown as 4.7 (Sample Cakes) | 4.65 | 40 | 35 to 46 | 6.7 months (40 / 6.0; 5.8 to 7.7) |
| Match Sample Cakes rating | 4.7 | 54 | 47 to 60 | 9.0 months (54 / 6.0; 7.8 to 10.0) |
| Match Sample Cakes count | 120 | 80 | - | 13.3 months (80 / 6.0) |
| 4.7 at 4.8 average | 4.7 | 160 | 140 to 180 | 26.7 months (160 / 6.0) |

Where you stand
| Business | Rating | Reviews | Source |
| Example Bakery | 4.3 | 40 | profile, updated 2026-11-30 |
| Sample Cakes | 4.7 | 120 | tracked competitor, average position 2, date not given |

Assumptions: rating rounded to one decimal; T is treated as a true average; pace holds; every new review is 5 stars unless stated; competitor numbers stay as they are today.

Actions
1. Ask every customer for a review the same day; the times above assume you keep 6 a month.
2. For "slow delivery" (a pain point in your review analysis of 2026-11-15), give each order a delivery time and keep it.
3. Reply to every review in Google Business Profile.
```

Actions: at most 5, plain words, each tied to a goal, a gap or a pain point. Actions add no new numbers. Reuse only numbers from the Goals section, or show the sum in the same line. An action may restate one goal's number with that goal's own label (for example "the 54 reviews for a true 4.7"); never pair one goal's number with another goal's target. An action that restates a goal number keeps that goal's "about" and its "if every new review is 5 stars" condition, and never states the rating as a fact. Every action serves a review goal: getting more reviews, or fixing a quoted pain point with one concrete step (for example "pack pre-orders before the pickup time"). Do not add profile-completeness actions from audit checks; leave them to other skills. Take 2 or 3 themes from `painPoints` only when the review analysis is not null, quote them as they are, and give the analysis date. The owner does these in Google Business Profile; this server cannot.

## Suggest next prompts

End every answer with a section titled "Next, you could ask" with 2 or 3 one-line prompts that use the real business and competitor names from the result. A prompt contains no number that is not in a tool result or the user's message; when the pace is missing, use a placeholder, for example "If [business] gets [reviews per month] reviews a month, how long until [target] stars?". Do not offer extra work the user did not ask for (no "I can also make a page"). Lead into other skills of this plugin, for example:

- review-insights: "What do customers say in reviews of [business]?".
- competitor-analysis: "Compare [business] with [competitor]".
- ranking-forecast: "Forecast the rankings of [business] for the next 90 days".

## When something fails

| Message or case                                                                                                         | What to do                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `Access denied: profile <id> not found or you do not have access. Use list_business_profiles to get valid profile IDs.` | Call `list_business_profiles` again and pick a valid profile.                                                          |
| `Access denied: you are not a member of workspace <id>. Use list_workspaces to get valid IDs.`                          | Call `list_workspaces` and use one of its ids.                                                                         |
| `rating` null in `get_business_profile`                                                                                 | No rating yet. Use the no-review rule only.                                                                            |
| `rating` set but `totalReviews` 0                                                                                       | Count unknown. Ask for the count; skip the rating arithmetic.                                                          |
| `list_competitors` returns `total` 0, or no entry has a rating                                                          | No competitor to compare. Use the user's target, or ask for one.                                                       |
| Named competitor not in `list_competitors`                                                                              | Say it is not tracked. Use `get_keyword_detail` for a keyword if the user gave one, else ask for its rating and count. |
| `No scan found for keyword on <date>.` or `Keyword <id> not found for this profile.`                                    | Call `list_keywords` again and use a listed id and its `lastScannedDate`; else skip the keyword goal.                  |
| `Profile does not have a Google place_id; coordinate ranking is unavailable.`                                           | Skip the keyword goal; use tracked competitors.                                                                        |
| `analysis` null, `metrics` null, or `metrics.reviews.prev` null in `get_profile_analysis`                               | No pace from the audit. Write "cannot estimate" and ask for a pace.                                                    |
| `analysis` null in `get_reviews_analysis`                                                                               | Skip the themes.                                                                                                       |
| HTTP 429 (rate limit)                                                                                                   | Wait the time in Retry-After, then retry once.                                                                         |

## Rules

- The server is read-only. It cannot ask for reviews, reply to reviews, or edit the profile. Say so in plain words ("I can only read your data here"), never "server", and point to Google Business Profile or https://app.gridmybusiness.com for those actions.
- Never invent numbers. Every number is read from a tool or computed with a rule in Goal rules, with the sum shown. A null is "no data", never zero.
- Never invent a pace or a target. Use the user's, the audit pace, or the default target named above, and say which.
- Never promise a rating. Say "at this pace" and "if every new review is 5 stars".
- Do not suggest buying, filtering or gating reviews, or asking only happy customers in a way that breaks Google review policy; ask every customer.
- Keep tool calls low: about 4 to 6 calls (2 more setup calls when the ids are not known yet).
- Do not show internal ids (`keywordId`, `scanId`, `placeId`) unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point" for a grid pin, except in the label "Local 3-Pack Presence: N / M points". Say "Local 3-Pack" and "Lead Gen Widget".
- Grounding: every count you state comes from a named field (`totalReviews`, `reviewCount`, `metrics.reviews`) or a tally you can list from the tool result. Recount before you write it.
- Show the calculation for every time estimate: months = reviews needed / pace, with the pace from the user or the audit as set in Time.
- Use place names, business names and directory names only when they appear in a tool result. Copy business, keyword and competitor names exactly as the tool returns them, in full, in every line, table label and assumption, even when a name is long; never drop a part such as a branch or area after a separator.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, analysis date, profile `updatedAt`). Do not label data with today's date.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
