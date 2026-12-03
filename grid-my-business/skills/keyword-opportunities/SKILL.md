---
name: keyword-opportunities
description: 'Finds where a Google Business Profile should spend its local SEO effort: tracked keywords that are close to the Local 3-Pack (striking distance), keywords that already win, keywords where the business is not visible, and the search terms people use on Google to find the business that are not tracked yet. Ranks each list by a stated rule and ends with 3 to 5 concrete next steps. Use when someone asks where should I focus, which keywords should I work on, what are my quick wins, which keywords are almost in the top 3, what am I close to ranking for, what keywords am I missing, what should I track next, which search terms am I not tracking, or where is the low-hanging fruit.'
---

# Keyword opportunities

## Overview

This skill answers "where should I spend effort?" for one business. Part 1 sorts the tracked keywords by the latest scan and finds the ones that are close to the Local 3-Pack. Part 2 compares the search terms that showed the business on Google with the tracked keywords and finds the demand that is not tracked yet. Every number comes from a tool result or from a rule written below. It uses tools of the Grid My Business MCP server and 2 to 8 tool calls (2 more when the ids are not known yet).

## Before you start

1. If the conversation already has a workspaceId and profileId, reuse them.
2. Otherwise call `list_workspaces`. If there is more than one workspace, ask which one. Then call `list_business_profiles` with that `workspaceId` and match the business by name (use `searchTerm`). If several profiles match, ask which one.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in, then stop.
4. Note the business `name` from `list_business_profiles` (call it once with `searchTerm` if the conversation does not have it). Part 2 uses it to find searches for the business name.

## Workflow

Chain the steps; do not stop after one call. If a step fails, note it and continue with the other part.

1. Call `list_keywords` with `profileId`, `sortBy` set to `lastScanned` and `pageLimit` 50 (the default is only 10). Read `keyword`, `keywordId`, `avgPosition`, `monitored`, `lastScannedDate`, `gridSize`, `distance`, `distanceUnit` and `total`.
   - `avgPosition` is the average position of the latest scan only, over the pins with results, where a pin outside the top 20 counts as 21.
   - One keyword text can have several `keywordId` values (one per grid). Treat each `keywordId` as its own row and name its grid, for example "7 x 7 at 5 km". `distanceUnit` is a number: 0 means km and 1 means miles.
   - If `total` is above 50, check only the 50 most recently scanned and say "50 of [total] keywords checked". Do not page further without asking.
   - If `total` is 0, there are no tracked keywords: skip to step 3, and say every search term is untracked.
2. Put every listed keyword into one bucket with the Bucket rules below. For the striking distance candidates (at most 5), call `get_keyword_grid` with `profileId`, `keywordId`, `date` = `lastScannedDate` and `competitorsPerPin` 0. Read `summary.completed`, `summary.totalPins`, `summary.rankedPins`, `summary.top3Pins`, `summary.local3PackScannedPins`, `summary.local3PackPins` and `summary.averageRank`. Then place the keyword again by its grid values.
3. Work out the last 3 full months. `END` is the last day of the month before today's month. `START` is the first day of the month two months before the month of `END`. On 2026-12-03 that is `START` 2026-09-01 and `END` 2026-11-30. Call `get_performance_search_keywords` with `profileId`, `startDate` = `START` and `endDate` = `END`. Read `keywords` (`keyword`, `impressions`, sorted by impressions, up to about 100 terms), `total` and `syncWarning`.
   - If `keywords` is empty and `syncWarning` is null, Google may not have published the last month yet. Retry once with each date one month earlier (2026-08-01 to 2026-10-31 in the example).
   - Each `impressions` value is Google's count of unique users per month, added up over the months in the range. It is not the number of times the profile was shown, and not search volume. Always write the period next to it.
   - Google may not have finished the last month in the first days of a new month. When today is before the 10th, add "(the latest month may be incomplete)" after the period.
4. Compare the search terms with the tracked keyword texts using the Match rules below. Then pick the next steps.

Setup is 0 to 2 calls, step 1 is 1 call, step 2 is 0 to 5 calls and step 3 is 1 or 2 calls, so 2 to 8 calls, or 4 to 10 with setup.

## Opportunity rules

Use only these rules. Write the rule or the sum next to every number you show. Show 21 as "20+".

**Bucket rules (one bucket per `keywordId`)**

| Bucket                    | Rule                                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------------------- |
| No results in latest scan | `lastScannedDate` is null, or `avgPosition` is null (scan still running, failed, or never run).   |
| Already winning           | `avgPosition` is 3 or better (3 or lower).                                                        |
| Close to the Local 3-Pack | `avgPosition` is above 3 and at most 10, and the grid of step 2 has `summary.completed` true.     |
| Close, scan incomplete    | Close by `avgPosition`, but the grid has `summary.completed` false. Its null ranks are not "20+". |
| Close, not checked        | Close by `avgPosition`, but not among the 5 grid checks. List it by `avgPosition` only.           |
| Further out               | `avgPosition` is above 10 and below 21.                                                           |
| Not visible               | `avgPosition` is 21: outside the top 20 at every pin with results in the latest scan.             |

- Bucket on the raw `avgPosition`. Show it rounded to 2 decimals, the same as `summary.averageRank`. Example: 14.1836 shows as 14.18; 10.004 is Further out (raw value above 10), even though it shows as 10.00.
- Striking distance candidates are the keywords with `avgPosition` above 3 and at most 10. Grid-check the 5 with the lowest `avgPosition` (closest to 3); on a tie, the newer `lastScannedDate` first.
- After the grid call, use `summary.averageRank` (2 decimals) instead of `avgPosition`. If it now falls in another bucket, move the keyword there.
- Rank the Close to the 3-Pack rows by `summary.averageRank` from low to high. On a tie, more `summary.top3Pins` first, then the newer scan date.
- The bucket counts must add up to the number of keywords checked. Show the sum, for example "8 keywords: 3 close + 1 winning + 2 further out + 1 not visible + 1 no results in the latest scan".
- An average position of 3 or better is not the Local 3-Pack at every pin. For a close keyword, Local 3-Pack Presence is `summary.local3PackPins` / `summary.local3PackScannedPins`, written "N / M points", when `summary.local3PackScannedPins` is above 0; otherwise it is `summary.top3Pins` / `summary.totalPins` with the note "Rank 1 to 3".

**Match rules (search term against tracked keyword texts)**

- Normalise both sides: trim the spaces at the start and end, and change to lower case.
- Apply the statuses in this order and stop at the first match: Tracked, Your name, Similar, Not tracked.
- Tracked: the normalised term equals a normalised tracked keyword text. Leave it out of the table. Count exact matches over all returned terms: "N of [total] search terms match a tracked keyword exactly".
- Your name: the normalised term contains the normalised business `name`, or the normalised `name` contains the whole term and the term has 2 or more words. Example: business "cake therapy house bakery" and term "cake therapy house" give Your name. These are people who already know the business. Show the row, but never suggest tracking it.
- Similar: every word of the normalised tracked keyword appears as a whole word in the normalised search term (split on spaces), and the term has more words. Tracked "plumber" and term "emergency plumber" are similar; "spa" and "spanish restaurant" are not. If the search term is shorter or broader than every tracked keyword, it is Not tracked (term "plumber" against tracked "emergency plumber"). Write "similar to [tracked keyword]".
- Not tracked: all other terms.
- The table takes the first 10 terms that are not Tracked, in the order of the tool result. Never skip a term, also not to show a Your name row; a Your name term inside those 10 is shown with its status.
- Impressions are not search volume. A value can be Google's privacy threshold. When it is, the real count is below that number, not above it. The tool does not mark which values are thresholds, so never write "at least N" and never treat a small value as exact. Write under the table: "Small values can be Google's privacy threshold: the real count is lower than the number shown." Write only that one sentence under the table. Do not guess which value is the threshold, and do not repeat the definition of impressions.

## Present the results

In a plain terminal use compact markdown tables. When the host can render one, a horizontal bar chart of the untracked terms by impressions helps; never rely on the visual alone.

Layout: 1. The answer in two lines, with no title or heading above them: the best close keyword (Average Position, Local 3-Pack Presence) and the first search term in tool order with status Not tracked (impressions, period). If none exists, use the first Similar term and write "similar to [tracked keyword]". Name only one term. 2. The bucket sum line. 3. Close to the Local 3-Pack table. 4. One line each, skipped when empty: Already winning; Close, scan incomplete; Close, not checked (by list average only); Further out; Not visible; No results in the latest scan. In these one-line lists, give each `keywordId` its full grid as "[size] x [size] at [distance] [unit]", for example "pipe repair" 15.33 (3 x 3 at 1 km), 17.00 (9 x 9 at 1 km). Give each line its scan date: the `lastScannedDate` of its rows, or the oldest to newest date when they differ, for example "Further out (scans 2026-10-02 to 2026-11-25)". 5. Untracked searches table. 6. Next steps (3 to 5). 7. Next prompts.

Worked example (EXAMPLE VALUES, not real data):

```
Best chance: "emergency plumber" has an Average Position of 4.12 and a Local 3-Pack Presence of 18 / 49 points.
Biggest gap: "plumber open now" has 1,240 impressions in Sep to Nov 2026 (Google's monthly counts added up) and is not tracked.

8 keywords checked: 3 close + 1 winning + 2 further out + 1 not visible + 1 no results in the latest scan = 8.

Close to the Local 3-Pack (average position above 3 and at most 10, complete scans)
| Keyword (grid)                     | Average Position | Local 3-Pack Presence | Scan date  |
| "emergency plumber" (7 x 7, 5 km)  | 4.12             | 18 / 49 points        | 2026-11-28 |
| "water heater repair" (5 x 5, 3 km)| 5.60             | 9 / 25 points         | 2026-11-27 |
| "drain cleaning" (5 x 5, 3 km)     | 8.36             | 4 / 25 points         | 2026-11-20 |

Already winning: "plumber" (7 x 7 at 5 km), average position 2.30 on 2026-11-28.
Further out (scans 2026-10-02 to 2026-11-25): "boiler installation" 14.20 (5 x 5 at 3 km), "pipe repair" 17.80 (7 x 7 at 5 km).
Not visible: "gas engineer" (5 x 5 at 3 km, 20+ at every pin with results, 2026-11-15).
No results in the latest scan: "leak detection".

Untracked searches, 2026-09-01 to 2026-11-30 (2 of 87 search terms match a tracked keyword exactly)
| Search term                  | Impressions (Sep to Nov 2026) | Status                           |
| plumber open now             | 1,240                         | not tracked                      |
| example plumbing             | 590                           | your name                        |
| emergency plumber near me    | 310                           | similar to "emergency plumber"   |
| boiler repair                | 15                            | not tracked                      |
Small values can be Google's privacy threshold: the real count is lower than the number shown.

Next steps
1. Open the rank grid for "emergency plumber" and work on the pins outside the Local 3-Pack (31 = 49 - 18).
2. Add "plumber open now" as a keyword in the app and scan it: 1,240 impressions (Sep to Nov 2026) and no rank data.
3. Turn on monitoring for "water heater repair" (monitored is off), so scans run on a schedule.
4. Check that "gas engineer" matches your categories and services; it is 20+ at every pin with results in the 2026-11-15 scan.
```

Next steps rules: give 3 to 5, each tied to one row above. Use this order: the top close keyword (pins outside the Local 3-Pack = M minus N of its Local 3-Pack Presence, with the sum), the untracked term with the most impressions that is not "your name", monitoring for a close keyword whose `monitored` is false, a not visible keyword (check relevance or stop tracking it), then the Similar term with the most impressions (take the first one in tool order on a tie): suggest adding it as a new keyword next to the tracked one. Never suggest removing or replacing a tracked keyword because of a Similar match. Write a not visible step as a check, for example: Check if "plumbr" is still relevant; it is likely a misspelling of "plumber". Do not say "remove" or state the cause as fact. When a step gives impressions, write the period with them, for example "38 impressions, Sep to Nov 2026". Skip a step that has no row. Adding a keyword, scanning and monitoring happen in https://app.gridmybusiness.com; this server cannot do them. After the next steps write only that one read-only pointer line and then the next prompts; no other sentence (for example about the age of a scan).

## Suggest next prompts

End every answer with a section titled "Next, you could ask" with 2 or 3 one-line prompts that use the real business and keyword names from the result. A prompt contains no number that is not in a tool result or the user's message. Lead into other skills of this plugin, for example:

- rank-grid-report: "Show the rank grid for [top close keyword] for [business]".
- ranking-forecast: "How long until [business] reaches the top 3 for [top close keyword]?".
- competitor-analysis: "Who beats [business] for [top close keyword]?".
- performance-report: "How did calls and direction requests change last month for [business]?".

## When something fails

| Message or case                                                                                                         | What to do                                                                                                                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Access denied: profile <id> not found or you do not have access. Use list_business_profiles to get valid profile IDs.` | Call `list_business_profiles` again and pick a valid profile.                                                                                                                                                                |
| `Access denied: you are not a member of workspace <id>. Use list_workspaces to get valid IDs.`                          | Call `list_workspaces` and use one of its ids.                                                                                                                                                                               |
| `This business profile is not connected to Google, so performance data is unavailable. Connect it in Grid My Business.` | Skip Part 2. Say the search terms need a Google-connected profile and give Part 1 only.                                                                                                                                      |
| `Google is not responding right now. Try again in a minute.`                                                            | Give Part 1 and say the search terms are not available now.                                                                                                                                                                  |
| `syncWarning` is not null                                                                                               | Show its `message`. Say the list may be empty or old, and suggest reconnecting in https://app.gridmybusiness.com.                                                                                                            |
| `keywords` empty after the retry                                                                                        | Say Google gave no search terms for those months. Give Part 1 only.                                                                                                                                                          |
| `Profile does not have a Google place_id; coordinate ranking is unavailable.`                                           | Skip the grid calls. Put the candidates in Close, not checked, by `avgPosition` only.                                                                                                                                        |
| `No scan found for keyword on <date>.`                                                                                  | Retry once with the day before `lastScannedDate` (dates are UTC; the scan may have started before midnight UTC). If that also fails, put the keyword in Close, not checked. The scan may be outside the plan's scan history. |
| `Keyword <id> not found for this profile...`                                                                            | Put that keyword in Close, not checked.                                                                                                                                                                                      |
| `Invalid date format`, `startDate must be on or before endDate` or `Date range cannot exceed 365 days (got N)`          | Fix the dates (YYYY-MM-DD, the 3-month rule above).                                                                                                                                                                          |
| `Something went wrong on the Grid My Business side. Try again in a minute.`                                             | Retry that call once, then continue with the other part.                                                                                                                                                                     |
| HTTP 429 (rate limit)                                                                                                   | Wait the time in Retry-After, then check fewer grids.                                                                                                                                                                        |

## Rules

- The server is read-only. It cannot add a keyword, start a scan, turn on monitoring, or edit the profile. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com for those actions.
- Never state search volume, keyword difficulty or competition level. No tool returns them. Impressions are Google's monthly counts of unique users who found the profile with a term, added up; they are not search volume.
- Never invent numbers. Every number is read from a tool or computed with a rule in Opportunity rules, with the sum shown.
- A pin with no results (`hasResults` false) is no data, never zero and never 20+: show a pin with `state` `failed` as "!" and a pin with `state` `no_results` as "-". A pin with results and rank null is outside the top 20 ("20+"). An `avgPosition` or `averageRank` of 21 means 20+ at every pin with results; say "at every pin with results", not "everywhere".
- `avgPosition` and `averageRank` count a pin outside the top 20 as 21, so they range from 1 to 21 and lower is better. Show 21 as "20+".
- Keep tool calls low: at most 5 grid checks (a date retry counts as one), one search terms call plus one retry.
- Do not show internal ids (`keywordId`, `scanId`, `placeId`) unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point" for a grid pin, except in the label "Local 3-Pack Presence: N / M points". Say "Local 3-Pack".
- Grounding: every count you state ("N of M pins", "N keywords") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Do not make up a target or a pace.
- Use place names, business names and directory names only when they appear in a tool result.
- Copy business, keyword and competitor names exactly as the tool returns them.
- For the No results bucket, do not state why there is no data. If you add a reason, write "not scanned yet, or the scan is still running or failed".
- Do not offer extra work the user did not ask for (no "I can also make a page").
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, search term period). Do not label data with today's date.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
