# Agents Monitor

**Watch your coding agents' usage limits from the menu bar, before you hit them.** A native macOS menu bar app that polls the usage endpoints Claude Code and Codex use themselves, for any number of accounts of either, plus the spend of your OpenRouter and Anthropic API keys, and alerts you (desktop notification, in-app toast, [ntfy](https://ntfy.sh) push) before a session, weekly or spend limit runs out.

```bash
brew install --cask roypadina/tap/agents-monitor
```

## Pages

- **[Installation](Installation)**: Homebrew, release zip, quarantine and Gatekeeper, build from source, update, uninstall.
- **[Accounts](Accounts)**: local Claude Code and Codex accounts, remote accounts, config dirs, naming, placement.
- **[OpenRouter](OpenRouter)**: management key and pasted keys, the More page, spend alerts.
- **[Anthropic API](Anthropic-API)**: last 30 days of spend per API key in your Claude Console organization, from an Admin API key.
- **[Alerts](Alerts)**: Mac (desktop + toast) and ntfy alerts per account, the Alerts master and Warning/Critical switches, thresholds, de-dupe and re-arm, OpenRouter spend alerts.
- **[How it works](How-it-works)**: polling, shared usage cache, usage history and graphs, no token refresh, keychain reads without prompts, OpenRouter.
- **[Troubleshooting](Troubleshooting)**: row and card messages, logs, expired tokens, 429s.
- **[FAQ](FAQ)**: safety, privacy, why it is not notarized, common questions.
- **[Feature requests and contributing](Feature-requests-and-contributing)**: how to ask, supporters first, PR rules.

## What it shows

Per account, straight from the provider's own usage endpoint (the same data behind `/usage` in Claude Code):

- **Session** (5-hour window), **Week**, and model-scoped weekly limits such as **Week · Fable**. Any new limit bucket renders automatically.
- **Extra-usage spend this month** (Claude accounts only).
- A **compact popover**: one line per account with up to three meter chips (`5h`, `7d`, `F`), a second line only when something needs attention. Click a row to expand it into the full card.
- In the card, a progress bar colored by severity (green, orange, red), a pacing tick showing where an even burn rate would put you right now, and a "resets in" countdown.
- **Usage graphs**: the chart button turns a card over to show each limit over the last 24 hours, 7 days or 30 days, plus a "full in ~Xh at this pace" warning under any limit that will run out before it resets.
- A configurable menu bar label: the worst percent across accounts, per-account values, and a usage dot per account.
- **OpenRouter keys**: today, week and month spend per key (OpenRouter's UTC calendar), caps, the credit balance, a **More page** inside the popover for long key lists, and **spend alerts**. See [OpenRouter](OpenRouter).
- **Placement** for every account, key and the balance: Menu Bar and Popover, Popover, More Page or Hidden.

Requires **macOS 14 Sonoma or later** · Apple Silicon and Intel (universal binary). No Dock icon while it idles in the menu bar, no third-party dependencies.

## Quick start

1. Install with the command above, then [clear quarantine](Installation#quarantine-and-gatekeeper) and open **AgentsMonitor** from `/Applications`.
2. Your Claude Code and Codex logins are discovered automatically. See [Accounts](Accounts).
3. Allow notifications when macOS asks, and optionally set up ntfy in **Settings → Alerts**. See [Alerts](Alerts).

## Support

If Agents Monitor saves you from hitting a usage limit by surprise, you can support its development. It is optional and always appreciated.

Once in a while, Agents Monitor asks too. A small receipt card shows up about 10 seconds after you close the popover on a calm look at your usage, with every account under your warning threshold. It only appears after more than 2,000 usage checks (about 3 weeks), and at most 3 times a year. "Ask me in 2 weeks" snoozes it, and "Nope, don't ask again" keeps it away until the next major version. If an alert fires or an Agents Monitor window opens while the card is still open, it closes and counts as a snooze; one left unanswered for 5 minutes, or when you step away, fades and counts as a snooze too. It never shows next to a limit, an alert or an error, never takes keyboard focus, and its counts stay on your Mac.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)
