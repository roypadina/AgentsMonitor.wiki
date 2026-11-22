# Accounts

Agents Monitor tracks any number of accounts of either provider. There are three kinds.

## Local Claude Code accounts

Any `CLAUDE_CONFIG_DIR` already logged in to Claude Code on this Mac: `~/.claude` by default, or `~/.claude-<name>` for extra profiles.

- **Auto-discovery on first launch:** checks `~/.claude`, globs `~/.claude-*`, and adds every directory with a matching keychain entry.
- **Add one manually:** Settings → Accounts → **+** → **Claude Code Account…** (folder picker).
- **Naming:** from `oauthAccount.emailAddress` (or `organizationName`) in that profile's `.claude.json`, else the directory name. Rename from Settings → Accounts.
- **Login email:** that same `oauthAccount.emailAddress` (for `~/.claude`, also looked up in `~/.claude.json`) shows next to the account name in the panel row, the account card and Settings → Accounts whenever the name is something else (after a rename), so you always see which login an account is.
- **Tokens** are read fresh from the keychain on every poll and never refreshed. See [How it works](How-it-works#no-token-refresh-for-local-accounts).

## Codex accounts

Any `CODEX_HOME` signed in to Codex with a ChatGPT account: `~/.codex` by default, or `~/.codex-<name>`.

- **Auto-discovery:** every `~/.codex*` directory with an `auth.json` holding a readable ChatGPT token becomes an account.
- **Add one manually:** Settings → Accounts → **+** → **Codex Account…** (folder picker).
- A login holding only an API key (`auth_mode: apikey`) is skipped: there is no plan usage behind it.
- **Naming:** the signed-in address from the stored `id_token`, else the directory name.
- **Credentials come from the `auth.json` file, not the keychain.** Never refreshed by the app.
- **Shown:** Session and Week, plus the code-review cap if your plan reports one. No spend row, because the Codex payload reports a remaining credit balance rather than an amount spent.
- Codex sends no severity per window, so green/orange/red is applied locally at the same cutoffs Anthropic returns.

## Remote accounts (Claude only)

An account that is not logged in on this Mac, for example on another machine or a CI box. Agents Monitor owns the credentials and refreshes the token itself.

1. On the source machine, get the credentials JSON:
   ```bash
   # macOS
   security find-generic-password -s "Claude Code-credentials" -w
   # Linux
   cat ~/.claude/.credentials.json
   ```
2. Settings → Accounts → **+** → **Remote Claude Account…**, paste the whole JSON, **Save**. It is checked for `claudeAiOauth.accessToken` before storing.

Storage is a login-keychain item (`AgentsMonitor-account-<uuid>`), created through `/usr/bin/security` so updates read it without a prompt, device-only, no iCloud sync. The pasted text is never written to `UserDefaults` and never logged.

**Rotation race:** if Claude Code on the source machine also refreshes that same login, one side's refresh token goes stale. The card then shows **Credentials expired** with a **Paste credentials…** button: paste a fresh copy. Remote accounts work best for machines you are not actively using.

## Per-account settings

In Settings → Accounts: a list of your accounts with **+** (add) and **−** (remove the selected one) under it. Drag rows to reorder them (or right-click → **Move Up** / **Move Down**; the menu bar and popover follow that order). Select an account to set its **Show in** pop-up (see [Placement](#placement)), **Mac alerts** (desktop + toast) and **ntfy alerts** switches and an optional ntfy topic override. Double-click an account, or right-click → **Rename…**, to rename it in a small sheet. See [Alerts](Alerts).

## Placement

Every account, every [OpenRouter](OpenRouter) key and the OpenRouter balance has a placement. Each level includes the ones below it:

| Placement | Menu bar | Popover | More page |
|---|---|---|---|
| **Menu Bar and Popover** | yes | yes | yes |
| **Popover** | no | yes | yes |
| **More Page** | no | no | yes |
| **Hidden** | no | no | no (counted in the More page footer) |

Hidden items are still polled and still alert. Set an account's placement with **Show in** in Settings → Accounts, and a key's in Settings → OpenRouter or from its ⋯ menu on the More page. Accounts start in the menu bar. With at least one account on the More page, a **More** row at the bottom of the popover opens it, even without OpenRouter.

## In the popover

Each account is one compact row: the name, the login email (local Claude accounts), its provider badge and up to three meter chips (`5h` = Session, `7d` = Week, a model initial such as `F` = Week · Fable, `CR` = Code Review for Codex). A second line appears only when the account needs attention: a login problem, a window at warning or critical, a blocked window, or a "full in ~Xh at this pace" warning. Click a row (or its chevron) to expand it into the full card with bars, the pacing tick, countdowns and graphs; the chevron in the card's header collapses it. With one or two accounts every row starts expanded. Which rows are expanded is remembered until you quit.
