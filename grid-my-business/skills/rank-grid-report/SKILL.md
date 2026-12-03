---
name: rank-grid-report
description: 'Builds a keyword ranking report for a Google Business Profile: average position per keyword, the rank trend over time, and a geo-grid heatmap and map showing the position at every pin around the business, with the weak pins and the top performers who win there. Use when someone asks how they rank for a keyword, where they rank on the map, to show my rank grid, local rank tracker results, which areas I am weak in, why am I not in the Local 3-Pack, who beats me in a part of town, or whether rankings improved this month.'
---

# Rank grid report

## Overview

This skill turns the keyword scans of one business into a rank report: a keyword table, a trend line, an N x N grid of pins drawn as a heatmap (and as a real map when the host can show one), and the top performers that win the weak pins. Google Business Profile itself cannot show this. It uses tools of the Grid My Business MCP server.

## Before you start

1. If the conversation already has a workspaceId and profileId, reuse them.
2. Otherwise call `list_workspaces`. If there is more than one workspace, ask which one. Then call `list_business_profiles` with that `workspaceId` and match the business by name (use `searchTerm`). If several profiles match, ask which one.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in, then stop.
4. Note the keyword the user named, if any. If they named none, you will pick the keywords in step 1.

## Workflow

1. Call `list_keywords` with `profileId` and `sortBy` set to `lastScanned`. Read `keywordId`, `keyword`, `avgPosition`, `monitored`, `lastScanned`, `gridSize`, `distance`, `distanceUnit`, and `total`.
   - If the user named a keyword, filter with `searchTerm`. If none was named, take the 5 most recently scanned monitored keywords. Do not loop over more than 5 keywords without asking.
   - One keyword text can have several `keywordId` values, because each grid configuration (`gridSize`, `distance`, `distanceUnit`) gets its own id. If you see the same `keyword` with different configs, list them as "keyword, 7 x 7 at 5 km" and ask which one to use. Default to the config with the newest `lastScanned`. Never merge ids silently. In the keyword tools `distanceUnit` is a number: 0 means km and 1 means miles.
   - If `total` is 0, say there are no tracked keywords yet and point to https://app.gridmybusiness.com to add one. Stop.
2. Call `get_keyword_ranking_history` with `profileId` and a `startDate` and `endDate` that cover the last 30 days (the default window is only 5 days, so always set the dates; maximum 365 days). Match each entry by keyword text to the list from step 1, but only for a keyword text with one configuration: the history entries have no `keywordId`, `gridSize` or `distance`, so for a text with more than one config do not use the history; say the trend is ambiguous, or compare older scans with `get_keyword_grid` on earlier `date`s. Read `rankHistory` as `{date, rank}`. `rank` is the average over all pins, rounded to a whole number (lower is better, `null` means no data). Scans before 2026 can show values above 21; treat them as 20+. Work out the first value, the last value, the best day, and the direction of change.
3. Pick the scan date for the grid. Take `lastScannedDate` from `list_keywords` and use it as `date`. It is already a UTC day (YYYY-MM-DD), so do not convert `lastScanned` yourself. If that returns `No scan found`, or `lastScannedDate` is null, use the latest `date` in the `rankHistory` of that keyword. To compare with an earlier scan, use an older `date` from the `rankHistory` of step 2. If the user gives a date, use it.
4. Call `get_keyword_grid` with `profileId`, `keywordId`, `date`, and `competitorsPerPin` set to 0 for the first pass. For a grid of up to 25 pins you may set it to 3 on the first pass instead, and then the detail calls of step 6 are optional. Read `scan` (`scanDate`, `keyword`, `gridSize`, `distance`, `distanceUnit`), `summary` (`completed`, `totalPins`, `pinsWithResults`, `rankedPins`, `top3Pins`, `local3PackScannedPins`, `local3PackPins`, `averageRank`), and `pins` (`row`, `col`, `lat`, `lng`, `rank`, `hasResults`, `local3PackPosition`). Report `averageRank` as the Average Position. Report Local 3-Pack Presence as `local3PackPins` / `local3PackScannedPins`, written "N / M points", when `local3PackScannedPins` is above 0; otherwise report `top3Pins` / `totalPins` with the note "Rank 1 to 3". If `summary.completed` is false, the scan is still running or failed: say the grid is incomplete, and do not read a null `rank` as "20+" (a pin with `hasResults` false has no results yet and also has a null `rank`). `row` and `col` are present only when the grid is complete; without them place pins by `lat` and `lng`. For a before and after comparison, call it a second time with the earlier `date` and compare pin by pin on `row` and `col`.
5. Find the weak pins from `pins`: pins with `rank` null ("20+", only when `summary.completed` is true), then pins with rank 11 to 20. Group neighbours into zones by position (for example "the whole east edge" or "the north-west corner"). Use row 0 as north and col 0 as west. Note the strongest zone too, which is usually near the centre pin where the business sits.
6. Find who wins the weak zone. Pick the 1 or 2 worst pins and call `get_keyword_detail` with `profileId`, `keywordId`, `date`, `coordinate` set to `[row, col]` of the pin, and `limit` 5. Read `topPerformers` (`name`, `averageRank`, `rating`, `reviewCount`) and `insights.gapAnalysis`, `insights.competitiveStrengths`, `insights.actionItems` (`label`, `description`, `impact`). A coordinate call is a single pin, so averageRank is that pin's position. Name the pin "Coordinate N" with N = `row` x `gridSize` + `col` + 1 (row and col are zero-indexed) when `row` and `col` exist. Write its position as "Position: #3", or "Position: 20+" when it is outside the top 20. Where the grid result has `local3PackPosition` for that pin, write "Position: #3 · Local 3-Pack: #2"; when it is null write "Local 3-Pack: -"; when the field is absent leave the Local 3-Pack part out. Never run it for more than 3 pins in one answer.
   - Optional: call `get_keyword_grid` again with `competitorsPerPin` set to 3 (a large grid returns fewer per pin; the `competitorsPerPin` field of the result gives the number used) to read `competitors` (`rank`, `name`, `rating`, `reviewCount`) for every pin in one call. Use this when the user wants a full competitor map instead of single pins.
7. Compare, diagnose, recommend. Compare the grid with the history trend and with the rest of the keywords. Then pick the likely cause and a concrete action:
   - Strong centre and weak edges: the business is likely relevant but far from the searcher. Suggest service-area pages, location-specific posts, and reviews that mention the area names. Use area names only from the profile address or the results.
   - Weak everywhere while top performers have more reviews or a higher rating: compare `rating` and `reviewCount` of the `topPerformers` with the business and set a review target worked out from a named rival's review count, with the calculation shown. If a rival with fewer or equal reviews wins a pin, say review count does not explain that pin.
   - Good history but a bad grid (or the reverse): say which one is current. The grid is one scan day, the history is a daily average.
   - Rank fell between two scans: name the date it changed and the pins that lost rank.
     Use the `actionItems` of step 6 as extra actions, with their `label`, and mark them as coming from the scan analysis.

## Present the results

Prefer a visual when the host can render one: an interactive artifact, inline widget/canvas, or chart tool if available; otherwise a Mermaid/markdown table fallback. In a plain terminal use a compact table and an emoji/ASCII grid. Never rely on the visual alone: state the key numbers in text too.

Hosts that support MCP Apps (such as Claude on the web and desktop, and ChatGPT) show an interactive rank grid under each `get_keyword_grid` call. If the host already shows that grid, do not draw the heatmap or the map again for that scan. Still state the key numbers in text (Average Position, Local 3-Pack Presence, ranked pins, and whether the scan is complete), and continue with the weak zones, the top performers and the actions. A plain terminal shows no grid, so draw the terminal fallback grid there.

Use these charts:

- History: a line chart of `rank` by date. Put the Y axis in reverse (1 at the top, 21 at the bottom), because lower is better. One line per keyword, max 5.
- Keyword comparison: a horizontal bar chart of `avgPosition` per keyword.
- Grid: the N x N heatmap below, and a map when the host can show HTML.

Pin colours (use the same everywhere): a gradient from green at rank 1 through yellow and orange to red at rank 10; ranks 11 to 20 and `null` with `hasResults` true use the same red with the label "20+"; `hasResults` false is grey with the label "–". Read each pin's `state`: show a `failed` pin as "!" (the scan of that pin failed), a `no_results` pin as "-" (Google returned nothing there) and a `pending` pin as "..."; none of these is a rank and none counts as 20+.

### Draw the N x N heatmap

1. Read `gridSize` as N. Build N rows and N columns from the `pins` array. Place each pin by its own `row` and `col`, never by its position in the array. Row 0 is the top (north) and col 0 is the left (west).
2. Each cell shows the `rank` number, or "20+" when `rank` is null, filled with the pin colour. Mark the centre cell (row and col equal to (N-1)/2 when N is odd) with a ring or border, because the business sits there.
3. Add a legend (the colour bands), a north arrow or the words "N at top", the `scanDate`, the keyword, and the scan distance as `distance` with `distanceUnit`.
4. In an artifact or HTML widget, use a CSS grid with `grid-template-columns: repeat(N, 1fr)`, one square per cell, text centred, colours as above, readable in light and dark mode. Do not use external libraries for the heatmap.

### Draw the map (when the host can render HTML)

1. Build one HTML artifact with Leaflet (a pinned, specific version from cdnjs.cloudflare.com or jsdelivr) and OpenStreetMap tiles (`https://tile.openstreetmap.org/{z}/{x}/{y}.png`, with the attribution "OpenStreetMap contributors").
2. For each pin, add a `L.circleMarker([lat, lng])` filled with the pin colour and a permanent tooltip with the `rank` (or "20+"). Use the real `lat` and `lng` of every pin. Call `fitBounds` on all pin coordinates. Show the legend and scan date.
3. External tiles can be blocked by the host. If the map shows grey tiles or the artifact fails to load, say so in one line and fall back to the heatmap above. The heatmap is always the primary grid view, so show it first or alongside.
4. Put the numbers in the page too (Average Position, Local 3-Pack Presence) so the page works without tiles.

### Terminal fallback grid

In a plain terminal print one row per grid row, north at the top. Use a colour square and the rank:

```
        W ------------- E
N   🟡 6  🟢 3  🟢 2  🟢 3  🟡 5
|   🟡 8  🟢 2  🟢 1  🟢 2  🟡 7
|   🟠 11 🟡 4  🟢 3  🟡 4  🟠 12
|   🟠 12 🟡 6  🟢 3  🟡 5  🟠 14
S   🔴 20+ 🟠 13 🟡 9  🟠 15 🔴 20+
```

Legend: 🟢 1-3, 🟡 4-10, 🟠 11-20, 🔴 20+ (not in the top 20). Without emoji support, use letters: G, Y, O, R.

### Answer layout (worked example)

Every value below is an EXAMPLE, not real data.

```
Rank report: "plumber near me" for Example Plumbing (EXAMPLE VALUES)
Scan date: 2026-11-28. History window: 2026-10-29 to 2026-11-28.

Average Position: 6.4 (lower is better, 21 means not found in the top 20).
Local 3-Pack Presence: 9 / 25 points (36%). Ranked in the top 20 at 21 of 25 pins.
Trend: 8 on 2026-10-29, 6 on 2026-11-28 (better by 2; history ranks are rounded).

[heatmap or map]

Weak zone: the east edge (4 pins, Position: #14 to 20+). Strongest zone: the centre.
Top Performers there: Sample Pipe Co (Position: #1, 4.8 stars, 310 reviews) versus your 4.5 stars, 96 reviews.

Actions
1. Gap to Sample Pipe Co: 310 - 96 = 214 reviews. Tell me how many reviews a month you expect, and I will work out the months.
2. Add a service-area page for the area names in your address.
3. Re-check this grid after 2 to 4 weeks.

Next, you could ask
- "Compare Example Plumbing with Sample Pipe Co"
- "Show how my performance changed this month"
- "Run a full local SEO health check for Example Plumbing"
```

## Suggest next prompts

End every answer with a section titled "Next, you could ask" with 2 or 3 one-line prompts that use the real business, keyword, and competitor names from the result. Lead into other skills of this plugin, for example:

- competitor-analysis: "Compare [business] with [top performer in the weak zone]".
- performance-report: "How did calls and direction requests change in the last 30 days for [business]?".
- local-seo-health-check: "Run a full local SEO health check for [business]".

## When something fails

| Message or case                                                                                                         | What to do                                                                                                                               |
| ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `Access denied: profile <id> not found or you do not have access. Use list_business_profiles to get valid profile IDs.` | Call `list_business_profiles` again and pick a valid profile.                                                                            |
| `Access denied: you are not a member of workspace <id>. Use list_workspaces to get valid IDs.`                          | Call `list_workspaces` and use one of its ids.                                                                                           |
| `Keyword \`<id>\` not found for this profile. Use \`list_keywords\` to see available keywords.`                         | Call `list_keywords` again. The scan may be older than the plan history window.                                                          |
| `No scan found for keyword on \`<date>\`.`                                                                              | Use `lastScannedDate` from `list_keywords` or a date from `rankHistory`. Dates are UTC days.                                             |
| `Profile does not have a Google place_id; coordinate ranking is unavailable.`                                           | Say the pin detail needs a Google-linked place and show the keyword table and trend only.                                                |
| `Coordinate \`(r, c)\` is outside the \`gridSize×gridSize\` grid.`                                                      | Use row and col between 0 and N-1.                                                                                                       |
| `Invalid date format` or `startDate must be on or before endDate` or `Date range cannot exceed 365 days (got N)`        | Fix the dates (YYYY-MM-DD, max 365 days).                                                                                                |
| `rankHistory` empty, or `rankings` empty with a message                                                                 | The profile has no place id or no scans in the window. Widen the dates or say there is no history.                                       |
| HTTP 429 (rate limit)                                                                                                   | Wait the time in Retry-After. Free plans allow 30 calls per minute and 500 per day. Use fewer keywords and set `competitorsPerPin` to 0. |
| Grid has many `rank` null pins and `summary.completed` is true                                                          | This is real: the business is outside the top 20 there. Do not treat it as an error.                                                     |
| `summary.completed` is false                                                                                            | The scan is incomplete. Say so, use only `pinsWithResults` pins, or pick an earlier `date` with a complete scan.                         |

## Rules

- The server is read-only. It cannot start a scan, add a keyword, or edit the profile. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com for those actions.
- Never invent numbers. Give the scan date or the date range for every number.
- When `summary.completed` is true, `rank` null and the value 21 mean "not found in the top 20". Show "20+".
- `averageRank` and `avgPosition` count a pin with results but no rank as 21 and leave out pins without results, so they range from 1 to 21 and lower is better.
- State a pin count only as "rank 1 at N pins" or "top 3 at N pins" from a pin-by-pin tally. Do not blame one factor (distance, reviews, relevance) over another as fact.
- Keep tool calls low. Maximum 5 keywords, maximum 3 single-pin detail calls per answer.
- Do not show internal ids (`keywordId`, `scanId`, `placeId`) unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point", except in the label "Local 3-Pack Presence: N / M points". Say "Local 3-Pack".
- Place pins by `row` and `col`, never by array order. Row 0 is north, col 0 is west.
- Grounding: every count you state ("N of M pins", "N reviews") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Use a monthly target only when the user gives one (gap divided by monthly target = months); do not make up a target or a pace of reviews.
- The summary lines are Average Position and Local 3-Pack Presence, like the widget. Do not add a "Ranked pins" line.
- Use place names, business names and directory names only when they appear in a tool result.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, analysis date, profile `updatedAt`). Do not label data with today's date.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
