# FAQ

## Is it safe?

It reads another app's keychain item and calls undocumented endpoints, so the questions are fair.

- Open source (MIT): every line is in the repo.
- The only network calls are to the providers' usage endpoints, `openrouter.ai` for the OpenRouter keys you add, the Anthropic Admin API (`api.anthropic.com`) when you connect an Admin key, your own ntfy server, if configured, a daily update check that downloads the release feed from github.com, and, in release builds, one anonymous usage report a day (off in Settings › General › Usage Data) plus the bug reports and feature requests you send. See [Privacy](Privacy).
- It never refreshes a Claude Code or Codex login. See [How it works](How-it-works#no-token-refresh-for-local-accounts).
- Own logins, OpenRouter keys and the Anthropic Admin API key are stored in device-only keychain items, never in `UserDefaults`, never logged.
- Releases are self-signed with a stable identity, so permissions survive updates (not notarized, so first launch still needs Open Anyway); the app is not sandboxed. See [Installation](Installation#quarantine-and-gatekeeper).

## Which providers are supported?

Claude Code (Claude Code logins and own logins) and Codex (local ChatGPT-login accounts). See [Accounts](Accounts). Since 1.8.0 it also watches the spend of OpenRouter API keys. See [OpenRouter](OpenRouter).

## Why does an OpenRouter key's "today" not match my day?

Today, this week and this month are OpenRouter's own UTC calendar windows, the same numbers as its dashboard. For a window that follows your clock, use a **Last hour** or **Last 24 hours** spend alert.

## How do I keep a long list of accounts or keys out of the way?

Accounts: set **Show in** to **More Page** (or **Hidden**); the popover keeps one row that opens the More page. See [Accounts](Accounts#placement). API keys: their sections start collapsed; untick **Show** in Settings → API Keys to hide a key. See [API keys and totals](API-Keys).

## Why is there no Codex spend row?

The Codex payload reports a remaining credit balance, not an amount spent, so there is nothing honest to show.

## Why does the menu bar label have no color?

SwiftUI renders it as a template image, so it cannot carry severity color. Color lives in the popover and toasts.

## Why is the weekly countdown approximate?

Weekly `resets_at` is the server's own rolling-window estimate.

## Can I poll faster than every 180 seconds?

Settings offers shorter intervals, but Claude Code login accounts share a usage cache that reuses a response younger than 180 seconds, and the endpoint rate-limits aggressively. See [How it works](How-it-works#shared-usage-cache).

## Will it alert on every poll?

No. Alerts fire only when a level rises within a reset window. See [Alerts](Alerts#de-dupe-and-re-arm).

## Does it start at login?

Optional, and off until you turn it on: the **Open at Login** switch in the welcome window or Settings → General. Turning it off sticks.

## Where do I report a bug?

[Issues](https://github.com/roypadina/AgentsMonitor/issues). Include relevant log lines from [Troubleshooting](Troubleshooting#logs).
