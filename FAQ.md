# FAQ

## Items show as barriers in the auction house

The item came from a custom-item plugin (ItemsAdder, Oraxen, Nexo, MMOItems, etc.) that is no longer installed, or its item ID changed. AuAuctions stores the original item bytes - when the source plugin can't deserialize them, Minecraft falls back to a barrier.

Reinstall the source plugin (or restore the missing item ID). Affected listings can be removed by staff with shift-click in the browse GUI (requires `auauctions.admin`).

## How do I change the time format?

In `config.yml`:

```yaml
formatting:
  # Options: short, clock, text
  time: short
  time_show_seconds: true
```

- `short` = `12h 30m 15s`
- `clock` = `12:30:15`
- `text` = `12 hours 30 minutes`

Set `time_show_seconds: false` to refresh once per minute (better performance on busy servers).

## How do I change the number format?

In `config.yml`:

```yaml
formatting:
  # Options: short, comma, raw
  numbers: short
```

- `short` = `1.2M`
- `comma` = `1,234,567`
- `raw` = `1234567`

## How do I disable a feature?

Use the `features` section in `config.yml`. Disabled features hide their GUI buttons, disable their commands, and skip database writes:

```yaml
features:
  history: true
  stats: true
  favorites: false
  inbox: false
```

For per-player control, negate the matching permission node in your permissions plugin instead. See [Permissions](Permissions.md).

## How do I set up cross-server?

1. Set `database.type` to `mysql`, `mariadb`, or `postgresql` on every server.
2. Point all servers at the same database.
3. Enable sync on every server:

```yaml
sync:
  enabled: true
```

All servers poll the same changelog table. Listings propagate within ~1 second. SQLite cannot be shared between servers.

## How do I add a custom currency?

Two ways:

1. **`placeholder_currencies`** in `economy.yml` - wrap any economy that exposes a PAPI balance placeholder and console give/take commands. No code required.
2. **API** - implement `CurrencyHook` and register via `AuAuctionsAPI#registerCurrency`.

See [Economy](Economy.md).

## Does AuAuctions support Folia?

Yes. The same jar runs on Paper and Folia. Entity work uses the player scheduler, periodic tasks use the global region scheduler, and database I/O runs on a dedicated async executor.

## Is Vault required?

No. Vault is optional. Without it, the Vault currency is unavailable - you can still use Experience, PlayerPoints, CoinsEngine, or any PAPI-driven currency defined in `economy.yml`.

If no economy plugin is detected at all, you'll see a startup warning.

## Is PlaceholderAPI required?

No. All internal `{placeholder}` formatting works without it. PAPI is only required for `%auauctions_*%` external placeholders and for `placeholder_currencies` that read balances through PAPI.

## Can I change the GUI layout?

Yes. Every GUI is a YAML file in `plugins/AuAuctions/guis/`. Edit slots, items, lore, click actions, then run `/ahadmin reload`. See [GUIs](GUIs.md).

## How do listing limits work?

The effective limit is computed as follows (source: `Formatters.computeEffectiveLimit`):

1. `auauctions.admin` -> unlimited.
2. Highest `auauctions.limit.N` permission held by the player -> that N becomes the limit. **Replaces** `max_listings`, does not add to it.
3. Otherwise -> `auction.max_listings` from `config.yml` (default `3`).

Example: `max_listings: 3`, player has `auauctions.limit.10` -> effective limit is `10`, not `13`.

## Can I import from other auction plugins?

Yes:

```
/ahadmin import axauctions
/ahadmin import fadah
```

The importer disables the source plugin, copies its data, and reloads the cache. See [Migration](Migration.md).

## How does the blacklist work?

Add entries to `blacklist` in `config.yml`. Material patterns support `*` wildcards:

```yaml
blacklist:
  - material: BARRIER
  - material: '*COMMAND_BLOCK'
  - material: STRUCTURE_BLOCK
```

Blacklisted materials cannot be listed. See [Configuration](Configuration.md).

## What happens when a listing expires?

It moves to the seller's My Items GUI marked `EXPIRED`. The seller can relist it at a new price or click to reclaim the item to their inventory.

If the seller doesn't act within `auction.deletion_delay` (default `7d`), the listing is **permanently deleted** - the item is gone. There is no separate collection bin.

## Can players cancel their own listings?

Yes. Open My Items (`/ah` then click the My Items button, or `/ah open my_items`) and click an active listing to cancel it. Cancel is **refused if the player has no free inventory slot** - there is no overflow safety net.

## What is `/ah collect`?

A synonym for opening My Items. The collection-bin GUI was removed in v1.0.0 - `/ah collect` and the collection-bin slot in My Items both just open the My Items list. Active, expired, and sold-pending-payment listings all live there.

## Why didn't an offline player get their refund?

When buyer-side delivery fails (e.g. inventory full at the moment of purchase), AuAuctions refunds the buyer's money. If the buyer is offline, the refund goes through the economy's offline-deposit path.

Some economy plugins don't support offline deposits. When the deposit fails, AuAuctions writes a `payment_pending` record (visible in the admin audit log via `/ahadmin audit`) and the player gets a notification on next login. To settle, switch to an economy plugin that supports offline deposits (Vault-backed economies usually do) and the pending entry will retry on the next purchase or restart.

## Does AuAuctions collect data?

[bStats](https://bstats.org/) plugin ID `24001` - anonymous player count, server version, and a few config flags. Disable in `plugins/bStats/config.yml`.

On startup AuAuctions makes a single HTTPS request to the [Modrinth API](https://modrinth.com/) to check for updates. No personal or server data is sent.

## How do I reset or clean up the database?

Stop the server, drop AuAuctions' tables (or delete the SQLite `.db`, `.db-wal`, `.db-shm` files), then start the server again. Schema is recreated on startup. Use `database.prefix` if you want to namespace tables and clean them up by pattern.

For routine pruning, use the `purge` block in `config.yml` - it auto-deletes old completed listings, history, notifications, and collection rows on a schedule.

## Is data stored in RAM or the database?

Both. Writes are **DB-first and transactional** - every state change goes through `SafeStateChanger` and hits the database before any side effect (item give, money transfer, GUI update). The in-memory cache exists only to make reads (browse, search, sort) fast.

If the server crashes mid-operation, the database is the source of truth - there is no in-memory state that can be lost.

## How do I prevent cross-plugin economy exploits?

Leave `command_block.enabled: true` (default). While the auction GUI is open, players can't run commands except whitelisted ones (`msg`, `tell`, `r`, `helpop`, etc.). This stops the classic "buy from AH and shop in the same tick" dupe. Trusted staff can hold `auauctions.bypass.commandblock`.

## Why are sign GUIs (search/sell) not opening?

`search.sign_search` / `search.sign_sell` require the **PacketEvents** plugin and a **server restart** to apply - `/ahadmin reload` is not enough. Without PacketEvents, AuAuctions falls back to chat input.

## How do I migrate from SQLite to MySQL?

There is no built-in command to migrate between database types. The supported path is to do it manually outside the plugin:

1. Stop the server.
2. Use a SQL dump tool (e.g. `sqlite3 auauctions.db .dump`) to export the SQLite tables.
3. Adapt the dump for your target dialect and import it into the new database.
4. Edit `database:` in `config.yml` to point at the new server.
5. Start the server. The plugin will see the existing tables and use them.

The schema is the same across all backends, so a straight dump-and-load works for most setups. If you'd rather start fresh, just point at a new database and the plugin will recreate the schema empty.
