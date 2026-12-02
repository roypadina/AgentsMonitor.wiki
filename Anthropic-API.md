# Anthropic API spend

Agents Monitor can show what each API key in your **Claude Console** organization spent over the last 30 days.

## Setup

1. Create an Admin API key in the Claude Console: **Settings → Admin keys → Create admin key** (you need the admin role in a Console organization; an individual account can't create one). Copy it: it starts with `sk-ant-admin01-` and is shown only once.
2. In Agents Monitor: **Settings → Anthropic API**, paste the key, **Connect**. The app checks it with one request and saves it in its own Keychain item.

**Disconnect** in the same tab deletes the key.

> An Admin API key has full admin rights over the organization (it has no scopes). Agents Monitor only reads the cost report, token counts and the key names with it. Revoke it in the Console when you stop using the feature.

## What the popover shows

A section **Anthropic API · last 30 days** with one row per key: every active key, plus any archived or expired key that spent in the window, largest first, and a total.

- **Actual cost** from the Admin API cost report (`/v1/organizations/analytics/cost`), after discounts, before credits, up to where its complete data ends. That point trails real time by 4–24 hours; the header shows it as "cost to HH:MM".
- **The hours since:** an estimate. Token counts per key, model and speed (`/v1/organizations/usage_report/messages`, hourly buckets, about 30 minutes behind) priced at list prices, fast mode at 2×. A row shows "≈$X recent" for its estimated part; the header shows "est. to HH:MM".

The estimate leaves out discounts, credits, web-search fees and Haiku's long-prompt rate, and prices retired models (Opus before 4.5, every 3.x) like Opus 4.x, so the total can differ a little from your invoice. Once the cost report catches up, those hours move to actual cost.

The section updates every 15 minutes, and **Refresh** fetches it at once (at most once a minute). Usage that no API key made (the Console workbench) is not listed.
