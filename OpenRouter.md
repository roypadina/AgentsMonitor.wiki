# OpenRouter

Agents Monitor can watch any number of [OpenRouter](https://openrouter.ai) API keys: what each one spent today, this week and this month, its spending cap when it has one, and your credit balance. OpenRouter is polled with the accounts, on the same interval and the same **Refresh**. Added in 1.8.0.

## Management key and pasted keys

There are two ways to add keys, and you can use both.

- **Management key** (Settings → OpenRouter → **Connect**). Create one on openrouter.ai under Keys → Management keys. Agents Monitor checks it once, then lists every key in your workspace and the credit balance. New keys appear on their own (on the More page); a key you delete or disable on OpenRouter leaves the app. A regular API key pasted here is refused with "That's a regular API key, not a management key."
- **Pasted keys** (Settings → OpenRouter → **Add Key…**). Paste one regular API key and an optional nickname. Agents Monitor checks it once and then reads that key's own usage. Use this for keys outside your workspace, or without a management key. A pasted key can be removed (the trash button asks once); a managed key cannot, so set it to **Hidden** instead.

Rename a key by clicking its name in the Settings list (an empty name goes back to OpenRouter's name). Drag a key, or right-click it, to reorder: that is the order in the popover. Keys are never shown in full; the app shows OpenRouter's own masked form, such as `sk-or-…c3f`.

## What a key shows

- **Name, the end of the key (`…c3f`), then Today · Week · Month** in dollars. These are OpenRouter's own UTC calendar windows (weeks start Monday), the same numbers as its dashboard.
- A key with a **cap** gets a second line: a bar and **$12.00 of $20.00 · resets daily in 4h 12m** (past a day, `20d 9h`).
- A key whose check failed shows the error on its second line instead.

## Where keys show

Every key and the balance has a placement, like the accounts: **Menu Bar and Popover**, **Popover**, **More Page** or **Hidden**. See [Accounts](Accounts#placement). Keys found through a management key start on the More page.

- **Popover:** the **OpenRouter** row at the bottom of the popover reads **OpenRouter** balance $42.17 · $3.20 today · 14 keys ›, with the keys you pinned to the popover below it. Key rows show the end of the key (`…c3f`) after the name.
- **More page:** click the OpenRouter row to open it, in the same popover. It shows the balance and today's total, every key that is not hidden, and the accounts placed on More Page (click one to open its card in place). Each key's ⋯ menu changes its placement on the spot. Click an API key (in the Anthropic API section, or an OpenRouter key on the popover or the More page) to open it in place into a card: its spend per day for the last 30 days as a graph and the model split. For a pasted OpenRouter key that has no per-day data, the card says what is missing. One key card is open at a time, and it closes when the popover hides. With more than eight keys a filter field appears. **Back** (**⌘[**) returns to the main page; **Settings…** opens Settings → OpenRouter. When OpenRouter cannot be reached, the summary line keeps the last numbers, says how old they are, and offers **Try Again**.
- **Menu bar:** a key placed in the menu bar shows as `o` plus the digits in its name (`o1`, `o2`, … when two would clash). It follows the menu bar's number as text: a percent when the key has a cap or a spend rule, otherwise today's spend (`$3.20`); a single key with no account in the menu bar drops its tag. Keys have no mark (since 1.23). The balance shows as plain text (`$42`).
- **Hidden** keys are still polled and still alert; the More page footer counts them.

## Spend alerts

Add rules in Settings → OpenRouter → **Add Rule…**. See [Alerts](Alerts#openrouter-spend-alerts) for when they fire and how they are delivered.

| Alert when | Keys | Fires when |
|---|---|---|
| **Spend** | all keys combined, each key, or one key | spend in the window is **over** the amount |
| **Cap left** | each key, or one key | what is left of the cap is **below** the amount (dollars or percent) |
| **Balance** | (needs a management key) | the credit balance is **below** the amount |

Spend windows: **Today**, **This week** and **This month** follow OpenRouter's UTC calendar. **Last hour** and **Last 24 hours** are measured by Agents Monitor from its own polls (see [How it works](How-it-works#openrouter)), so a key added a moment ago under-counts at first.

## Secrets

The management key is stored in the Keychain item `AgentsMonitor-openrouter-management`, each pasted key in `AgentsMonitor-openrouter-key-<UUID>`. Keys are sent only to `openrouter.ai`, never shown in full and never logged. Disconnecting the management key (**Remove…**, asks once) deletes it from the Keychain and drops the keys it listed; pasted keys stay. See [Privacy](Privacy).

## When something is wrong

See [Troubleshooting](Troubleshooting#what-the-popover-says) for **management key expired**, **That's not a management key**, **Key rejected** and **Can't reach OpenRouter**.
