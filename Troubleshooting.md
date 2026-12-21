# Troubleshooting

## What the popover says

An account's card shows these in place of its bars; an open card shows the full text.

| It shows | Meaning | Fix |
|---|---|---|
| **Waiting for first refresh…** | No poll has completed yet. | Wait, or click **Refresh**. |
| **Not logged in** | No Claude login in the keychain for that config dir. | Click **Sign in again…**, or run `claude` and `/login` for that profile, or remove the account. |
| **Keychain access denied** | A real keychain consent failure. Cached negatively for 30 minutes. | Usually clears itself. If not, check Keychain Access for a `Claude Code-credentials…` item with a broken access list. |
| **Login token expired, open a Claude Code session for this profile** | Claude Code login account, a 401 that a token re-read and retry did not clear. | Run `claude` with that `CLAUDE_CONFIG_DIR` and let it refresh. `/login` only if that does not help. If that profile runs on a `setup-token`, an API key or a gateway rather than `/login`, click **Sign in again…**; see [Profiles that don't use /login](Accounts#profiles-that-dont-use-login). |
| **Login token expired, run codex in this profile** | Codex account, a 401 that a token re-read and retry did not clear. | Run `codex` with that `CODEX_HOME`. `codex login` only if that does not help. |
| **Credentials expired** (own login, with **Sign in again…**) | The refresh failed; for a pasted login often the rotation race. | Click **Sign in again…** and sign in in the browser, or paste a fresh copy from the source machine. See [Accounts](Accounts#own-login-accounts-claude-only). |
| **Rate limited until HH:MM** | The usage endpoint returned 429. Backoff is 3 → 6 → 12 → 15 minutes, reset by any success. | Nothing to do. If every account stays limited beyond ~15 minutes, make sure no other heavy poller uses the same token. |
| **Can't reach Anthropic: timed out** (or OpenAI; also *no internet connection*, *server not found*, *connection lost*) | The usage endpoint could not be reached. | Check your network or VPN. The next poll retries by itself. |
| **Anthropic's servers are having problems** / **didn't accept the usage check** | The endpoint answered with an error. | Nothing to do; it usually clears on a later poll. |
| **OpenRouter · management key expired** / **That's not a management key** | OpenRouter refused the management key (401), or it is a regular API key (403). | Create a management key on openrouter.ai and paste it in Settings → OpenRouter → **Connect**. |
| **Key rejected — paste a new one in Settings** (under a pasted key) | OpenRouter refused that pasted key; it was deleted or revoked. | Remove it in Settings → OpenRouter and add the new key with **Add Key…**. |
| **Can't reach OpenRouter: timed out** (with **Try Again**) | OpenRouter could not be reached; the summary keeps the last numbers and says how old they are. | Check your network, or click **Try Again**. |
| **Last known numbers · 2h 10m old** under the card's bars (its open card says why) (OpenRouter: an error line ending **· numbers from 12 hours ago**) | The last poll failed, so the account keeps the last known numbers (also across a relaunch) and says how old they are. | Point at the line for the error text; the numbers update on the next good poll. |

## An account is missing

Discovery only adds a directory with usable credentials: a keychain entry for Claude, a readable ChatGPT token in `auth.json` for Codex (API-key-only logins are skipped). Add other locations with **+** → **Claude Account…** or **Codex Account…** in Settings → Accounts.

## No alerts at all

Check, in order: Settings → Alerts → **Alerts** is on; **Warning alerts** / **Critical alerts** are on for the level you expect; the account has **Mac alerts** or **ntfy alerts** on in Settings → Accounts (ntfy also needs a topic). **Send Test Alert** in Settings → Alerts ignores these switches, so a working test does not prove they are on.

## No desktop notifications

Check Settings → Alerts for the notification authorization status and fix it in System Settings → Notifications. ntfy and toast alerts do not depend on that permission.

## The app vanished after launching

You probably answered the Gatekeeper dialog with **Move to Trash**. Reinstall and [clear quarantine](Installation#quarantine-and-gatekeeper) first. Settings and accounts are kept.

## Logs

Everything logs to unified logging under subsystem `com.roy.agentsmonitor` (categories `poll`, `alerts`, `http`, `credentials`, `notify`). Tokens and credential payloads are never logged. Account display names appear in your local log only.

```bash
# live tail
/usr/bin/log stream --predicate 'subsystem == "com.roy.agentsmonitor"' --level debug

# recent history
/usr/bin/log show --last 2h --info --debug --predicate 'subsystem == "com.roy.agentsmonitor"'
```

Alert decisions are logged as:

```
eval <account>/<limit>: <pct>% level=<new> stored=<old> sameWindow=<bool> fire=<bool>
```

That is enough to reconstruct why an alert did or did not fire. The de-dupe memory lives in `defaults` under `AgentsMonitor.alertMemory`; delete that key to force a full re-alert.

## Still stuck

Open an issue at [github.com/roypadina/AgentsMonitor/issues](https://github.com/roypadina/AgentsMonitor/issues) with the relevant log lines (no tokens are in them).
