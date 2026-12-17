---
name: review-insights
description: 'Turns the AI review analysis of a business into themes, strengths, pain points, reply templates and a review action plan, and compares the star rating and review count with competitors. Use when someone asks what customers say about their business, what the reviews are about, why the rating is low, what to improve, how to answer negative reviews, or how their reviews compare with competitors. Reply texts are drafts only, because the server is read-only.'
---

# Review insights

## Overview

Reads the cached AI analysis of a business's Google reviews and turns it into a clear picture: what customers praise, what they complain about, how the rating compares with competitors, and what to do next. Uses tools of the Grid My Business MCP server.

## Before you start

1. Reuse the workspaceId and profileId already known in this conversation.
2. Otherwise call `list_workspaces`. If there is more than one workspace, ask which one. Then call `list_business_profiles` with that workspaceId and match the business by name. If several profiles match, ask which one.
3. If no Grid My Business tools are available, tell the user to connect the Grid My Business connector and sign in, then stop.

## Workflow

1. Call `get_reviews_analysis` with `profileId`. If it returns `analysis` as `null` with a `message`, no analysis is cached yet: tell the user, quote the message, say the analysis is created in https://app.gridmybusiness.com, and still continue with steps 3 and 4 using the rating data.
2. Read `generatedAt` and say how old the analysis is. Then read what is present inside `analysis`: `sentiment` (positive, neutral and negative as percentages), `topics` (a list of `{topic, quotes}`), `customerSegments` (a list of `{segmentName, percentage, characteristics}`), `strengths` and `painPoints` (lists of strings) and `aspects` (scores out of 5 for quality, service, value, experience and trust). Use the labels, percentages and quotes that are there, and say "not provided" for a field that is missing or empty. Never fill gaps with guesses.
3. Call `get_business_profile` with `profileId`. Read `rating` and `totalReviews` for the business.
4. Call `list_competitors` with `profileId` (the default shows monitored competitors only; use `pageLimit` up to 10). Read `name`, `rating` and `totalReviews` for each. Build a comparison of rating and review volume. When you compute an average, use only competitors with a non-null `avgPosition.last30Days`, and name the ones left out. If there are no competitors, say so and skip the comparison.
5. Group the findings into themes. Use `topics` as the base, then place each item from `strengths` and `painPoints` under a theme (for example service, price, wait time, cleanliness, staff, quality). Note how often a theme appears if the data gives counts. If it does not, do not count.
6. Draft reply templates. Write one template for the most common pain point and one for a typical positive review. Keep each under 80 words, polite, specific, with a placeholder for the reviewer name, a placeholder for the detail they mentioned and a placeholder for the action taken, such as [what we changed]. Label them clearly as drafts. The server is read-only, so nothing can be posted: the user must copy them into Google or https://app.gridmybusiness.com.
7. Compare, diagnose, recommend. Decide from the data:
   - Rating below the competitor average: name the top pain point as the first fix and give one concrete action (for example change a process, train staff, post a notice).
   - Rating above the competitor average but fewer reviews: the gap is volume. Recommend a review request routine: ask every customer right after the visit, with a short link or QR code.
   - A strength that competitors lack: recommend using it in the profile description, photos and replies.
   - A pain point that repeats: recommend a public reply to the review, and a fix at the source.
   - Offer a 30-day action plan with 3 to 5 steps, each with an owner role and a measure (for example "average rating from 4.1 to 4.3").

## Present the results

Prefer a visual when the host can render one: an interactive artifact, inline widget/canvas, or chart tool if available; otherwise a Mermaid/markdown table fallback. In a plain terminal use a compact table and an emoji/ASCII grid. Never rely on the visual alone: state the key numbers in text too.

Use these charts:

- Bar chart comparing the rating of the business with each competitor (add review count as a label).
- Horizontal bar chart of themes, one bar per theme, split into praise and complaint when the data allows it. Use counts only if the analysis has them.
- A stacked bar of `sentiment` (positive, neutral, negative percentages). If it is missing, show it as text.

Always say when the analysis was generated (`generatedAt`) and that rating figures are as of the profile data. Show the reply templates in a quote block with the word "Draft" in the title.

### Worked example (example values only, not real data)

> **Example Cafe review insights (analysis generated 2026-11-20, example values)**
>
> Rating 4.2 from 310 reviews. Competitors: Harbour Cafe 4.5 (820), Bean Corner 4.0 (150).
>
> - Strengths: friendly staff, good coffee.
> - Pain points: slow service at lunch, small seating area.
> - Sentiment: 70% positive, 20% neutral, 10% negative.
>
> **Draft reply for a slow-service review** (draft only, copy it yourself):
> "Hi [name], thank you for your feedback about [detail]. We are sorry you waited. We have [what we changed] and would like to make it right. Please ask for the manager on your next visit."
>
> Plan: 1) fix the lunch wait, 2) reply to the last 5 slow-service reviews, 3) ask every customer for a review, with a goal of 10 a week. Goal: about 40 new reviews in 30 days (10 a week x about 4 weeks), so about 350 reviews.

## Suggest next prompts

End every answer with a section titled "Next, you could ask" and 2 to 3 one-line prompts that use real names from the result, for example:

- "How does Example Cafe compare with Harbour Cafe on rankings and ratings?" (leads to competitor-analysis)
- "Run a full local SEO health check for Example Cafe" (leads to local-seo-health-check)
- "Show how Example Cafe performed on Google over the last 3 months" (leads to performance-report)

## When something fails

| Message or symptom                                                   | What to do                                                                                                                                       |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `analysis` is `null` with a `message`                                | No cached review analysis yet. Say so, continue with rating data, and point to https://app.gridmybusiness.com.                                   |
| `Access denied: profile <id> not found or you do not have access...` | Call `list_business_profiles` again and pick a valid profile.                                                                                    |
| A field inside `analysis` is missing or empty                        | Say "not provided" for that part. Do not guess.                                                                                                  |
| `list_competitors` returns an empty list                             | Skip the competitor comparison and say no monitored competitors exist.                                                                           |
| HTTP 429                                                             | Wait the time in Retry-After. If the message names the day window, stop and tell the user the daily limit (Free 500, paid 10,000 calls per day). |

## Rules

- The server is read-only. It cannot post or edit replies, and it does not return a review list, only short quotes inside `topics`. Reply templates are drafts for the user to post. Say so in plain words ("I can only read your data here"), never "server", and point to https://app.gridmybusiness.com.
- Never invent numbers, quotes or reviewer names. Use only what the analysis and profile data contain.
- State when the analysis was generated, and the date of the rating data you used (the profile `updatedAt`, not today's date).
- Do not loop tool calls. This workflow needs 3 calls once the workspaceId and profileId are known (5 if you must look them up).
- Do not show internal ids unless asked. Never write a tool name or a field name in the answer; say it in plain words.
- Say "pin" and "location", never "point", except in the label "Local 3-Pack Presence: N / M points". Say "Local 3-Pack".
- Grounding: every count you state ("N of M pins", "N reviews") must be a tally you can list from the tool result. Recount before you write it.
- Show the calculation for any target or forecast. Do not say a target closes a gap unless the numbers prove it (gap divided by monthly target = months).
- Use place names, business names and directory names only when they appear in a tool result.
- Say "likely" or "suggests" for a cause. Do not rank causes that no tool measures.
- Give the date of each number from the tool result (scan date, analysis date, profile `updatedAt`). Do not label data with today's date.
- Do not suggest buying, filtering or gating reviews; ask every customer, not only happy ones.
- Reply and outreach drafts never promise a specific fix or state an action as done. Use a placeholder such as [what we changed].
