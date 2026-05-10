# Webhooks

AuAuctions can post Discord embeds to a webhook URL when listings are created or sold. The integration is optional and ships disabled by default. The plugin works fully without it.

All webhook delivery runs on the async executor, so Discord latency or downtime never blocks the main thread or the entity scheduler. Failed requests log a warning and are dropped - they do not crash the plugin or retry.

Configuration lives in `plugins/AuAuctions/webhooks.yml`. Reload it with `/auctions admin reload`.

## Setup

1. In Discord, open **Server Settings > Integrations > Webhooks > New Webhook**.
2. Pick the channel, then click **Copy Webhook URL**. See Discord's [Intro to Webhooks](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) for the full walkthrough.
3. Paste the URL into `webhooks.yml`:

```yaml
url: 'https://discord.com/api/webhooks/123456789/abcdef...'
```

Leave `url` empty (the default) to disable all webhook delivery without touching the per-event flags.

## Top-Level Keys

| Key | Type | Description |
|-----|------|-------------|
| `url` | string | Discord webhook URL. Empty string disables delivery for every event. |
| `listing_created` | section | Embed fired when a player creates a new listing. |
| `listing_purchased` | section | Embed fired when a player buys a listing. |

There is no global `enabled` flag - clearing `url` is the master switch. Each event has its own `enabled` toggle.

## Events

Two events are wired up in code. Listing expiry and admin removal do not fire webhook events in the current build.

### listing_created

Fired from `SellHandler` immediately after a successful listing insert, before the broadcast and success message are sent on the entity thread.

```yaml
listing_created:
  enabled: true
  color: '#00DDFF'
  title: 'New Listing'
  fields:
    seller: '%seller%'
    item: '%amount%x %item%'
    price: '$%price%'
```

Available placeholders: `%seller%`, `%amount%`, `%item%`, `%price%`.

### listing_purchased

Fired from `PurchaseHandler` after the sale is finalized - the buyer has been charged, the seller credited (or queued for offline payout), and the transaction history row written.

```yaml
listing_purchased:
  enabled: true
  color: '#00FF00'
  title: 'Item Purchased'
  fields:
    buyer: '%buyer%'
    seller: '%seller%'
    item: '%amount%x %item%'
    price: '$%price%'
```

Available placeholders: `%buyer%`, `%seller%`, `%amount%`, `%item%`, `%price%`. The seller name is resolved through `PlayerNameCache`, so it works even when the seller is offline.

## Embed Customization

Each event section accepts the following keys:

| Key | Description |
|-----|-------------|
| `enabled` | `true` or `false`. When `false`, the event is skipped without contacting Discord. |
| `color` | Hex color for the embed sidebar, with or without `#`. Falls back to white (`#FFFFFF`) on parse failure. |
| `title` | Embed title. Plain text, no MiniMessage. |
| `fields` | Map of field name to value. Field names are auto-capitalized (`seller` becomes `Seller`). All fields render as inline. |

Field order in Discord follows the YAML order. Add or remove keys freely - every entry under `fields` becomes one inline embed field. Unknown placeholders are left as literal text, so you can mix static labels with `%placeholder%` substitutions.

There is no `description` or `footer` key in this build. The embed payload is `{title, color, fields[]}` only.

## Placeholders

Placeholders use the `%name%` syntax and are resolved per-event. Wrapping `{name}` is **not** substituted by the webhook layer - only `%name%` works in `webhooks.yml` field values.

| Placeholder | `listing_created` | `listing_purchased` |
|-------------|:-----------------:|:-------------------:|
| `%seller%` | yes | yes |
| `%buyer%` | - | yes |
| `%item%` | yes | yes |
| `%amount%` | yes | yes |
| `%price%` | yes | yes |

`%price%` is pre-formatted using the `number_format` setting from `config.yml` (e.g. `1,250` or `1.25k`). Currency symbols are not included - add them in your field template (e.g. `'$%price%'`).

## Async Delivery and Failure Handling

- Every webhook send is dispatched to the plugin's async executor (`async.execute`). The calling thread (entity or async) returns immediately.
- HTTP connect and read timeouts are both 5 seconds.
- Non-2xx responses log `Discord webhook returned <code>` at warning level.
- `IOException` (network errors, DNS failures, malformed URL) logs `Discord webhook failed: <message>` at warning level.
- There is no built-in retry queue. Discord's per-route rate limit (HTTP 429) is treated as a non-2xx warning and the embed is dropped.
- If `url` is empty or the event section is missing, `sendEvent` returns silently before any HTTP work.

If you need guaranteed delivery, run a relay (e.g. a small bot or proxy) against the webhook URL.

## Example Full Config

```yaml
# AuAuctions Discord Webhooks
# Sends embed notifications to a Discord channel when items are listed or purchased.
# Create a webhook in Discord: Server Settings > Integrations > Webhooks > New Webhook
# Paste the webhook URL below. Leave empty to disable.

url: 'https://discord.com/api/webhooks/123456789/abcdefghij'

listing_created:
  enabled: true
  color: '#00DDFF'
  title: 'New Listing'
  fields:
    seller: '%seller%'
    item: '%amount%x %item%'
    price: '$%price%'

listing_purchased:
  enabled: true
  color: '#00FF00'
  title: 'Item Purchased'
  fields:
    buyer: '%buyer%'
    seller: '%seller%'
    item: '%amount%x %item%'
    price: '$%price%'
```

## Reloading

`webhooks.yml` is re-read on `/auctions admin reload`. The `DiscordHook` instance itself is preserved - the executor, file handle, and logger stay the same - only the parsed YAML is swapped in. There is no need to restart the server after editing the file.

## Disabling

- Clear `url` to disable every webhook globally.
- Set `enabled: false` on a single event to suppress just that event.
- Delete a `fields` entry to drop a single field while keeping the embed.
- Removing the `fields` section entirely causes that event to be skipped (the hook returns early when `fields` is null).
