# Commands

Player command: `/ah` (default aliases: `/auctionhouse`)

Admin command: `/ahadmin` (default alias: `/auctionadmin`)

Aliases are configurable in `config.yml` under `commands.auction` and `commands.admin`. The first entry in each list is the primary command name; the rest become Bukkit aliases. All examples below use the defaults.

## Player Commands

| Command | Arguments | Permission | Description |
|---------|-----------|------------|-------------|
| `/ah` | | `auauctions.use` | Open the browse GUI. |
| `/ah <query>` | `<query...>` | `auauctions.use` | Greedy fallback: anything that is not a known subcommand is treated as a search query and opens browse with that filter. |
| `/ah sell` | | `auauctions.sell` | Open the sell GUI for the held item. |
| `/ah sell` | `<price> [amount]` | `auauctions.sell` | List the held item at the given price. `amount` (1-64) lists from a stack and defaults to the held stack size. With multiple currencies enabled, opens the currency selector instead of listing immediately. |
| `/ah search` | | `auauctions.search` | No-arg form prints player help (use `/ah` to open browse). |
| `/ah search` | `<query...>` | `auauctions.search` | Open browse pre-filtered by `<query>`. Greedy multi-word string. Length is silently capped to `search_max_length`. |
| `/ah view` | `<player>` | `auauctions.view` | Open browse showing only `<player>`'s active listings. Online players resolve immediately; offline names resolve async via Bukkit OfflinePlayer. |
| `/ah history` | | `auauctions.history` | Open transaction history. Hidden unless `features.history: true`. |
| `/ah collect` | | `auauctions.collect` | Synonym for opening My Items (collection of unsold/expired/cancelled items waiting to be reclaimed). |
| `/ah inbox` | | `auauctions.inbox` | Open the notification inbox. Hidden unless `features.inbox: true`. |
| `/ah notifications` | | `auauctions.inbox` | Identical to `/ah inbox`. |
| `/ah favorites` | | `auauctions.favorites` | Open the favorites GUI. Hidden unless `features.favorites: true`. |
| `/ah stats` | | `auauctions.stats` | Open the stats GUI. Hidden unless `features.stats: true`. |
| `/ah open` | `<menu>` | `auauctions.open` | Open a named menu directly. Valid: `main`, `sell`, `my_items`, `history`, `collection`, `favorites`, `stats`, `notifications`. Senders without `auauctions.open` fall through to a normal browse open (the literal `open <menu>` becomes the search query). |
| `/ah help` | | `auauctions.use` | Print the player help (lines from `messages.yml` `help.player`). |

Feature-gated subcommands (`history`, `inbox`/`notifications`, `favorites`, `stats`) are silently hidden from tab completion when the feature is disabled in config. `/ah open <menu>` likewise rejects disabled menus and the suggestion list omits them.

## Admin Commands

| Command | Arguments | Permission | Description |
|---------|-----------|------------|-------------|
| `/ahadmin` | | `auauctions.admin` | Print admin help (`messages.yml` `help.admin`). |
| `/ahadmin reload` | | `auauctions.admin.reload` | Reload `config.yml`, `messages.yml`, GUI definitions, currency hooks, and warm caches. |
| `/ahadmin audit` | | `auauctions.admin.audit` | Print the 20 most recent audit entries (admin removals, force claims, imports). |
| `/ahadmin forceopen` | `<player>` | `auauctions.admin.forceopen` | Open the main browse GUI on the target player's screen. Target must be online. |
| `/ahadmin forceopen` | `<player> <menu>` | `auauctions.admin.forceopen` | Open a specific menu on the target. Valid menus: `main`, `my_items` (alias `myitems`), `history`, `collection` (alias `collect`, opens My Items), `stats`, `notifications` (alias `inbox`). |
| `/ahadmin history` | `<player>` | `auauctions.admin.history` | Open another player's transaction history GUI for the sender. Player-only command; resolves offline UUIDs async. |
| `/ahadmin import` | `<axauctions\|fadah>` | `auauctions.admin.convert` | Import all active listings from a foreign auction-house plugin into AuAuctions. See [Migration](Migration.md). |
| `/ahadmin import axauctions confirm` | | `auauctions.admin.convert` | Bypass the lock warning when AxAuctions is running. Disables the AxAuctions plugin, waits 2 s, then imports. |
| `/ahadmin dismissalert` | | `auauctions.admin` | Dismiss the missing-economy startup alert by setting `show_economy_alerts: false` and reloading. |

## Price Shorthand

`/ah sell <price>` accepts compact notation parsed by `Formatters.parseAbbreviated`. Suffixes are case-insensitive; commas are stripped.

| Input | Parsed value |
|-------|-------------|
| `500` | 500 |
| `1K` / `1k` | 1,000 |
| `1.5K` | 1,500 |
| `2.5M` | 2,500,000 |
| `1B` | 1,000,000,000 |
| `1,250` | 1,250 |

Decimals without a suffix are rejected (returns -1, sender sees `sell.invalid_price`). Negative values are rejected. Final values are floored to a long.

## Search Semantics

`/ah search <query>` and the greedy `/ah <query>` fallback use the same engine. The query is split on whitespace and **every term must match** an item's text representation (material, display name, lore, enchants, potion effects, or seller). Examples:

- `diamond_sword` - exact material
- `diamond sword` - both substrings must appear
- `prot4 unb3 mending` - all three enchant predicates must hold
- `armor prot4` - any armor piece with Protection IV (uses the `armor` config alias)
- `gapple` - golden apples via alias

Enchant aliases (`prot`, `unb`, `fireprot`, etc.) are defined under `search.enchant_aliases`. Material aliases (`armor`, `tools`, `gapple`, etc.) under `search.aliases`. Full enchant names (`protection4`) work without an alias. See [Filters](Filters.md) for the alias list and matching rules.

Queries longer than `search.search_max_length` are silently truncated rather than rejected.

## Tab Completion

- `/ah search <partial>` suggests, in order: matching `search.aliases` keys, enchant aliases, enchant+level combos up to each enchant's max, and up to 30 matching materials. Up to 50 suggestions per keystroke. Suggestions complete the **last whitespace-delimited token** so partial queries like `diamond pro` correctly suggest `diamond prot`, `diamond prot1`, etc.
- `/ah view <partial>` suggests online player names. If `view.suggest_offline_sellers: true` (default), it also suggests up to 50 cached offline sellers who currently have active listings.
- `/ah open <partial>` suggests menu names, omitting any whose feature is disabled.
- `/ahadmin import <partial>` suggests `axauctions` and `fadah`.

## AxAuctions Import Lock

When AxAuctions is running, its database file is locked. Plain `/ahadmin import axauctions` detects this, prints a warning, and shows two clickable chat buttons: **Proceed** (runs `/ahadmin import axauctions confirm`) and **Cancel** (runs `/ah`). The confirm path disables the AxAuctions plugin on the global region, waits 2 s for the lock to release, then runs the import on the async executor. Failed rows are logged to `plugins/AuAuctions/import-axauctions-failures.txt`.

## Permissions

| Permission | Default | Description |
|------------|---------|-------------|
| `auauctions.use` | `true` | Run `/ah`, `/ah help`, and the greedy search fallback. |
| `auauctions.sell` | `true` | Use `/ah sell`. |
| `auauctions.search` | `true` | Use `/ah search`. |
| `auauctions.view` | `true` | Use `/ah view`. |
| `auauctions.history` | `true` | Use `/ah history`. |
| `auauctions.collect` | `true` | Use `/ah collect`. |
| `auauctions.favorites` | `true` | Use `/ah favorites`. |
| `auauctions.stats` | `true` | Use `/ah stats`. |
| `auauctions.inbox` | `true` | Use `/ah inbox` and `/ah notifications`. |
| `auauctions.open` | `op` | Use `/ah open <menu>`. Without it, `/ah open ...` falls through to the search fallback. |
| `auauctions.admin` | `op` | Run `/ahadmin` and `/ahadmin dismissalert`. Implies all `auauctions.admin.*` children. |
| `auauctions.admin.reload` | (child) | `/ahadmin reload`. |
| `auauctions.admin.audit` | (child) | `/ahadmin audit`. |
| `auauctions.admin.forceopen` | (child) | `/ahadmin forceopen`. |
| `auauctions.admin.history` | (child) | `/ahadmin history`. |
| `auauctions.admin.convert` | (child) | `/ahadmin import`. |
| `auauctions.fee.exempt` | `false` | Skip listing fees when selling. |
| `auauctions.bypass.commandblock` | `op` | Run other commands while an AuAuctions GUI is open. |

See [Permissions](Permissions.md) for priority tiers and per-feature gating.

## Examples

```
/ah
/ah diamond sword
/ah sell 500
/ah sell 1.5K 32
/ah sell 2.5M
/ah search prot4 unb3 mending
/ah search armor prot4
/ah view Steve
/ah view Notch
/ah open collection
/ah open my_items
/ah inbox
/ah help

/ahadmin
/ahadmin reload
/ahadmin audit
/ahadmin forceopen Steve
/ahadmin forceopen Steve history
/ahadmin history Steve
/ahadmin import fadah
/ahadmin import axauctions
/ahadmin import axauctions confirm
/ahadmin dismissalert
```
