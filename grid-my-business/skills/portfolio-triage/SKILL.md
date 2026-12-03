---
name: portfolio-triage
description: 'Ranks every business profile in a workspace by how much attention it needs, with a stated flag rule (low profile score, weak average position, low rating, few reviews, inactive), a Red, Amber or Green status and a league table, then checks the audit and keywords of up to 5 flagged profiles and gives the first fix for each. Built for agencies and owners of several locations. Use when someone asks which of my businesses need attention, which clients should I work on first, triage my locations, rank my profiles, show a health overview of all my clients, which locations are doing worst, or where do I start this week.'
---

# Portfolio triage

## Overview

This skill answers one question for an agency or a multi-location owner: which businesses need attention, and what is the first fix for each? Step 1 ranks all profiles (up to 100) from one cheap list. Step 2 looks deeper at no more than 5 flagged profiles, using cached data only (no Google call). Every status comes from the flag rule below, so the user can check it. It uses tools of the Grid My Business MCP server and about 2 calls plus 2 per deep-pass profile (1 more setup call when the workspace is not known yet).

For the Google numbers of one business (calls, direction requests, searches), use performance-report.

## Before you start

1. If the conversation already has a workspaceId, reuse it.
2. Otherwise call `list_workspaces`. If there is more than one workspace, ask which one.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in, then stop.
4. Note a group the user named, if any (for example "my dental clients"). If it matches a tag, pass it in `tags`; if it is a name or an area, pass it in `searchTerm`.

## Workflow

Chain the steps; do not stop after one call. If a step fails, note it and continue with what you have.

1. Call `list_business_profiles` with `workspaceId`, `pageLimit` 50, `pageIndex` 0, `sortBy` `alphabetical` and `sortDir` `asc` (a stable order across pages). If `total` is above 50, call it again with `pageIndex` 1. Stop at 100 profiles: if `total` is above 100, say the table covers the first 100 of `total` in alphabetical order, not the worst 100, and suggest a `tags` or `searchTerm` filter. If `total` is 0, say the workspace has no profiles and point to https://app.gridmybusiness.com to add one. Stop.
2. For each profile read `name`, `rating`, `totalReviews`, `gmbScore`, `avgPosition`, `active` and `source`. Apply the Triage rules to every profile: flags, no-data fields, status and order. Do not call any other tool for this step.
3. Pick the deep-pass profiles: the first 5 Red or Amber profiles in league order with `active` true. An inactive profile gets no deep pass; its first fix is the Inactive rule. If more than 5 profiles qualify, list the rest as "not checked" and ask before checking more.
4. For each deep-pass profile, call `get_profile_analysis` with `profileId` (cached, no Google call).
   - If `analysis` is null, the profile has no audit yet: say "no audit".
   - If `checks` is null, the audit is older and did not record checks: say "no checks in this audit" and use `actions` only.
   - Otherwise read `generatedAt`, `score` (`curr`), the `checks` with `status` fail (`key`, `facts`), and the open actions (`actions` with `dismissed` false). The first open action is the first such entry in array order; the tool gives no priority, so do not claim one.
5. For each deep-pass profile, call `list_keywords` with `profileId` and `pageLimit` 50. Read `total`, and per keyword `keyword`, `avgPosition`, `monitored` and `lastScannedDate`. Count the monitored keywords. Best and worst are the lowest and highest non-null `avgPosition` (the pin average of the latest scan of that keyword). If `total` is above 50, say the counts cover the first 50, and do not add the monitoring line unless the failing check `monitor_keywords` (`facts.count` 0) confirms it. `total` counts keyword grids, one per keyword and grid: write "keyword grids", not "keywords", for that count, and when the same keyword appears with more than one grid name the number of distinct keywords too. The same-keyword test ignores letter case. If `total` is 0, say "no keywords".
6. Pick the first fix of each deep-pass profile with the First fix rule. Then present.

Do not call `get_performance_metrics`, `get_performance_search_keywords` or `get_business_information` in this skill: each one calls Google per profile and uses rate limit. For one business, point to performance-report instead.

Setup is 0 or 1 call, step 1 is 1 or 2 calls, and steps 4 and 5 add 2 calls per deep-pass profile, so 5 deep-pass profiles is 11 to 13 calls.

## Triage rules

Use only these rules. Flag a field only when it has a real value. A null is "no data", never a bad value and never zero.

**Field meanings (from the tool)**

- `gmbScore`: profile score from 0 to 100, measured from Google data. Treat it as no data when `source` is `manual` or the value is 0 (the sync stores 0 when no score was ever measured).
- For a manual profile, do not quote, compare or interpret its stored `gmbScore` or the audit `score.curr`: it is left over from an old sync. Show "no data" in the Score column and say nothing more about it.
- A manual profile still has `rating`, `totalReviews` and `avgPosition`; only `gmbScore` is no data.
- `avgPosition`: average of the latest-scan pin averages of the keywords scanned in the 30 days before the last recompute, from 1 to 21 (a pin outside the top 20 counts as 21, lower is better). It is recomputed after a scan or a sync, so for an inactive profile it can be old. Null means no recent scan or no ranked pins.
- `totalReviews`: the tool returns 0 when the value is missing. If `rating` is null and `totalReviews` is 0, reviews are no data ("0 or not synced"), not a flag.
- `rating` 0 with `totalReviews` 0 means no reviews yet: it is not a Low rating flag, Few reviews applies, and the table shows "no reviews". Say nothing more about it.
- `active` false: the profile is paused, and its data does not sync.

**Flags (each counts as 1)**

| Flag        | Exact test                                          |
| ----------- | --------------------------------------------------- |
| Low score   | `gmbScore` < 60, above 0, `source` not `manual`     |
| Weak rank   | `avgPosition` > 10                                  |
| Low rating  | `rating` < 4.0, `totalReviews` above 0              |
| Few reviews | `totalReviews` < 10, only when `rating` is not null |
| Inactive    | `active` is false                                   |

- Status: Red = 3 or more flags, Amber = 1 or 2 flags, Green = 0 flags.
- No data: list the fields that are no data per profile (score, rank, rating and reviews). A Green profile with any no-data field is "Green, incomplete", not confirmed healthy.
- Order: flag count, most first; then `gmbScore`, lowest first, no data last; then name A to Z.
- Summary: N Red + N Amber + N Green = number of profiles in the table. Show the sum.

**First fix (per deep-pass profile, take the first rule that applies)**

1. A failing check or open action that matches a flag. Check the flags in this fixed order (not the table order): Few reviews, Low rating, Weak rank, Low score; and the keys of each flag in the order listed. Few reviews or Low rating: failing check `reply_to_reviews`. Weak rank: failing check `add_categories`, `add_basic_info`, `add_hours`, `add_services`, `add_citations`, `citations_follow_up`, `publish_posts`, `publish_photos`, `local3pack_presence`, then an open action with `action` `update_category`. Low score: the first failing check in `checks` order.
2. Weak rank and `list_keywords` `total` is 0: add keywords and run a first scan in the app.
3. A flag with no matching check. Low rating or Few reviews: collect more reviews, and point to review-insights; with 0 reviews, say "ask customers for the first reviews" and do not point to review-insights. Weak rank: point to rank-grid-report for the worst keyword; if every scanned keyword is 20+, say "all N scanned keywords are outside the top 20", pick no keyword from the tie, and point to local-seo-health-check for the cause. In Actions, write a pointer as "see <skill>", not as a task. Low score: the first open action: name it with the plain words of its `action` key and quote its `description`, else point to local-seo-health-check.

Turning on monitoring is never a first fix: it re-measures rank, it does not improve it. If the profile has keywords and none is monitored, add a second line to the block: "Also turn on monitoring so rank is re-measured."

Always tie the fix to its flag and, when there is one, its failing check. Mention "no keywords" or "no audit" in the block even when it is not the first fix.

Inactive (no deep pass): "reactivate it in the app, or confirm it is paused on purpose".

Check keys in plain words: `reply_to_reviews` reply to reviews, `publish_posts` publish posts, `publish_photos` publish photos, `add_citations` add citations, `add_categories` add categories, `monitor_keywords` monitor keywords, `local3pack_presence` Local 3-Pack presence. Action key (never a check): `update_category` review the category. For another key, replace the underscores with spaces. Add a number from `facts` when one is there (`count`, `total`, `percent`, `lost`, `todo`; for `missing`, the number of items in the list).

## Present the results

Prefer a visual when the host can render one: an interactive artifact, inline widget or canvas, or chart tool if available; otherwise a markdown table. In a plain terminal use a compact table. Never rely on the visual alone: state the key numbers in text too.

Layout: 1. A two-line answer: the status count (with the number of incomplete Greens), then the profile to start with and why. These two lines are the TLDR. Start the reply with them, with no title or heading above them. Do not write another summary line above or below them, and do not repeat the status count before the table. 2. The league table of all profiles. 3. The profiles with no data, by field. 4. One block per deep-pass profile. 5. Actions (at most 5, one per profile, in league order). 6. The one-line summary with the sum. 7. Next prompts.

- League table columns: #, Business, Status, Flags (the flag names), Score, Average Position (last sync), Rating (reviews). Show `avgPosition` to one decimal, 21 as "20+", and null as "no data". Say the values are as of the last sync of each profile.
- Deep-pass block: audit date and failing checks (N of M fail); keyword grids (total, monitored, best and worst with names, each with its `lastScannedDate` in full as YYYY-MM-DD); the first fix and the rule or check behind it.
- Plain words. No filler. Do not offer a page, artifact, file, export or any other extra work the user did not ask for. The "Next, you could ask" section is the only offer.
- Copy business, keyword and competitor names exactly as the tool returns them, in every section (table, blocks, Actions, Next prompts). Never shorten a long name.

Worked example (EXAMPLE VALUES, not real data):

```
6 profiles: 1 Red, 3 Amber, 2 Green (1 incomplete).
Start with Northside Dental: 4 flags (low score, weak rank, low rating, few reviews).

| # | Business | Status | Flags | Score | Average Position (last sync) | Rating (reviews) |
| 1 | Northside Dental | Red | Low score, Weak rank, Low rating, Few reviews | 48 | 14.2 | 3.8 (6) |
| 2 | Harbour Plumbing | Amber | Low score, Weak rank | 55 | 12.5 | 4.6 (120) |
| 3 | Elm St Bakery | Amber | Low rating | 72 | no data | 3.9 (40) |
| 4 | Old Town Cafe | Amber | Inactive | 81 | 6.0 | 4.4 (15) |
| 5 | City Florist | Green | none | 88 | 3.1 | 4.8 (210) |
| 6 | Lakeview Gym | Green, incomplete | none | no data | no data | no data |

No data: Elm St Bakery (rank: no recent scan); Lakeview Gym (score: manual profile; rank, rating and reviews: not synced yet).

Northside Dental: audit 2026-11-28, 5 of 12 checks fail. Keyword grids 4, monitored 1;
best "dentist near me" 8.2 (2026-11-20), worst "emergency dentist" 20+ (2026-11-18).
First fix: reply to reviews (check failing, 40% replied; matches Few reviews 6 < 10 and Low rating 3.8 < 4.0).

Harbour Plumbing: audit 2026-11-25, 2 of 12 checks fail (publish posts, Local 3-Pack presence).
Keyword grids 3, monitored 0; best "plumber" 9.0 (2026-11-22), worst "blocked drain" 15.5 (2026-11-21).
First fix: publish posts (check failing; matches Weak rank 12.5 > 10).
Also turn on monitoring so rank is re-measured.

Elm St Bakery: no audit. No keywords, so no rank data.
First fix: collect more reviews (Low rating 3.9 < 4.0; no audit check to match). See review-insights.

Old Town Cafe: inactive, not checked. First fix: reactivate it in the app, or confirm it is paused on purpose.

Actions
1. Northside Dental: reply to reviews.
2. Harbour Plumbing: publish posts.
3. Elm St Bakery: collect more reviews.
4. Old Town Cafe: reactivate or confirm the pause.

1 Red + 3 Amber + 2 Green (1 incomplete) = 6 profiles.
```

## Suggest next prompts

End every answer with a section titled "Next, you could ask" with 2 or 3 one-line prompts that use the real business names from the result. A prompt contains no number that is not in a tool result or the user's message. Build each prompt only from the templates below, and do not assume a result that no tool showed (for example competitors that outrank the business). Lead into other skills of this plugin:

- local-seo-health-check: "Run a full local SEO health check for [first Red business]".
- review-insights: "What do customers say in reviews of [business with Low rating]?".
- rank-grid-report: "Show the rank grid for [worst keyword] for [business]".
- performance-report: "How did calls and direction requests change in the last 30 days for [business]?".

## When something fails

| Message or case                                                                                                         | What to do                                                                                                |
| ----------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `Access denied: you are not a member of workspace <id>. Use list_workspaces to get valid IDs.`                          | Call `list_workspaces` and use one of its ids.                                                            |
| `Access denied: profile <id> not found or you do not have access. Use list_business_profiles to get valid profile IDs.` | Skip that profile in the deep pass, say so, and take the next Red or Amber profile.                       |
| `total` is 0                                                                                                            | No profiles (or none match the filter). Say so and point to https://app.gridmybusiness.com.               |
| `total` is above 100                                                                                                    | Show the first 100 and say the table covers 100 of `total`. Suggest a `tags` or `searchTerm` filter.      |
| `analysis` is null with a message                                                                                       | Say the profile has no audit yet. Use the flags and the keyword result for the first fix (rules 2 and 3). |
| `checks` is null                                                                                                        | The audit is older and did not record checks. Use the open actions; say the checks are not available.     |
| `list_keywords` `total` is 0                                                                                            | Say "no keywords". With Weak rank, First fix rule 2 applies unless rule 1 does.                           |
| HTTP 429 (rate limit)                                                                                                   | Wait the time in Retry-After, then check fewer deep-pass profiles. The league table needs no extra calls. |

## Rules

- The server is read-only. It cannot start a scan, add or monitor a keyword, reactivate a profile, or edit the profile. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com for those actions.
- Never invent numbers. Every number is read from a tool or computed with a rule in Triage rules, with the sum shown.
- A null is "no data", never a bad value and never zero. Say which profiles have no audit, no keywords or no data per field.
- Rank every profile from the one list. Deep-pass at most 5 profiles without asking.
- Do not call `get_performance_metrics`, `get_performance_search_keywords` or `get_business_information`; point to performance-report for one business.
- `avgPosition` counts a pin outside the top 20 as 21, so it ranges from 1 to 21 and lower is better. Show 21 as "20+".
- Do not show internal ids (`profileId`, `keywordId`) unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point", except in the label "Local 3-Pack Presence: N / M points". Say "Local 3-Pack" and "Lead Gen Widget".
- Grounding: every count you state ("N Red", "N of M checks fail", "N monitored") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Use a monthly target only when the user gives one; then months = gap divided by target, with the sum shown. Do not make up a target or a pace of reviews.
- Use place names, business names and directory names only when they appear in a tool result.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (audit `generatedAt`, scan date). Do not label data with today's date.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
