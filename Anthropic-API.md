# Anthropic API spend

Agents Monitor can show what each API key in your **Claude Console** organization spent over the last 30 days.

## Setup

1. Create an Admin API key in the Claude Console: **Settings → Admin keys → Create admin key** (you need the admin role in a Console organization; an individual account can't create one). Copy it: it starts with `sk-ant-admin01-` and is shown only once.
2. In Agents Monitor: **Settings → Anthropic API**, paste the key, **Connect**. The app checks it and saves it in its own Keychain item.

**Disconnect** in the same tab deletes the key.

> An Admin API key has full admin rights over the organization (it has no scopes). Agents Monitor only reads the cost report, token counts and the key names with it. Revoke it in the Console when you stop using the feature.

## What the popover shows

A section **Anthropic API · last 30 days** with one row per key: every active key, plus any archived or expired key that spent in the window, largest first, and a total.

The section starts collapsed: the header, the keys you pinned, "N more" and the total. Click the section header to expand or collapse it. Expanded, a graph under the header shows spend per day (UTC days) for the last 30 days, with today and the daily average in words; it comes from the same cost report in 1-day buckets (and the estimate for the last day or two). Then every key follows. Click an API key (in the Anthropic API section, or an OpenRouter key on the popover or the More page) to open it in place into a card: its spend per day for the last 30 days as a graph and the model split. For a pasted OpenRouter key that has no per-day data, the card says what is missing. One key card is open at a time, and it closes when the popover hides. While it is collapsed, only the keys you pick stay visible: turn them on in **Settings → Anthropic API → Show when collapsed**, or right-click a key in the popover and choose **Show When Collapsed**. The total always counts every key; "N more" expands the list again.

- **Actual cost** from the Admin API cost report (`/v1/organizations/analytics/cost`), after discounts, before credits, for days that ended more than a day ago: the report fills recent hours in late, even behind its own refresh mark. The header shows it as "cost to <time>".
- **Yesterday and today:** an estimate. Token counts per key, model and speed (`/v1/organizations/usage_report/messages`, hourly buckets, about 30 minutes behind) priced at list prices, fast mode at 2×. A row shows "≈$X recent" for its estimated part; the header shows "est. to HH:MM".

The estimate leaves out discounts, credits, web-search fees and Haiku's long-prompt rate, and prices retired models (Opus before 4.5, every 3.x) like Opus 4.x, so the total can differ a little from your invoice. In a check against a real bill, the estimate matched the cost report to the cent. Once a day has ended more than a day ago, it moves to actual cost.

The section updates every 15 minutes, and **Refresh** fetches it at once (at most once a minute). Usage that no API key made (the Console workbench) is not listed.
