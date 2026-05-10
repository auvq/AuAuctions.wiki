# Configuration

Main config at `plugins/AuAuctions/config.yml`. Messages live in `messages.yml`, categories in `categories.yml`, currencies in `economy.yml`, and GUI layouts in `guis/*.yml`.

Reload with `/ahadmin reload`. A few keys are server-restart only and are noted explicitly below.

---

## Database

### database.type

Database backend. Options: `sqlite`, `mysql`, `mariadb`, `postgresql`. Defaults to `sqlite`.

SQLite is the default and requires no setup. SQLite creates `.db-wal` and `.db-shm` journal files next to the `.db` file - this is normal, do not delete them.

```yaml
database:
  type: sqlite
```

There is no built-in command to migrate between database types. See [Migration](Migration.md).

### database.host

Database hostname. Ignored when `type: sqlite`. Defaults to `localhost`.

```yaml
database:
  host: localhost
```

### database.port

Database port. Ignored when `type: sqlite`. Defaults to `3306`. Use `5432` for PostgreSQL.

```yaml
database:
  port: 3306
```

### database.name

Schema name. Ignored when `type: sqlite`. Defaults to `auauctions`.

```yaml
database:
  name: auauctions
```

### database.username

Database username. Ignored when `type: sqlite`. Defaults to `root`.

```yaml
database:
  username: root
```

### database.password

Database password. Ignored when `type: sqlite`. Defaults to empty string.

```yaml
database:
  password: ''
```

### database.prefix

Prefix prepended to every table name. Useful when sharing a database with other plugins. Defaults to empty string (no prefix).

```yaml
database:
  prefix: 'au_'
```

With `prefix: 'au_'`, tables become `au_listings`, `au_history`, etc.

### database.pool

HikariCP connection pool tuning. These keys are not generated in the default config - add them only if you need to tune. Code defaults below are used when keys are missing.

```yaml
database:
  pool:
    max_size: 4
    min_idle: 1
    max_lifetime: 1800000
    connection_timeout: 5000
```

| Key | Default | Description |
|-----|---------|-------------|
| `max_size` | `4` | Maximum pool connections |
| `min_idle` | `1` | Minimum idle connections kept warm |
| `max_lifetime` | `1800000` | Connection max lifetime in ms (30 minutes) |
| `connection_timeout` | `5000` | Connection acquisition timeout in ms |

Most servers should leave these alone. Increase `max_size` only if you see pool starvation in logs.

---

## Sync

### sync.enabled

Cross-server sync via a shared database. Requires `mysql`, `mariadb`, or `postgresql`. Defaults to `false`.

When enabled, every server polls the changelog table and replicates listing creates, purchases, expiries, and cancels across the network.

```yaml
sync:
  enabled: false
```

SQLite cannot be used for sync because file locks don't span hosts.

### sync.interval

Changelog poll interval in ticks. Defaults to `20` (1 second). Lower values mean tighter cross-server consistency at the cost of more queries.

```yaml
sync:
  interval: 20
```

---

## Auction

### auction.max_listings

Default listing slots per player. Defaults to `3`.

Players can be granted more via `auauctions.limit.<number>` permission - the permission **replaces** the default, it does not add to it. Admins (`auauctions.admin`) get unlimited listings. See [Permissions](Permissions.md).

```yaml
auction:
  max_listings: 3
```

### auction.duration

How long a listing stays on the market before expiring. Format: `<number><s|m|h|d>`. Defaults to `24h`. Falls back to `48h` if the value is malformed.

```yaml
auction:
  duration: 24h
```

Examples: `30s`, `15m`, `12h`, `7d`. Only one unit per value - `1h30m` is not valid.

### auction.deletion_delay

How long expired listings stay in the seller's collection bin before permanent deletion. Defaults to `7d`.

```yaml
auction:
  deletion_delay: 7d
```

After expiry, the listing sits in the seller's My Items GUI marked EXPIRED. The seller has `deletion_delay` time to claim it back. After that the row is deleted.

### auction.min_price

Minimum price a listing can be created at. Defaults to `1`.

```yaml
auction:
  min_price: 1
```

### auction.max_price

Maximum price a listing can be created at. Defaults to `100000000` (100 million).

```yaml
auction:
  max_price: 100000000
```

### auction.tax_exempt_below

Listings priced below this value pay no sales tax. Defaults to `0` (tax everything).

Useful for decimal economies where a tiny listing would round to zero tax anyway, or for letting cheap "starter" listings through tax-free.

```yaml
auction:
  tax_exempt_below: 100
```

Tax rates themselves are configured per-currency in `economy.yml`.

### auction.tax_rounding

How sales tax is rounded. Options: `round` (nearest), `ceil` (up), `floor` (down). Defaults to `round`.

```yaml
auction:
  tax_rounding: round
```

Used internally with 1e6 precision scaling to avoid double-precision drift on huge listings.

### auction.listing_fee

Flat fee charged to the seller when listing an item, separate from sales tax (which is taken on sale). Defaults to `0`.

```yaml
auction:
  listing_fee: 50
```

If the player can't afford the fee, listing is rejected. Refunded if the listing is later removed by an admin during the same session.

### auction.listing_fee_percent

Percentage of the listing price charged when listing, separate from sales tax. Defaults to `0`.

```yaml
auction:
  listing_fee_percent: 1.5
```

Total fee charged on list = `listing_fee + (price * listing_fee_percent / 100)`.

### auction.click_cooldown

Milliseconds between GUI clicks per player to prevent rapid-fire double clicks. Defaults to `150`.

```yaml
auction:
  click_cooldown: 150
```

Set to `0` to disable. Players cannot bypass this.

### auction.max_history

Per-player history entry cap. Defaults to `-1` (unlimited). Not generated in the default config.

```yaml
auction:
  max_history: 100
```

Older entries are pruned when a player exceeds the cap. The global `purge.history_days` still applies regardless.

### auction.show_seller_uuid

Show seller UUIDs in listing detail output. Defaults to `false`. Not generated in the default config. Useful for admin debugging on networks with name changes.

```yaml
auction:
  show_seller_uuid: true
```

---

## Features

### features.history

Transaction history. Persists every buy/sell/cancel/expire to the database and exposes `/ah history`. Defaults to `true`.

When disabled, no history rows are written and the History GUI button is hidden.

```yaml
features:
  history: true
```

### features.stats

Statistics GUI showing per-player buy/sell totals. Defaults to `true`.

Stats are computed from history rows, so this is **automatically forced off** when `features.history: false`.

```yaml
features:
  stats: true
```

### features.favorites

Favorites system: per-player favorite listings, the Favorites sort mode, and right-click to favorite. Defaults to `false`.

```yaml
features:
  favorites: false
```

When disabled, no favorites rows are written, the favorites sort option is hidden, and right-click is a no-op.

### features.inbox

Notification inbox for non-critical events (sale alerts, expiry reminders). Defaults to `false`.

```yaml
features:
  inbox: false
```

When disabled, the inbox button is hidden and informational notifications are skipped. Critical notifications (refund pending, payment failed, pending offline payment) **always write** regardless of this flag - they're required for correctness, not UX.

---

## Formatting

### formatting.numbers

Number display style. Options: `short` (1.2M), `comma` (1,234,567), `raw` (1234567). Defaults to `short`.

```yaml
formatting:
  numbers: short
```

Old numeric values (`0`, `1`, `2`) still work for backwards compatibility.

### formatting.time

Time duration display style. Options: `short` (12h 30m 15s), `clock` (12:30:00), `text` (12 hours 30 minutes). Defaults to `short`.

```yaml
formatting:
  time: short
```

Old numeric values (`1`, `2`, `3`) still work for backwards compatibility.

### formatting.time_show_seconds

Whether time displays include seconds. Defaults to `true`.

When `false`, time updates once per minute instead of every second - best for performance on large servers. Listings near expiry will show `"0m"` for the final 60 seconds before expiring.

```yaml
formatting:
  time_show_seconds: true
```

### formatting.date

Timestamp format used in history, notifications, and the admin audit log. Defaults to `'yyyy-MM-dd HH:mm:ss'`. Uses Java `DateTimeFormatter` pattern syntax.

```yaml
formatting:
  date: 'yyyy-MM-dd HH:mm:ss'
```

Examples: `'MM/dd/yy HH:mm'`, `'dd MMM HH:mm'`, `'yyyy-MM-dd''T''HH:mm:ssXXX'`.

---

## Sounds

Configurable Minecraft sound keys for every event. Played at the player's location with volume 1, pitch 1.

```yaml
sounds:
  menu_open: entity.chicken.egg
  purchase_success: entity.experience_orb.pickup
  purchase_deny: entity.villager.no
  sell_success: entity.experience_orb.pickup
  sell_deny: entity.villager.no
  cancel_listing: block.note_block.pling
  collect_item: entity.experience_orb.pickup
  sort_cycle: ui.button.click
  category_cycle: ui.button.click
  favorite_toggle: block.note_block.pling
```

| Key | Default | Plays when |
|-----|---------|-----------|
| `menu_open` | `entity.chicken.egg` | Any auction GUI opens |
| `purchase_success` | `entity.experience_orb.pickup` | Buy succeeds |
| `purchase_deny` | `entity.villager.no` | Buy fails (no funds, sold out) |
| `sell_success` | `entity.experience_orb.pickup` | List succeeds |
| `sell_deny` | `entity.villager.no` | List fails (blacklist, slot cap, fee) |
| `cancel_listing` | `block.note_block.pling` | Player cancels their own listing |
| `collect_item` | `entity.experience_orb.pickup` | Player claims from collection bin |
| `sort_cycle` | `ui.button.click` | Sort button clicked |
| `category_cycle` | `ui.button.click` | Category button clicked |
| `favorite_toggle` | `block.note_block.pling` | Right-click to favorite/unfavorite |

Set any sound to `''` (empty string) to disable it.

---

## Search

### search.max_length

Maximum characters allowed in a search query. Defaults to `32`. Queries longer than this are silently capped - players are not shown an error.

```yaml
search:
  max_length: 32
```

### search.normalize_small_caps

Auto-converts small caps Unicode characters to normal text before matching. Defaults to `true`. When enabled, searching `ᴅɪᴀᴍᴏɴᴅ` matches `Diamond`.

```yaml
search:
  normalize_small_caps: true
```

Useful because most server GUIs use small caps in titles and lore, so players often copy that text into search.

### search.suggest_offline_sellers

Whether `/ah view <player>` tab completion includes offline players who currently have active listings. Defaults to `true`. Set to `false` to only suggest online players.

```yaml
search:
  suggest_offline_sellers: true
```

### search.sign_search

Use a sign GUI for search input instead of chat. Defaults to `false`. Requires the [PacketEvents](https://modrinth.com/plugin/packetevents) plugin installed on the server.

```yaml
search:
  sign_search: true
```

**Requires a full server restart to apply** - `/ahadmin reload` will not pick up changes to this key, since the sign hook is registered once during plugin enable.

### search.sign_sell

Use a sign GUI for the price input on sell instead of chat. Defaults to `false`. Same requirements as `sign_search`.

```yaml
search:
  sign_sell: true
```

**Requires a full server restart to apply.**

### search.sign_lines

Lines pre-filled on the sign GUI. The first empty line is where the player types.

```yaml
search:
  sign_lines:
    search:
      - ''
      - '↑↑↑↑↑↑↑↑↑↑'
      - 'Search'
      - ''
    sell:
      - ''
      - '↑↑↑↑↑↑↑↑↑↑'
      - 'Enter price'
      - ''
```

### search.aliases

Custom search shortcuts. Typing the alias name matches all listed material patterns.

```yaml
search:
  aliases:
    'armor, armour, set':
      - '*_HELMET'
      - '*_CHESTPLATE'
      - '*_LEGGINGS'
      - '*_BOOTS'
    tools:
      - '*_PICKAXE'
      - '*_AXE'
      - '*_SHOVEL'
      - '*_HOE'
    gapple:
      - '*GOLDEN_APPLE'
    'godapple, god apple':
      - ENCHANTED_GOLDEN_APPLE
```

Comma-separated keys (`'armor, armour, set'`) share the same patterns - typing any of those names matches the same set.

Wildcard `*` works at start, end, or both of a pattern. `*_SWORD` matches `DIAMOND_SWORD`, `IRON_SWORD`, etc. `*COMMAND_BLOCK` matches all command block variants. `*GOLDEN*` matches anything containing GOLDEN.

**Prefix matching:** if the player types at least 3 characters and no exact alias match exists, the first alias whose name starts with the typed string is used. Typing `armo` matches the `armor` alias. This does **not** apply to single-name aliases shorter than 3 chars.

### search.enchant_aliases

Short forms for enchantment names. Typing the alias plus a digit matches enchant-and-level. Without a digit, any level matches.

```yaml
search:
  enchant_aliases:
    prot: PROTECTION
    sharp: SHARPNESS
    unb: UNBREAKING
    men: MENDING
    eff: EFFICIENCY
    fort: FORTUNE
```

Keys are the short form players type (case-insensitive). Values are Minecraft enchantment keys from the `minecraft:` namespace. The full default map ships with 30+ aliases including all protection variants, weapon enchants, tool enchants, bow/crossbow enchants, fishing, trident, and 1.21 mace enchants.

Multi-term: `prot4 unb3 mending` returns items with **all three** matching. Each token splits on whitespace and AND-matches independently.

Single tokens can match via item name, material, enchantment, potion effect, seller name, shulker contents, or a search alias.

Full enchant keys (e.g. `protection4`, `fire_protection2`) work without needing an alias defined.

Roman numerals are not accepted in search input - use digits.

Enchant alias lookup is **exact only** - prefix matching does not apply to enchant aliases. Type the full alias or the enchant key.

Tab completion on `/ah search` suggests material names and enchant+level combos starting with the current token.

---

## Blacklist

Materials that cannot be listed. Each entry is a map with `material` and/or `name` keys.

```yaml
blacklist:
  - material: BARRIER
  - material: BEDROCK
  - material: COMMAND_BLOCK
  - material: '*COMMAND_BLOCK'
  - material: STRUCTURE_BLOCK
  - material: JIGSAW
```

Wildcards work at start, end, or both of the pattern:

| Pattern | Matches |
|---------|---------|
| `BARRIER` | exactly `BARRIER` |
| `*COMMAND_BLOCK` | anything ending in `COMMAND_BLOCK` |
| `IRON_*` | anything starting with `IRON_` |
| `*SHULKER*` | anything containing `SHULKER` |

The optional `name` key blocks items whose **display name** matches a wildcard pattern, useful for blocking custom-named items independent of material:

```yaml
blacklist:
  - name: '*Spawner*'
  - material: PAPER
    name: '*Quest*'
```

When both `material` and `name` are present, either match blocks the item.

Blacklist checks recurse into shulker boxes, bundles, and other container items up to depth 3. Listing a shulker that contains a barrier is rejected.

---

## Command Block

Blocks player commands while the auction GUI is open. Prevents cross-plugin economy exploits where a player could buy from the AH and a shop simultaneously, or trigger a cooldown-based command race during a transaction.

### command_block.enabled

Defaults to `true`.

```yaml
command_block:
  enabled: true
```

Players with `auauctions.bypass.commandblock` are exempt.

### command_block.message

Message shown when a blocked command is attempted. MiniMessage format. Defaults to `'<red>Close the auction house before running commands.'`.

```yaml
command_block:
  message: '<red>Close the auction house before running commands.'
```

### command_block.whitelist

Commands allowed while the GUI is open. Listed without the leading `/`. Matched against the **first** word of the command (subcommands and arguments are ignored).

```yaml
command_block:
  whitelist:
    - msg
    - tell
    - r
    - reply
    - whisper
    - w
    - helpop
    - ignore
```

Default whitelist is the eight chat commands above so players can still reply to messages while browsing.

---

## Commands

Customise the base commands and their aliases.

```yaml
commands:
  auction:
    - ah
    - auctionhouse
  admin:
    - ahadmin
    - auctionadmin
```

The first entry in each list is the primary command. The rest are aliases and resolve identically. Defaults if the list is empty: `[ah, auctionhouse, auction]` for player commands and `[ahadmin, auctionadmin]` for admin commands.

Changes to this section apply on plugin reload. Existing command registrations from previous launches are released on plugin disable.

---

## Purge

Auto-cleanup of old database rows. Runs once on startup and then daily.

### purge.enabled

Defaults to `true`. Set to `false` to retain all data forever (you'll want manual cleanup eventually).

```yaml
purge:
  enabled: true
```

### purge.collection_days

Days before unclaimed collection items (sold-but-uncollected money, expired-but-uncollected items) are deleted. Defaults to `30`.

```yaml
purge:
  collection_days: 30
```

This is the deadline after which a player loses items they never collected from the bin. Set generously - affected players will not be refunded.

### purge.history_days

Days before transaction history rows are deleted. Defaults to `90`.

```yaml
purge:
  history_days: 90
```

Deleting old history shrinks the stats GUI's "all-time" totals. If you want lifetime stats, set high or to a year-equivalent.

### purge.notification_days

Days before notification inbox rows are deleted. Defaults to `14`.

```yaml
purge:
  notification_days: 14
```

Notifications are short-lived by design.

### purge.listing_days

Days before completed (sold or cancelled) listing rows are deleted. Defaults to `30`.

```yaml
purge:
  listing_days: 30
```

Cancelled and sold listings are retained briefly so cross-server sync can reconcile, then purged.

---

## Priority

VIP listing priority. Higher-priority listings appear first in the browse GUI before any sort is applied.

### priority.enabled

Defaults to `false`.

```yaml
priority:
  enabled: false
```

When enabled, give players `auauctions.priority.1` through `auauctions.priority.10`. The plugin checks permissions from `auauctions.priority.10` down to `auauctions.priority.1` - the first match wins. Players without any priority permission get priority 0.

Example: give `auauctions.priority.5` to VIP rank, `auauctions.priority.10` to MVP rank. MVP listings appear above VIP listings, which appear above default listings. Within each tier, the configured sort applies.

Priority is captured **at list time** based on the seller's permissions in that moment. Changing a player's rank after listing does not retroactively shift their existing listings.

See [Permissions](Permissions.md) for the full permission table.

---

## GUI

Controls when the **set of visible items** (listings) updates in already-open menus. Countdown timers, prices, and other dynamic placeholders always tick once per second per player regardless of this setting.

### gui.content_refresh

Refresh mode. Options: `manual`, `realtime`, `interval`. Defaults to `manual`.

```yaml
gui:
  content_refresh: manual
```

| Mode | Behavior |
|------|----------|
| `manual` | Items only update on page nav, filter change, sort change, or reopen. Listings never shift under the player's cursor. Best UX on busy servers. DonutSMP-style. **Default.** |
| `realtime` | Items update immediately when listings are bought, expire, or are created. Best on small servers. Higher CPU cost, items shift while hovering. |
| `interval` | Items refresh every `content_refresh_interval` ticks. Middle-ground between manual and realtime. |

Invalid values fall back to `manual` with a warning logged.

### gui.content_refresh_interval

Ticks between content refreshes when `content_refresh: interval`. Defaults to `100` (5 seconds). Minimum `20` - values below 20 are clamped up with a warning.

```yaml
gui:
  content_refresh_interval: 100
```

Ignored when `content_refresh` is `manual` or `realtime`. 20 ticks = 1 second.

### Legacy GUI keys

The plugin auto-migrates older config keys on load and logs the conversion:

| Legacy key | Maps to | New value |
|------------|---------|-----------|
| `gui.refresh_mode: static` | `gui.content_refresh` | `manual` |
| `gui.refresh_mode: partial` | `gui.content_refresh` | `interval` |
| `gui.refresh_mode: fully_dynamic` | `gui.content_refresh` | `realtime` |
| `gui.partial_interval` | `gui.content_refresh_interval` | (clamped to >= 20) |

Migration is read-only - your file isn't rewritten. Update the keys yourself when convenient.

---

## show_economy_alerts

Whether economy detection alerts are shown to admins on join. Defaults to `false`.

```yaml
show_economy_alerts: false
```

When `true`, players with `auauctions.admin` see a startup-time summary of detected currency providers (Vault, CoinsEngine, PlayerPoints, etc.) and any conflicts. Run `/ahadmin dismissalert` to disable the alert permanently for that admin.

This is a top-level key, **not** nested under any section.

---

## Item Lifecycle

Listings move through these states:

1. **ACTIVE** - listed by the player, browsable by buyers.
2. **EXPIRED** - past `auction.duration`. Sits in the seller's My Items GUI marked EXPIRED. Click to collect or right-click to relist (relist consumes another listing slot).
3. **DELETED** - past `auction.deletion_delay` after expiry. Permanently removed from the database. The seller had `deletion_delay` time to claim and didn't.

Players must always have inventory space to buy, cancel, or collect - there is no overflow safety net. Items that fail to fit on collection go back into the collection bin. `/ah collect` is a synonym for opening My Items.

---

## Messages

All player-facing text lives in `plugins/AuAuctions/messages.yml` using MiniMessage format. Internal placeholders use `{name}`, MiniMessage tags use `<tag>`, PlaceholderAPI uses `%placeholder%`.

### prefix

The `prefix` key in `messages.yml` defines the plugin prefix used in admin and system messages. Resolved automatically via the `<prefix>` MiniMessage tag for every parsed message.

```yaml
prefix: '<gold>AuAuctions <dark_gray>> '
```

Include `<prefix>` in any custom message string to use it.

### Broadcasts

Server-wide messages triggered on sell/buy events. Set to empty string to disable.

```yaml
broadcast:
  sell: ''
  buy: ''
  actionbar_sell: ''
  actionbar_buy: ''
```

| Key | Description |
|-----|-------------|
| `broadcast.sell` | Chat message broadcast when a player lists an item |
| `broadcast.buy` | Chat message broadcast when a player buys an item |
| `broadcast.actionbar_sell` | Action bar broadcast to all players on list |
| `broadcast.actionbar_buy` | Action bar broadcast to all players on buy |

### Action Bar Popups

Per-player action bar messages shown only to the player performing the action. Set to empty string to disable.

```yaml
actionbar:
  list: '<green>Listed <gold>{amount}x {item} <green>for {formatted_price}'
  buy: '<green>Purchased <gold>{amount}x {item} <green>for {formatted_price}'
  sold: '<green>{buyer} bought your <gold>{amount}x {item}<green>!'
```

### Available Placeholders

Broadcast and action bar messages support: `{amount}`, `{item}`, `{player}`, `{price}`, `{formatted_price}`, `{buyer}`.

For the full message catalogue, open `messages.yml` in-place - every key is documented inline.
