# Anthropic API spend

Agents Monitor can show what each API key in your **Claude Console** organization spent over the last 30 days.

## Setup

1. Create an Admin API key in the Claude Console: **Settings → Admin keys → Create admin key** (you need the admin role in a Console organization; an individual account can't create one). Copy it: it starts with `sk-ant-admin01-` and is shown only once.
2. In Agents Monitor: **Settings → Anthropic API**, paste the key, **Connect**. The app checks it with one request and saves it in its own Keychain item.

**Disconnect** in the same tab deletes the key.

> An Admin API key has full admin rights over the organization (it has no scopes). Agents Monitor only reads the cost report, today's token counts and the key names with it. Revoke it in the Console when you stop using the feature.

## What the popover shows

A section **Anthropic API · last 30 days** with one row per key: every active key, plus any archived or expired key that spent in the window, largest first, and a total.

- **Up to UTC midnight:** actual cost from the Admin API cost report (`/v1/organizations/analytics/cost`), after discounts, before credits.
- **Today (UTC):** an estimate. Today's token counts per key, model and speed (`/v1/organizations/usage_report/messages`, hourly buckets, about 30 minutes behind) priced at list prices, fast mode at 2×. A row shows "≈$X today" when the key spent today; the header says up to which hour.

The cost report trails real time by hours, which is why today comes from token counts. The estimate leaves out discounts, credits and Haiku's long-prompt rate, so the total can differ a little from your invoice.

The section refreshes every 15 minutes. Usage that no API key made (the Console workbench) is not listed.
