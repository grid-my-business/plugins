# Grid My Business plugins

The official Grid My Business plugin for AI assistants. It connects your Grid My Business account to Claude, Codex, ChatGPT and Grok, and adds 12 ready workflows for local SEO.

One plugin lives here: [`grid-my-business`](grid-my-business/README.md). It is read-only: it never posts, replies, edits a profile or starts a scan.

## What you need

A Grid My Business account. Sign up at https://gridmybusiness.com.

## Install

### Claude Code

```
claude plugin marketplace add grid-my-business/plugins
claude plugin install grid-my-business@grid-my-business-plugins
```

Then run `/mcp`, select `grid-my-business` and sign in.

### Claude desktop and Cowork

Open Customize, then Plugins, then Add marketplace, and enter `https://github.com/grid-my-business/plugins`. Install Grid My Business and connect it on the plugin's Connectors tab.

### Codex

```
codex plugin marketplace add grid-my-business/plugins
codex plugin add grid-my-business@grid-my-business-plugins
```

Start a new session. Codex opens the sign-in page on the first use.

### Grok Build

Open Customize, then Plugins, then Add, and enter `https://github.com/grid-my-business/plugins`. Quit and reopen Grok Build, open the plugin and press Sign In.

## Sign in

Your assistant opens the Grid My Business sign-in and consent page in a browser. Sign in, press Authorize and return to your assistant. No API key is needed.

## Repository layout

- `grid-my-business/`: the plugin (manifests for each assistant, `skills/`, `assets/`, `hooks/`).
- `.claude-plugin/`, `.agents/plugins/`, `.cursor-plugin/`: the marketplace files that each assistant reads.

## Links

- Documentation: https://docs.gridmybusiness.com/mcp
- Privacy policy: https://gridmybusiness.com/privacy-policy
- Terms: https://gridmybusiness.com/terms-of-services
- Help: https://gridmybusiness.com/faq
