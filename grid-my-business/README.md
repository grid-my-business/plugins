# Grid My Business plugin

Connect your Grid My Business account to your AI assistant and ask about local SEO in plain words. The plugin adds the Grid My Business MCP server (read-only) and 12 skills that chain several tool calls into one finished answer, with charts, tables and next-step suggestions.

It shows what Google Business Profile alone cannot: your rank on a geo-grid of pins around the business, competitors per pin, citation status, AI review analysis and period trends.

## Skills

| Skill                       | What it does                                                                                                                                                   |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `getting-started`           | Sign in, pick a workspace and business, see what the plugin can do.                                                                                            |
| `local-seo-health-check`    | Full audit across profile (live Google hours, categories and attributes), keywords, grid, performance, reviews, citations and competitors, with a 30-day plan. |
| `what-changed`              | What moved since the last audit and in the last 30 days, and the top 3 next actions.                                                                           |
| `portfolio-triage`          | A Red, Amber, Green table of all businesses in a workspace, with the first fix for the weak ones.                                                              |
| `rank-grid-report`          | Keyword rankings, history trend, geo-grid heatmap, weak pins and who wins there.                                                                               |
| `keyword-opportunities`     | Tracked keywords close to the Local 3-Pack, and search terms that are not tracked.                                                                             |
| `ranking-forecast`          | Where tracked keywords will likely rank in 30, 60 and 90 days, from the scan trend and the profile audit.                                                      |
| `competitor-analysis`       | Compares your business with competitors and shows the gaps.                                                                                                    |
| `review-insights`           | Review themes, reply drafts and an action plan.                                                                                                                |
| `review-goal-calculator`    | Reviews needed to reach a rating or to catch a competitor, with the sums.                                                                                      |
| `performance-report`        | Calls, clicks, views and search terms, period compare, with the Google data lag explained.                                                                     |
| `lead-gen-widget-follow-up` | Lead Gen Widget leads and scan results, with outreach drafts.                                                                                                  |

## Sign in

1. Install the plugin. In Claude Code: `claude plugin marketplace add grid-my-business/plugins`, then `claude plugin install grid-my-business@grid-my-business-plugins`. For other assistants, see the [repository README](../README.md).
2. Connect the Grid My Business connector. Your host opens the Grid My Business sign-in and consent page in a browser.
3. Sign in, approve, and return to your assistant. No API key or secret is needed.

## Example prompts

- "Run a local SEO health check on my business."
- "Show my rank grid for my main keyword and tell me where I am weak."
- "Compare my business with my top three competitors."

## Hooks

Two small hooks ship with the plugin. Both are static: they run `cat` on a file, make no network call and write nothing.

- `SessionStart` (startup and resume): adds a short note to call `list_workspaces` first, prefer visuals and end with "Next, you could ask".
- `PostToolUse` on Grid My Business tools: reminds the assistant to continue the workflow, visualise the data and suggest next prompts.

In Claude Code and Codex the hooks add context. In Grok Build they do nothing, because Grok ignores stdout for passive events; the skills still work. To turn the hooks off in Claude Code, disable the plugin, or set `disableAllHooks` (this turns off every hook; `/hooks` is read-only). The skills work without hooks. In Codex you must review and trust hooks with `/hooks` before they run.

## Data and privacy

The server is read-only. It cannot post, reply, edit a profile or start a scan. Data is read from your own Grid My Business workspace after you sign in, and is limited to what your account can see. Rate limits: Free 30 calls per minute and 500 per day; paid 120 per minute and 10,000 per day.

Privacy policy: https://gridmybusiness.com/privacy-policy. Terms: https://gridmybusiness.com/terms-of-services. Docs: https://docs.gridmybusiness.com/mcp.

License: MIT.
