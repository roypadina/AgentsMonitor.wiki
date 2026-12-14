# Accounts

Agents Monitor tracks any number of accounts of either provider. There are three kinds.

## Local Claude Code accounts

Any `CLAUDE_CONFIG_DIR` already logged in to Claude Code on this Mac: `~/.claude` by default, or `~/.claude-<name>` for extra profiles.

- **Auto-discovery on first launch:** checks `~/.claude`, globs `~/.claude-*`, and adds every directory with a matching keychain entry.
- **Add one manually:** Settings → Accounts → **+** → **Claude Code Account…** (folder picker).
- **Naming:** from `oauthAccount.emailAddress` (or `organizationName`) in that profile's `.claude.json`, else the directory name. Rename from Settings → Accounts.
- **Login email:** that same `oauthAccount.emailAddress` (for `~/.claude`, also looked up in `~/.claude.json`) shows at the top of its open card in the popover and in Settings → Accounts whenever the name is something else (after a rename), so you always see which login an account is.
- **Tokens** are read fresh from the keychain on every poll and never refreshed. See [How it works](How-it-works#no-token-refresh-for-local-accounts).

## Codex accounts

Any `CODEX_HOME` signed in to Codex with a ChatGPT account: `~/.codex` by default, or `~/.codex-<name>`.

- **Auto-discovery:** every `~/.codex*` directory with an `auth.json` holding a readable ChatGPT token becomes an account.
- **Add one manually:** Settings → Accounts → **+** → **Codex Account…** (folder picker).
- A login holding only an API key (`auth_mode: apikey`) is skipped: there is no plan usage behind it.
- **Naming:** the signed-in address from the stored `id_token`, else the directory name.
- **Credentials come from the `auth.json` file, not the keychain.** Never refreshed by the app.
- **Shown:** Session and Week, plus the code-review cap if your plan reports one. No spend row, because the Codex payload reports a remaining credit balance rather than an amount spent.
- Codex sends no severity per window, so the warning and critical grading (orange, then red; monochrome below it) is applied locally at the same cutoffs Anthropic returns.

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

**Rotation race:** if Claude Code on the source machine also refreshes that same login, one side's refresh token goes stale. The account then shows **Credentials expired** with a **Paste credentials…** button: paste a fresh copy. Remote accounts work best for machines you are not actively using.

## Profiles that don't use `/login`

A **local** account only works while Claude Code keeps that profile's `/login` login fresh in the keychain. Claude Code can also run on other kinds of credentials, and then nothing refreshes that login:

- a long-lived token from `claude setup-token`, passed as `CLAUDE_CODE_OAUTH_TOKEN` (by you, a wrapper script, a launcher or an account switcher);
- an API key (`ANTHROPIC_API_KEY`, `apiKeyHelper`) or a gateway / cloud provider (Bedrock, Vertex, a proxy).

**What you see:** the account goes to **Login token expired** (or **Not logged in**) even though Claude Code works fine in that profile. Any `/login` login still in that profile's keychain item is never used or refreshed, so it expires, and some tools empty it. Logging in again only helps until it expires again.

**Why the app can't just use your token:** the usage endpoint needs the `user:profile` scope. A `setup-token` only carries inference scope and is refused (`403 … scope requirement user:profile`). API keys and gateways have no plan usage at all.

**What to do:**

- **API key or gateway profile:** remove the account (Settings → Accounts → **−**). There are no plan limits to show.
- **`setup-token` profile (a Pro/Max plan):** give Agents Monitor its own `/login` login for that account, as a **remote** account. Agents Monitor is then the only thing that uses and refreshes it, so it keeps working for as long as you don't revoke it. One-time setup per account, on macOS:

  1. Log in from a throwaway folder in a clean environment, so the login lands in a new keychain item and not in any profile you use:
     ```bash
     T=$(mktemp -d "$HOME/.cache/am-login.XXXXXX")
     env -u CLAUDE_CODE_OAUTH_TOKEN -u ANTHROPIC_API_KEY -u ANTHROPIC_AUTH_TOKEN \
         -u CLAUDE_SECURESTORAGE_CONFIG_DIR CLAUDE_CONFIG_DIR="$T" claude auth login
     ```
     Open the sign-in link in a **private browser window**, and close every other private window first: claude.ai approves the login for whoever is already signed in there.
  2. Check it is the right account: `grep -o '"emailAddress":"[^"]*"' "$T/.claude.json"`
  3. Copy the credentials (this is a secret; if you use a clipboard manager, clear it from the history afterwards):
     ```bash
     S="Claude Code-credentials-$(printf %s "$T" | shasum -a 256 | cut -c1-8)"
     security find-generic-password -s "$S" -w | pbcopy
     ```
  4. In Agents Monitor: remove the old local account for that profile, then **+** → **Remote Claude Account…**, paste, **Save**.
  5. Delete the throwaway login so no copy is left behind, and clear the clipboard:
     ```bash
     security delete-generic-password -s "$S" >/dev/null; rm -rf "$T"; pbcopy </dev/null
     ```

  Don't use this login anywhere else: if another program refreshes it too, one side loses the [rotation race](#remote-accounts-claude-only) and the account asks for fresh credentials.
- **Profiles you log in to with `/login`** need nothing: keep them as local accounts.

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

The popover shows one **card** per account: a provider stripe, its mark and name, a laptop for a login on this Mac, and three small **bars** labelled `5h` (Session), `7d` (Week) and a model initial such as `F` (Week · Fable), each with its percent; `—` when the account has no such limit (Codex). Bars are grey below your warning level (75% by default), orange from it and red at the limit. Under each bar is when that limit resets: a countdown for `5h` ("2h 14m"), day and time for `7d` and the model week ("Thu 14:00"), tinted near or at the limit, "not started" when the window starts with your next message. An account that needs you (a login problem, an error, expired remote credentials with **Paste credentials…**) shows its status in place of the bars.

Click a card to **open it in place**: its login email, every limit with its bar, pacing tick, reset date and pace (plus "full in ~Xh at this pace" when it will run out first), **History** graphs over a Day, Week or Month, for Claude accounts **extra usage** as a bar per day or per month with the Spend bar, and any claude.ai **limit resets** left ("Run /limit-reset in Claude Code on this profile" while one can be used). By default opening a card closes the other; every open card closes when the popover closes. **Settings → Appearance** changes the sizes, bars, reset times, warning level and what an open card shows.
