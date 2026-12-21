# Agents Monitor

**Watch your coding agents' usage limits from the menu bar, before you hit them.** A native macOS menu bar app that polls the usage endpoints Claude Code and Codex use themselves, for any number of accounts of either, plus the spend of your OpenRouter and Anthropic API keys, and alerts you (desktop notification, in-app toast, [ntfy](https://ntfy.sh) push) before a session, weekly or spend limit runs out.

```bash
brew install --cask roypadina/tap/agents-monitor
```

## Pages

- **[Installation](Installation)**: Homebrew, release zip, quarantine and Gatekeeper, build from source, update, uninstall.
- **[Accounts](Accounts)**: Claude Code and Codex logins on this Mac, own logins (sign in from the app), config dirs, naming, placement.
- **[OpenRouter](OpenRouter)**: management key and pasted keys, spend alerts.
- **[Anthropic API](Anthropic-API)**: last 30 days of spend per API key in your Claude Console organization, from an Admin API key.
- **[API keys and totals](API-Keys)**: which keys show and count, custom totals across both providers.
- **[Alerts](Alerts)**: Mac (desktop + toast) and ntfy alerts per account, the Alerts master and Warning/Critical switches, thresholds, de-dupe and re-arm, OpenRouter spend alerts.
- **[How it works](How-it-works)**: polling, shared usage cache, usage history and graphs, no token refresh, keychain reads without prompts, OpenRouter.
- **[Troubleshooting](Troubleshooting)**: row and page messages, logs, expired tokens, 429s.
- **[FAQ](FAQ)**: safety, privacy, why it is not notarized, common questions.
- **[Feature requests and contributing](Feature-requests-and-contributing)**: how to ask, supporters first, PR rules.

## What it shows

Per account, straight from the provider's own usage endpoint (the same data behind `/usage` in Claude Code):

- **Session** (5-hour window), **Week**, and model-scoped weekly limits such as **Week · Fable**. Any new limit bucket renders automatically.
- **Extra-usage spend this month** (Claude accounts only).
- **A card per account** in the popover: three small bars (`5h`, `7d`, `F`), grey below your warning level, orange from it, red at the limit, each with its reset time under it; an account that needs you shows its status in place of the bars.
- **Details in the card**: click a card to open it in place. Each limit with a bar, a pacing tick showing where an even burn rate would put you right now, and a "resets in" countdown with the date, plus a "full in ~Xh at this pace" warning under any limit that will run out before it resets.
- **History**: in an open card, a graph per limit over the last day, week or month, and the account's **extra usage** as a bar per day or per month.
- **Menu bar**: one mark per account (a small bar that fills, green, orange, red) and one number, by default the account with the most room.
- **Settings → Appearance**: set how the menu bar and the popover look — the number's account, marks, card sizes, bars, reset times, warning level and what an open card shows.
- **OpenRouter keys**: today, week and month spend per key (OpenRouter's UTC calendar), caps, the credit balance, a section that expands in place, and **spend alerts**. See [OpenRouter](OpenRouter).
- **Key switches and custom totals**: hide a key, leave it out of the Total, or add up the keys you pick from both providers. See [API keys and totals](API-Keys).
- **Placement** for every account and the balance: Menu Bar and Popover, Popover, More Page or Hidden.

Requires **macOS 14 Sonoma or later** · Apple Silicon and Intel (universal binary). No Dock icon while it idles in the menu bar, no third-party dependencies.

## Quick start

1. Install with the command above, then [clear quarantine](Installation#quarantine-and-gatekeeper) and open **AgentsMonitor** from `/Applications`.
2. Your Claude Code and Codex logins are discovered automatically. See [Accounts](Accounts).
3. Allow notifications when macOS asks, and optionally set up ntfy in **Settings → Alerts**. See [Alerts](Alerts).

## Support

If Agents Monitor saves you from hitting a usage limit by surprise, you can support its development. It is optional and always appreciated.

Once in a while, Agents Monitor asks too. A small receipt card shows up about 10 seconds after you close the popover on a calm look at your usage, with every account under your warning threshold. It only appears after more than 2,000 usage checks (about 3 weeks), and at most 3 times a year. "Ask me in 2 weeks" snoozes it, and "Nope, don't ask again" keeps it away until the next major version. If an alert fires or an Agents Monitor window opens while the card is still open, it closes and counts as a snooze; one left unanswered for 5 minutes, or when you step away or a call starts, fades and counts as a snooze too. It never shows next to a limit, an alert or an error, or on a day one of your accounts spent extra usage, never takes keyboard focus, and its counts stay on your Mac. Tipping from the card, or opening Ko-fi from the app yourself (Settings, About, Welcome, the popover's ⋯ menu), keeps it away for 180 days.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)
