---
name: lead-gen-widget-follow-up
description: "Reviews leads captured by the Lead Gen Widget in Grid My Business, shows who scanned, for which keyword and at what average position, and drafts personalised outreach for each lead from their rank scan. Use when someone asks 'who used my widget', 'show new leads', 'export lead emails', 'follow up with my widget leads', 'draft an email to a lead', 'what did this lead's scan show' or 'new leads since last week'."
---

# Lead Gen Widget follow-up

## Overview

Lists the leads from the Lead Gen Widget, pulls only new ones when the user wants an update, and turns a lead's rank scan into a short personalised outreach draft. Uses tools of the Grid My Business MCP server. Read-only. Drafts only: nothing is sent.

## Before you start

1. Reuse the workspace id already known in the conversation. The widget tools (they say "embed" in their names) take a `workspaceId`, not a profile id.
2. Otherwise call `list_workspaces`. If there is more than one workspace, ask which.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in, then stop.

## Workflow

1. Call `list_embeds` with the `workspaceId`. Read `name`, `status`, `embedId`, `lastUsedAt` and `monthlyCreditLimit`. If the call returns the plan error (see the failure table), the plan of this workspace does not include the Lead Gen Widget: tell the user that it is part of the Scale and Dominate plans and that they can upgrade at https://app.gridmybusiness.com, then stop. Do not call the other Lead Gen Widget tools, and do not offer past leads: they are not available without the plan. If `total` is 0, call `list_embeds` again with `includeDisabled` set to true before you say no widget exists, because leads from disabled widgets still appear in `list_embed_leads`. If there is still none, point to https://app.gridmybusiness.com. Set `includeDisabled` to true when the user asks about old widgets.
2. Decide the mode from the request:
   - Overview or "show leads": call `list_embed_leads` with `workspaceId`, optionally `embedId`, `pageLimit` 50.
   - "New leads since <date>" or a repeat run: pass `since` as an ISO date or datetime. Remember `nextSince` from the answer and offer it as the value to use next time.
   - "Export emails" or "mailing list": call `list_embed_leads` with `emailsOnly` set to true. Read `emails` (`email`, `firstSeenAt`) and `total`. The list is paged like the lead list: when `total` is above the number of emails returned, call again with the next `pageIndex` (`pageLimit` up to 200) and tell the user how many you have listed.
3. For the normal mode, read each lead: `createdAt`, `email`, `embedName`, `businessName`, `keyword`, `rank`, `status`. `rank` is the lead's average position across all grid pins, rounded, from 1 to 21 (the same value as `yourRank`). A pin where the business is not in the top 20 counts as 21, so 21 means not in the top 20 at any pin: show it as 20+. `rank` is `null` only while the scan is not finished (`status` `in_progress`). Count `in_progress` rows separately. `total` counts only leads that have an email.
4. If `total` is larger than the page, call again with `pageIndex` 1, 2, and so on. Stop after 4 pages (200 leads) without asking.
5. Pick the leads to work on. Remove leads whose `status` is not `completed`. Rank the rest: ranks 11 to 21 first (21 = not found, the clearest need), then ranks 4 to 10, then 1 to 3. Within a group, newest `createdAt` first. Ask the user which leads to draft for, or take the top 3.
6. For each chosen lead, call `get_embed_scan_result` with `workspaceId` and the lead's `scanId`. Read `yourRank` (the average position), `keyword`, `businessName`, `googleMapsUrl`, `grid` (`size`, `distance`, `distanceUnit`) and `analysisSummary`. Read the `coordinates` array: each pin has `lat`, `lng`, `position` (the lead's position at that pin; `null` means not in the top 20) and `competitors` (the top 3 by default, each with `rank`, `name`, `reviewCount`). Count the pins where the lead is ranked and where it is not found. State a top performer claim only as a count you tallied from `coordinates[].competitors[]`, for example "in the top 3 at 5 of 9 pins". Pass `competitorsPerPin` (max 20) only when you need more detail. Keep this to 3 scans per run unless the user asks for more.
7. Compare, diagnose, recommend. For each lead write: what the scan showed (average position in plain words, share of pins where the business is not found, top performer if visible), the one most useful point to open with, and a draft message of 4 to 6 lines. Lead with their result and an offer to help, not a hard sell. Mention the grid size and distance so the claim is specific, for example "across a 5 x 5 grid of pins within 3 km".
8. Add a short pipeline view: leads in the period, completed versus `in_progress`, how many have rank 21 (not found), which `keyword` appears most.

## Present the results

Prefer a visual when the host can render one: an interactive artifact, inline widget or canvas, or a chart tool if available; otherwise a Mermaid or markdown table fallback. In a plain terminal use a compact table and an ASCII bar. Never rely on the visual alone: state the key numbers in text too.

- Lead table: columns Date, Lead (email), Business, Keyword, Average Position, Status.
- Leads per day or week: a bar chart. Rank mix (1-3, 4-10, 11-20, 20+): a bar or donut. Colours: 1-3 green, 4-10 amber, 11-20 orange, 20+ dark red.
- Lead emails are personal data. Show them only to the user in this chat. Do not paste them into other tools, search queries or files, and do not send anything. Offer the draft text and let the user send it from their own mail tool.
- Say the date range (`since`) and the number of leads counted.

Worked example (example values only, not real data):

```
Lead Gen Widget: 3 new leads since 2026-11-25 (example values)
| Date       | Lead                  | Business        | Keyword       | Average Position |
|------------|-----------------------|-----------------|---------------|------------------|
| 2026-11-28 | lead1@example.com     | Example Bakery  | bakery        | 20+              |
| 2026-11-27 | lead2@example.com     | Example Salon   | hair salon    | 7                |

Draft for lead1@example.com (nothing has been sent)
Subject: Where Example Bakery shows up for "bakery"
Hi, I saw your scan: on a 5 x 5 grid within 3 km, Example Bakery was not in the
top 20 on most pins. A few quick changes can fix that. Happy to walk you through them.

Next use since = 2026-11-28T09:14:00Z to see only newer leads.
```

## Suggest next prompts

End every answer with a section titled "Next, you could ask" and 2 or 3 one-line prompts that use real names from the result, for example:

- "Draft a second follow-up for <business name> with a different angle."
- "Show the rank grid for <keyword> for <business name>."
- "Draft a shorter follow-up for the leads from <widget name>."

## When something fails

| Error or signal                                                                                | What to do                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `The Lead Gen Widget is not included in the plan of this workspace...`                         | Tell the user the Lead Gen Widget is part of the Scale and Dominate plans and that they can upgrade at https://app.gridmybusiness.com. Stop; show no leads. |
| `Invalid embedId: <id>`                                                                        | Call `list_embeds` and use an `embedId` from it.                                                                                                            |
| `Invalid scanId: <id>`                                                                         | Use a `scanId` from `list_embed_leads`.                                                                                                                     |
| `Scan <id> not found in this workspace. Use list_embed_leads to get valid scan IDs.`           | Check the workspace, then pick a `scanId` from `list_embed_leads`.                                                                                          |
| `Access denied: you are not a member of workspace <id>. Use list_workspaces to get valid IDs.` | Call `list_workspaces` and use one of those.                                                                                                                |
| HTTP 429 Too many requests                                                                     | Wait the time in Retry-After, then draft for fewer leads.                                                                                                   |
| No leads returned                                                                              | Say there are no leads for that period. Check `lastUsedAt` from `list_embeds` and suggest the user checks that the widget is live on their site.            |
| `status` is `in_progress`                                                                      | The scan is not finished. Skip the draft and say to try again later.                                                                                        |

## Rules

- The server is read-only. It cannot send email, create leads or start scans. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com.
- Draft messages only. Never claim to have sent anything. Never contact a lead.
- Treat lead emails as personal data: show them only to the user, keep them out of other tools.
- Never invent numbers. Say the date range and scan date of every number. 20+ means not found in the top 20.
- Keep tool calls low: one `get_embed_scan_result` per chosen lead, at most 3 without asking.
- Do not show internal ids (`scanId`, `embedId`) unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Words: say "pin" and "location", never "point", except in the label "Local 3-Pack Presence: N / M points"; "Local 3-Pack"; "Lead Gen Widget" (the tool names say embed).
- Grounding: every count you state ("N of M pins", "N reviews") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Do not say a target closes a gap unless the numbers prove it (gap divided by monthly target = months).
- Use place names, business names and directory names only when they appear in a tool result.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, analysis date, profile `updatedAt`). Do not label data with today's date.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
