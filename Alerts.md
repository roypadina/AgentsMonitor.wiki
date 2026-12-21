# Alerts

## How a level is decided

For every limit (and spend, when it has a budget):

```
level = max(level of the API's own "severity", level of the percent vs your thresholds)
```

Thresholds default to **80% warning** and **95% critical** (Settings → Alerts, 1 to 100, warning is kept below critical). Whichever is worse wins.

## Sinks

Toggle **Mac alerts** (desktop notification + toast) and **ntfy alerts** per account in Settings → Accounts, and for OpenRouter alerts in Settings → OpenRouter → **Delivery**. So each account can have both, only one, or none.

Settings → Alerts also has an **Alerts** master switch (off silences every channel for every account) and **Warning alerts** / **Critical alerts** switches that apply to all accounts and OpenRouter rules. Extra-usage alerts keep their own switch.

| Sink | What it does |
|---|---|
| **Desktop** | Standard macOS notification with sound. Needs notification permission, otherwise it is silently dropped. Settings → Alerts shows the current authorization status. |
| **ntfy** | JSON POST to your server (default `https://ntfy.sh`) and topic. Priority 3 for warning, 4 for critical. Each account can override the default topic. |
| **Toast** | Floating panel at the top right with slide-and-fade and a sound, shown whichever app is frontmost. Shown for accounts with Mac alerts on; global on/off in Settings → General. |

**Send Test Alert** (Settings → Alerts) pushes a synthetic warning through all three sinks.

## Toast styles

By default a limit alert's toast is a **Meter**: the % used on a bar with the alert threshold marked (80 % for a warning, 95 % for a critical alert, or your own thresholds), the limit, and when the window resets. An extra-usage alert on an account with a monthly cap shows **Paid usage** and the amount against the cap ("$212.40 of $800.00").

Settings → **Alert Style** picks a style for warnings and one for critical alerts:

| Style | Look |
|---|---|
| **Meter** | The default: a card with the bar, the big % and the reset time. |
| **Hairline** | A flat card with the title and the alert text. |
| **Capsule** | A one-line pill; it opens when you point at it. |
| **Island** | A dark tab under the menu bar; it opens when you point at it. |

**Preview** shows the chosen style right away; **Restore Defaults** brings the Meter back. Alerts with no numbers to draw (OpenRouter spend alerts, extra usage with no monthly cap) show as a Capsule (warning) or a Hairline (critical) even when Meter is picked. Point at a toast to keep it on screen; click it to close it. The level is always shown by a symbol and a word, never by colour alone.

## Several alerts at once

Two or more alerts on screen together arrive as **one group**, top right: a card with "N alerts" and a row per alert, newest first. Up to 5 rows show; the rest are counted under "+N more". A row with numbers shows its bar inline.

- **Click a row** to open it in place: the full bar with its scale and the reset time (or the whole alert text). Clicking another row opens that one and closes the first; clicking the open row closes it.
- **Critical rows start open**; a click closes one like any other row, without closing the others.
- Settings → Alert Style → **Alerts in a group**: **Click to expand** (the default) or **Always expanded**.
- The group grows downward from a fixed top; pointing at it changes nothing and nothing else on screen moves.
- The group stays until its last alert's time is up (4 s for a warning, 8 s for a critical alert) and leaves as a whole. Point at it to keep it; it goes no sooner than 2 s after the pointer leaves. **Dismiss All** clears it at once, including alerts behind "+N more"; each row also has its own X.

A single alert still shows on its own, in the style picked for its case.

## ntfy setup

[ntfy](https://ntfy.sh) is a free push service; the public server needs no account.

1. Install the ntfy app on your phone.
2. Pick an unguessable topic name. Anyone who knows a topic can publish to or read it, so treat it like a password. There is no registration step.
3. Subscribe to the topic in the ntfy app (and set the server URL if you self-host).
4. In Settings → Alerts set the **server** and **default topic**.
5. Self-hosted server with a login: paste an **access token** (stored in the Keychain, sent only to the server above). Optionally add a **fallback topic URL** (a full URL such as a public ntfy.sh topic); it is used when the server errors or times out.
6. Enable **ntfy** on the accounts that should push to your phone.
7. Click **Send Test Alert** and confirm it arrives.

## De-dupe and re-arm

Each (account, limit) pair remembers the last level it alerted at, keyed to the reset window.

- Fires **only when the level rises** (none → warning → critical). The same level on a later poll in the same window does not re-fire.
- A **window roll re-arms** it: once `resets_at` moves to a new window and the level is above none, it can fire again.
- `resets_at` jitters by a second or two between polls, so a **120-second tolerance** treats nearby values as the same window.
- **Dropping below threshold clears** the stored level, so climbing back up alerts again.
- The memory **persists across relaunches**, so restarting the app does not re-alert.

## Extra-usage alert

The moment paid usage starts being consumed, you get one notification with the amount and the running monthly total. It stays quiet until spending pauses for 30 minutes. Toggle it in Settings → Alerts.

## OpenRouter spend alerts

Rules you add in Settings → OpenRouter → **Add Rule…** (see [OpenRouter](OpenRouter#spend-alerts)): spend over an amount, cap left below an amount or percent, or the balance below an amount. Each rule is a warning or a critical alert; untick it to pause it.

- **Calendar windows** (today, this week, this month, UTC) **and caps** fire once per window, and again in the next window if still over.
- **Rolling windows** (last hour, last 24 hours) **and the balance** fire when the value crosses the line, re-arm when it drops back (spend ages out of the window, the balance is topped up), and fire again on the next crossing.
- A rule that is already breached when you create it fires on the next poll.

Alert texts look like **OpenRouter — prod-agent** / "$5.20 spent in the last hour · over $5.00", **OpenRouter — all keys** / "$21.40 spent this week (UTC) · over $20.00", **OpenRouter — prod-agent cap** / "$1.20 of $20.00 left · below $2.00", **OpenRouter — balance** / "$8.50 left · below $10.00". They are delivered as one "OpenRouter" sender with its own **Desktop** and **ntfy** switches and topic override; the toast follows its Desktop switch and Settings → General.

## Login problems

Login problems never send an alert. A **Claude Code login** or Codex account whose token is rejected (401) shows **Login token expired**, and an **own login** whose refresh failed shows **Credentials expired**, on its card in the popover (Claude accounts with **Sign in again…**); see [Troubleshooting](Troubleshooting). A single 401 is usually Claude Code rotating its own token mid-poll, so the app waits 2 seconds, re-reads the token and, if it changed, retries once before showing the problem.
