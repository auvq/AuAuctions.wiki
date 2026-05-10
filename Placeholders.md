# Placeholders

AuAuctions uses three distinct placeholder formats. Knowing which format applies in which file is the difference between a working config and a broken lore line.

| Format | Purpose | Resolved by | Example |
|--------|---------|-------------|---------|
| `<tag>` | MiniMessage formatting (colors, bold, click/hover, gradients) | Adventure MiniMessage parser | `<green>`, `<gold>`, `<bold>`, `<gradient:gold:yellow>` |
| `{placeholder}` | Internal AuAuctions values in GUI lore, titles, messages, broadcasts, action bars | AuAuctions itself | `{price}`, `{seller}`, `{page}`, `{time_left}` |
| `%placeholder%` | PlaceholderAPI (external plugins, scoreboards, chat plugins) | PlaceholderAPI | `%auauctions_sell_count%`, `%vault_eco_balance%` |

**Compatibility note.** Internal AuAuctions placeholders accept both `{x}` and `%x%` syntax in configs. This means you can write `{price}` or `%price%` inside a lore line and both will resolve. The curly form is recommended for AuAuctions-internal slots; reserve `%...%` for true PlaceholderAPI variables so other plugins don't accidentally consume your placeholders.

PlaceholderAPI variables (e.g. `%vault_eco_balance%`, `%player_name%`, `%luckperms_primary_group_name%`) work anywhere AuAuctions parses MiniMessage, including listing lore, GUI titles, and `messages.yml` strings.

---

## PlaceholderAPI: `auauctions_*`

Install PlaceholderAPI and these placeholders become available to every PAPI-aware plugin (scoreboards, chat formatters, holograms, tab plugins, AuMenus, etc.).

| Placeholder | Description | Example value |
|-------------|-------------|---------------|
| `%auauctions_sell_count%` | Player's active listing count. Alias of `active_count`. | `3` |
| `%auauctions_sell_limit%` | Effective max listings (base limit + permission bonus + admin extra). | `28` |
| `%auauctions_active_count%` | Player's active listing count. | `3` |
| `%auauctions_expired_count%` | Player's expired listing count. | `1` |
| `%auauctions_total_listings%` | Global active+expired count in the in-memory cache. | `142` |
| `%auauctions_selected_category%` | Current category filter, capitalized. | `Weapons` |
| `%auauctions_selected_category_raw%` | Current category filter, lowercase. | `weapons` |
| `%auauctions_selected_sorting%` | Current sort mode, capitalized. | `Newest` |
| `%auauctions_selected_sorting_raw%` | Current sort mode, lowercase. | `newest` |
| `%auauctions_selected_currency%` | Current currency filter, capitalized. | `Vault` |
| `%auauctions_selected_currency_raw%` | Current currency filter, lowercase. | `vault` |
| `%auauctions_total_earned%` | Lifetime total earned from sales (DB-backed). | `125000` |
| `%auauctions_total_spent%` | Lifetime total spent on purchases. | `87500` |
| `%auauctions_bought_count%` | Lifetime number of items bought. | `42` |
| `%auauctions_sold_count_lifetime%` | Lifetime number of items sold. | `27` |

### Caching and freshness

| Placeholder group | Cache TTL | First-lookup behavior |
|-------------------|-----------|----------------------|
| `sell_count`, `active_count`, `total_listings` | None - read directly from in-memory cache | Always fresh |
| `selected_category`, `selected_sorting`, `selected_currency` (and `_raw`) | None - per-player session state | Fresh, defaults to `All`/`Newest`/`Vault` until changed |
| `expired_count` | 10 seconds | Counts in-memory expired listings; first call computes synchronously |
| `sell_limit` | 30 seconds | First call hits DB asynchronously; falls back to base `max_listings` for offline players |
| `total_earned`, `total_spent`, `bought_count`, `sold_count_lifetime` | 30 seconds | First lookup returns `0` and triggers async DB fetch - second lookup ~30s later returns the real number |

If you use stats placeholders on a hologram or scoreboard that updates every tick, the value will appear as `0` for ~1s on first display, then populate. This is intentional - it keeps the entity thread free of synchronous SQL.

### Example: scoreboard usage

```yaml
# FeatherBoard / Aurelium / etc.
title: "&6&lAUCTION HOUSE"
lines:
  - "&7Listed: &e%auauctions_active_count%&7/&e%auauctions_sell_limit%"
  - "&7Earned: &a$%auauctions_total_earned%"
  - "&7Sold: &e%auauctions_sold_count_lifetime% &7items"
  - "&7Filter: &b%auauctions_selected_category%"
```

---

## Internal Placeholders

Internal placeholders work in AuAuctions' own configs: GUI lore (`guis/*.yml`), GUI titles, `messages.yml`, action bars, broadcasts, and listing lore templates. Each placeholder is only valid in specific contexts - using `{seller}` in a `sell.success` message, for example, will leave the literal text `{seller}` because the seller is the executing player.

### GUI Titles

Available in every paginated menu's `title:` field.

| Placeholder | Description |
|-------------|-------------|
| `{page}` | Current page number (1-indexed). |
| `{max_page}` | Total page count. |
| `{item}` | Confirm/admin removal GUIs only - name of the listing item being acted on. |

```yaml
title: 'ᴀᴜᴄᴛɪᴏɴ ʜᴏᴜꜱᴇ ({page}/{max_page})'
```

### Listing Lore (browse / favorites / my-items)

Used inside `listing_lore.default`, `listing_lore.own`, `listing_lore.staff`, `listing_lore.active`, and `listing_lore.expired` blocks.

| Placeholder | Description |
|-------------|-------------|
| `{lore}` | Original item lore (each line preserved). Replace this with the item's vanilla/custom lore. |
| `{amount}` | Stack amount of the listed item. |
| `{price}` | Numeric price formatted with `number_format` setting (e.g. `1.5K`, `1500`). |
| `{formatted_price}` | Price wrapped in the currency's `format` template (e.g. `$1.5K`, `1.5K coins`). |
| `{seller}` | Seller name (MiniMessage tags stripped for safety). |
| `{currency}` | Currency identifier (e.g. `vault`, `coins`, `tokens`). |
| `{time_left}` | Human-readable remaining duration (`5h 12m`, `45s`). Auto-refreshes in-place. |
| `{deletion}` | Time until permanent deletion (after expiry grace period). Auto-refreshes. |
| `{tax}` | Tax amount as a formatted number. |
| `{tax_percent}` | Tax rate as a percent (`5`, `12`). |

```yaml
listing_lore:
  default:
    - ''
    - '{lore}'
    - ''
    - '<white>Price: {formatted_price}'
    - '<white>Seller: <gold>{seller}'
    - '<white>Expires: <gray>{time_left}'
    - ''
    - '<yellow>Click to purchase'
```

### Transaction Entry Lore (history.yml)

| Placeholder | Description |
|-------------|-------------|
| `{lore}` | Original item lore. |
| `{seller}` | Seller name. |
| `{buyer}` | Buyer name. |
| `{price}` | Numeric price. |
| `{formatted_price}` | Price with currency formatting. |
| `{date}` | Sale date - formatted by `Settings.dateFormat`. |

### Confirm GUI (confirm.yml)

The confirm dialog supports the listing-lore placeholders in `lore:`, plus tax-aware placeholders inside the conditional `tax_lore:` block.

| Placeholder | Context | Description |
|-------------|---------|-------------|
| `{formatted_price}` | `lore`, `tax_lore` | Price the buyer pays. |
| `{price}` | `lore`, `tax_lore` | Raw numeric price. |
| `{tax}` | `lore`, `tax_lore` | Tax amount. |
| `{tax_percent}` | `lore`, `tax_lore` | Tax rate as a percent. |
| `{formatted_seller_receives}` | `tax_lore` | Net amount the seller will receive after tax. |
| `{seller_receives}` | `tax_lore` | Net amount as a raw number. |
| `{item}` | Title only | Listing item name. |

`tax_lore` lines are only appended when the currency's tax rate is `> 0`. If you delete `tax_lore` entirely, the default fallback (`Tax: <red>{tax_percent}%` / `Seller receives: <gold>{formatted_seller_receives}`) is used.

### Browse Buttons

Sort, category, currency-filter and search buttons each have their own placeholders, replaced inside the corresponding lore strings.

| Button | Placeholder | Description |
|--------|-------------|-------------|
| Search (`items.search`) | `{query}` | Current search query (sanitized). Resolves in `lore_query`. |
| Search (`items.search`) | `{player}` | Filter-by-player name. Resolves in `lore_player` when viewing another player's listings. |
| Category (`items.category`) | `{category}` | Currently selected category. Resolves in `lore_current`. |
| Category (`items.category`) | `{name}` | Loop variable - substituted once per category in `lore_active` / `lore_inactive`. The `all_label` config key controls how the "All" option is rendered. |
| Currency filter (`items.currency_filter`) | `{currency}` | Currently selected currency. Resolves in `lore_current`. |
| Currency filter (`items.currency_filter`) | `{name}` | Loop variable - substituted per currency in `lore_active` / `lore_inactive`. |
| Page header / footer (browse, my_items) | `{sell_count}`, `{sell_limit}` | Available inside lore strings (currently used in the page header item if defined). |

### Notification Items (notifications.yml)

| Placeholder | Description |
|-------------|-------------|
| `{type}` | Notification type label (e.g. `sold`, `expired`, `outbid`). |
| `{message}` | Notification body text (sanitized). |
| `{date}` | Notification timestamp. |

### Stats GUI (stats.yml)

| Placeholder | Description |
|-------------|-------------|
| `{sold_count}` | Lifetime items sold by viewer. |
| `{bought_count}` | Lifetime items bought by viewer. |
| `{total_earned}` | Lifetime earnings (formatted number). |
| `{total_spent}` | Lifetime spending (formatted number). |
| `{active_count}` | Active listings by viewer. |
| `{total_active}` | Server-wide active listing count. |
| `{today_count}` | Transactions completed today. |
| `{total_volume}` | Total volume traded (formatted number). |

---

## messages.yml

`messages.yml` defines every chat message, broadcast, and action bar string. The header at the top of the file lists the placeholders available per section. Reproduced here with the source of each value.

### `sell.*`

| Placeholder | Source |
|-------------|--------|
| `{item}` | Listed item display name. |
| `{amount}` | Stack count. |
| `{formatted_price}` | Listing price with currency formatting. |
| `{fee}` | Listing fee paid (or required). |
| `{min}` | Minimum allowed price (price-too-low error). |
| `{max}` | Maximum allowed price (price-too-high error). |
| `{current}` | Player's current active listing count (limit error). |
| `{limit}` | Player's max listing slots (limit error). |

### `buy.*`

| Placeholder | Source |
|-------------|--------|
| `{item}` | Item display name. |
| `{amount}` | Stack count. |
| `{formatted_price}` | Price paid. |
| `{player}` | Buyer or seller name (context-dependent). |
| `{price}` | Raw numeric price. |
| `{tax_percent}` | Tax rate applied. |

### `notify.*`

Sent to sellers when their items sell, expire, or are otherwise affected.

| Placeholder | Source |
|-------------|--------|
| `{item}` | Affected item name. |
| `{amount}` | Stack count or money amount (context-dependent - see `payment_failed`). |
| `{formatted_price}` | Sale price. |
| `{buyer}` | Buyer name. |
| `{count}` | Number of expired listings (used in `join_expired`). |
| `{xp_amount}` | XP delivered (used in `xp_received`). |
| `{tax_percent}` | Tax rate (used in `sold_tax`). |
| `{player}` | Generic player reference. |

### `collect.*`

| Placeholder | Source |
|-------------|--------|
| `{item}` | Item claimed from collection bin. |
| `{count}` | Total items claimed when bulk-claiming. |

### `my_items.*`

| Placeholder | Source |
|-------------|--------|
| `{item}` | Item name (collected, returned, etc.). |

### `error.*`

| Placeholder | Source |
|-------------|--------|
| `{menu}` | Menu name (used in `unknown_menu`). |

### `admin.*`

| Placeholder | Source |
|-------------|--------|
| `{player}` | Target player. |
| `{amount}` | Slot count or quantity. |
| `{plugin}` | Source plugin name during conversion (`axauctions`, `fadah`). |
| `{imported}` | Listings successfully imported. |
| `{failed}` | Listings that failed to import. |
| `{error}` | Error detail string. |
| `{currencies}` | Comma-separated list of registered currencies (multi-currency alert). |
| `{latest}` | Latest available plugin version. |
| `{current}` | Currently installed plugin version. |

### `broadcast.*`

Server-wide broadcasts when listings are created or sold. Empty values disable the broadcast.

| Placeholder | Source |
|-------------|--------|
| `{item}` | Item name. |
| `{amount}` | Stack count. |
| `{formatted_price}` | Price. |
| `{seller}` | Seller name. |
| `{buyer}` | Buyer name. |
| `{player}` | Generic player reference. |
| `{price}` | Raw numeric price. |
| `{tax_percent}` | Tax rate. |

### `actionbar.*`

Above-hotbar popups when listing or buying. Empty values disable the popup.

| Placeholder | Source |
|-------------|--------|
| `{item}` | Item name. |
| `{amount}` | Stack count. |
| `{formatted_price}` | Price. |
| `{buyer}` | Buyer name (used in `sold` only). |
| `{price}` | Raw numeric price. |
| `{tax_percent}` | Tax rate. |

---

## Per-Listing Lore Example

Combining everything - a fully customized browse listing with tax-aware lore, a refresh-aware timer, and inline PAPI usage:

```yaml
# guis/main.yml
title: 'ᴀᴜᴄᴛɪᴏɴ ʜᴏᴜꜱᴇ <dark_gray>| <gold>{page}<gray>/<gold>{max_page}'

listing_lore:
  default:
    - ''
    - '{lore}'
    - ''
    - '<white>Price: {formatted_price}'
    - '<white>Tax: <red>{tax_percent}%'
    - '<dark_gray>Seller receives <gray>(approx)<dark_gray>: <gold>{price}'
    - ''
    - '<white>Seller: <gold>{seller}'
    - '<white>Currency: <aqua>{currency}'
    - '<white>Quantity: <gold>{amount}x'
    - '<white>Expires in: <gray>{time_left}'
    - ''
    - '<yellow>Left click to purchase'
    - '<yellow>Right click to favorite'

  own:
    - ''
    - '{lore}'
    - ''
    - '<white>Price: {formatted_price}'
    - '<white>Expires: <gray>{time_left}'
    - '<dark_gray>Auto-deletes in <gray>{deletion}'
    - ''
    - '<yellow>Click to manage'
```

```yaml
# guis/confirm.yml
title: 'ᴘᴜʀᴄʜᴀꜱᴇ <dark_gray>| <gold>{item}'

small:
  size: 27
  items:
    confirm:
      slot: 11
      material: LIME_STAINED_GLASS_PANE
      name: '<green>ᴄᴏɴꜰɪʀᴍ ᴘᴜʀᴄʜᴀꜱᴇ'
      lore:
        - ''
        - '<white>Total: <gold>{formatted_price}'
        - ''
        - '<yellow>Click to buy'
      tax_lore:
        - '<dark_gray>'
        - '<white>Tax rate: <red>{tax_percent}%'
        - '<white>Seller receives: <gold>{formatted_seller_receives}'
      action: confirm_purchase
      sound: ui.button.click
```

```yaml
# messages.yml
sell:
  success: '<prefix><gray>Listed <gold>{amount}x {item}</gold> for {formatted_price}<gray>.'
  limit_reached: '<red>Listing limit reached <dark_gray>({current}/{limit})'

notify:
  sold_tax: '<prefix><gray>{buyer} bought your <gold>{amount}x {item}</gold> for <gold>{formatted_price} <dark_gray>({tax_percent}% tax)'

actionbar:
  list: '<green>Listed <gold>{amount}x {item} <green>for {formatted_price}'
```

```yaml
# Mixing AuAuctions internals with PlaceholderAPI
# (works anywhere AuAuctions parses MiniMessage)
listing_lore:
  default:
    - '{lore}'
    - ''
    - '<white>Price: {formatted_price}'
    - '<white>Your balance: <green>$%vault_eco_balance_formatted%'
    - '<white>Your rank: <yellow>%luckperms_primary_group_name%'
    - ''
    - '<yellow>Click to purchase'
```

---

## Tips and Gotchas

- **Refresh-aware timers.** `{time_left}` and `{deletion}` are replaced in-place every tick by `PaginatedGui` - they don't re-render the entire item, so they're cheap. Only the first matching line per template is treated as the timer line.
- **Italic prefix.** All GUI lore is parsed with a leading `<!italic>` tag. Vanilla Minecraft italicizes lore by default; remove italics with `<italic>` if you want a particular line italic.
- **MiniMessage stripping.** Seller and player names are passed through `MINI.stripTags()` before substitution, so a player named `<rainbow>` cannot inject formatting into other players' lore.
- **Empty broadcasts/actionbars.** Set `broadcast.sell: ''` or `actionbar.list: ''` to disable that message entirely.
- **Section restrictions.** A placeholder only resolves in the section listed in its table. `{seller}` will not work in a `sell.success` message because the listing has no separate seller - the sender *is* the seller. Use `{player}` or `%player_name%` instead.
- **PAPI availability.** Without PlaceholderAPI installed, `%vault_eco_balance%` and friends print literally. `%auauctions_*%` itself only registers when PlaceholderAPI is loaded.

---

## See Also

- [GUIs](GUIs.md) - full list of YAML keys per menu, item structure, slot ranges.
- [Configuration](Configuration.md) - `number_format`, `time_format`, `date_format` settings that drive how `{price}` and `{time_left}` render.
- [Economy](Economy.md) - currency `format` template (where `{price}` becomes `{formatted_price}`).
- [Commands](Commands.md) - `/ah open <menu>` and admin `forceopen` use the menu names listed in `error.unknown_menu`.
