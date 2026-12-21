# Accounts

Agents Monitor tracks any number of accounts of either provider. There are three kinds.

## Claude Code login accounts

Any `CLAUDE_CONFIG_DIR` already logged in to Claude Code on this Mac: `~/.claude` by default, or `~/.claude-<name>` for extra profiles.

- **Auto-discovery on first launch:** checks `~/.claude`, globs `~/.claude-*`, and adds every directory with a matching keychain entry.
- **Add one manually:** Settings → Accounts → **+** → **Claude Account…** lists every `~/.claude*` profile folder: **Add** for a folder whose login Claude Code keeps fresh, **Sign In…** for one it doesn't (see [Own-login accounts](#own-login-accounts-claude-only)). **Other Folder…** picks a profile kept elsewhere.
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

## Own-login accounts (Claude only)

Agents Monitor keeps its own login for the account and refreshes it itself. Use one when Claude Code doesn't keep a `/login` fresh for that account on this Mac: a profile that runs on a `claude setup-token` or an API key, or an account you use on another machine.

**On this Mac:** Settings → Accounts → **+** → **Claude Account…** → **Sign In…** next to the profile (or **Sign In to Another Account…**). Your browser opens on claude.ai's sign-in page. Agents Monitor runs Claude Code's own `claude auth login` in a throwaway folder, checks the signed-in email against the profile's, copies the login into its own keychain item and deletes the throwaway. If the browser was signed in to a different claude.ai account, nothing is saved: switch accounts there and try again. When it could be an own login you already have, Agents Monitor asks whether this is a new account or that one.

**From another Mac or Linux machine:** get the credentials JSON on the source machine:

```bash
# macOS
security find-generic-password -s "Claude Code-credentials" -w
# Linux
cat ~/.claude/.credentials.json
```

then **+** → **Claude Account from Another Mac…**, paste the whole JSON, **Save**. It is checked for `claudeAiOauth.accessToken` before storing.

Storage is a login-keychain item (`AgentsMonitor-account-<uuid>`), created through `/usr/bin/security` so updates read it without a prompt, device-only, no iCloud sync. A pasted login is never written to `UserDefaults` and never logged. Removing the account deletes the item.

**When it runs out**, the account shows **Credentials expired** with **Sign in again…**: sign in in the browser; the account keeps its history. For a pasted login the usual cause is the **rotation race**: Claude Code on the source machine refreshed the same login, so one side's refresh token went stale. Pasted logins work best for machines you are not actively using.

**Back to Claude Code's login:** right-click an own-login account → **Use Claude Code's Login Instead…** and pick a profile folder whose login Claude Code keeps fresh. The switch happens only after that folder's login has read usage once.

## Profiles that don't use `/login`

A **Claude Code login** account only works while Claude Code keeps that profile's `/login` login fresh in the keychain. Claude Code can also run on other kinds of credentials, and then nothing refreshes that login:

- a long-lived token from `claude setup-token`, passed as `CLAUDE_CODE_OAUTH_TOKEN` (by you, a wrapper script, a launcher or an account switcher);
- an API key (`ANTHROPIC_API_KEY`, `apiKeyHelper`) or a gateway / cloud provider (Bedrock, Vertex, a proxy).

**What you see:** the account goes to **Login token expired** (or **Not logged in**) even though Claude Code works fine in that profile. Any `/login` login still in that profile's keychain item is never used or refreshed, so it expires, and some tools empty it. Logging in again only helps until it expires again.

**Why the app can't just use your token:** the usage endpoint needs the `user:profile` scope. A `setup-token` only carries inference scope and is refused (`403 … scope requirement user:profile`). API keys and gateways have no plan usage at all.

**What to do:**

- **API key or gateway profile:** remove the account (Settings → Accounts → **−**). There are no plan limits to show.
- **`setup-token` profile (a Pro/Max plan):** give Agents Monitor its own login: **+** → **Claude Account…** shows **Sign In…** next to that profile. Already in the list as a Claude Code login? Click **Sign in again…** on its card, or right-click it in Settings → Accounts → **Sign In Again…**: the same account becomes an [own login](#own-login-accounts-claude-only) and keeps its history.
- **Profiles you log in to with `/login`** need nothing: keep them as Claude Code login accounts.

## Per-account settings

In Settings → Accounts: a list of your accounts with **+** (add) and **−** (remove the selected one) under it. Drag rows to reorder them (or right-click → **Move Up** / **Move Down**; the menu bar and popover follow that order). Select an account to set its **Show in** pop-up (see [Placement](#placement)), **Mac alerts** (desktop + toast) and **ntfy alerts** switches and an optional ntfy topic override. Double-click an account, or right-click → **Rename…**, to rename it in a small sheet. **Login** shows what the account reads: **Claude Code login** or **Own login**. See [Alerts](Alerts).

## Placement

Every account and the OpenRouter balance has a placement. Each level includes the ones below it:

| Placement | Menu bar | Popover | More page |
|---|---|---|---|
| **Menu Bar and Popover** | yes | yes | yes |
| **Popover** | no | yes | yes |
| **More Page** | no | no | yes |
| **Hidden** | no | no | no (counted in the More page footer) |

Hidden items are still polled and still alert. Set an account's placement with **Show in** in Settings → Accounts. API keys have their own switches: see [API keys and totals](API-Keys). Accounts start in the menu bar. With at least one account on the More page, a **More** row at the bottom of the popover opens it.

## In the popover

The popover shows one **card** per account: a provider stripe, its mark and name, a laptop for a login on this Mac, and three small **bars** labelled `5h` (Session), `7d` (Week) and a model initial such as `F` (Week · Fable), each with its percent; `—` when the account has no such limit (Codex). Bars are grey below your warning level (75% by default), orange from it and red at the limit. Under each bar is when that limit resets: a countdown for `5h` ("2h 14m"), day and time for `7d` and the model week ("Thu 14:00"), tinted near or at the limit, "not started" when the window starts with your next message. An account that needs you (a login problem, an error, an expired login with **Sign in again…**) shows its status in place of the bars.

Click a card to **open it in place**: its login email, every limit with its bar, pacing tick, reset date and pace (plus "full in ~Xh at this pace" when it will run out first), **History** graphs over a Day, Week or Month, for Claude accounts **extra usage** as a bar per day or per month with the Spend bar, and any claude.ai **limit resets** left ("Run /limit-reset in Claude Code on this profile" while one can be used). By default opening a card closes the other; every open card closes when the popover closes. **Settings → Appearance** changes the sizes, bars, reset times, warning level and what an open card shows.
