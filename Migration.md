# Migration

One command migrates your data from **AxAuctions** or **Fadah** out of any of their supported databases (H2, SQLite, MySQL, MariaDB, PostgreSQL).

## Commands

```
/ahadmin import axauctions            # Import from AxAuctions
/ahadmin import axauctions confirm    # Disable AxAuctions first, then import (force)
/ahadmin import fadah                 # Import from Fadah
```

Permission: `auauctions.admin.convert`

## General Workflow

1. Stop activity. Get players off the auction house, or run during downtime.
2. Configure AuAuctions' database in `config.yml` - this is where the imported listings will be written. Restart so the schema is created.
3. Run `/ahadmin import <plugin>`.
4. If prompted because AxAuctions is still running, click the `confirm` chat button (or run with the `confirm` flag). AuAuctions will disable AxAuctions and continue.
5. Read `plugins/AuAuctions/convert-failures-<plugin>.log` if any rows failed.
6. Disable or remove the old plugin jar once you have verified the result in-game.

## AxAuctions Import

### Source

The converter reads AxAuctions' `plugins/AxAuctions/config.yml` to discover the database. Whatever AxAuctions was using is what we open:

| `database.type` | Behaviour |
|---|---|
| `h2` (default) | Reads `plugins/AxAuctions/data.mv.db` directly. **AxAuctions must be disabled** - H2 file-locks while running. |
| `mysql` / `mariadb` | Connects with the host/port/credentials from AxAuctions' config. |
| `postgresql` | Connects with the host/port/credentials from AxAuctions' config. |
| anything else | Falls back to `data.db` (SQLite). |

If AxAuctions is still enabled and using H2, you will see a chat prompt with `[Confirm]` / `[Cancel]` buttons. Confirming runs `/ahadmin import axauctions confirm`, which disables the AxAuctions plugin first and then runs the import.

### What Gets Converted

| AxAuctions table | AuAuctions table | Notes |
|---|---|---|
| `axauctions_users` | (lookup) | Numeric `id` -> `UUID` map. |
| `axauctions_currencies` | (lookup) | Numeric `id` -> currency name. Falls back to `Vault` if unmapped. |
| `axauctions_items` | `listings` | Active and expired listings. |
| `axauctions_history` | `history` | Sold-listing log, re-minted with new IDs. |

Per-listing fields imported: seller UUID, item bytes (gzip-decompressed if needed), price (rounded to whole units), currency name, original `start_time`, computed `expiry_at` (`start_time + item-expire-time`) and `deletion_at` (`expiry_at + item-deletion-time`). Listings already past their expiry are inserted as `EXPIRED`.

History rows preserve seller, buyer, item, price, currency, and `sold_time`. Tax is recorded as `0` (AxAuctions does not store per-row tax).

### What Does Not Migrate

- Collection-bin / mailbox items (AxAuctions' equivalent of expired-item storage). Sellers re-claim expired items through the new flow instead.
- Per-server transaction/audit history beyond `axauctions_history`.
- Active bids (only buy-now listings are migrated).
- Anything the converter cannot deserialize - it skips the row and writes a line to the failure log.

## Fadah Import

### Source

The converter reads `plugins/Fadah/config.yml`:

| `database.type` | Behaviour |
|---|---|
| `MYSQL` / `MARIADB` | Connects with the host/port/credentials from Fadah's config. |
| anything else | Falls back to `plugins/Fadah/fadah.db` (SQLite). |

Fadah does not lock its database while running, so no `confirm` flag is needed.

### What Gets Converted

| Fadah column | AuAuctions field |
|---|---|
| `ownerUUID` | `seller_id` |
| `itemStack` (Base64) | `item_data` (re-serialized to modern Bukkit bytes) |
| `price` | `price` (rounded) |
| `creationDate` | `created_at` |
| `deletionDate` | `expiry_at` (and `expiry_at + 7 days` -> `deletion_at`) |

Fadah stores items as Base64 strings. The converter tries modern `ItemStack.deserializeBytes` first, then falls back to the legacy `BukkitObjectInputStream` format. All migrated listings are inserted as `ACTIVE` with currency `Vault`.

### What Does Not Migrate

- Categories, tags, and bid-style listings (Fadah's expired/collection items).
- History - Fadah does not expose a separate sold-history table the converter can read.

## What to Expect After Import

- Listings appear in `/ah` browse with their original expiry timestamps.
- Sellers see their items under **My Items**.
- Currency defaults to the plugin's configured default. AxAuctions and Fadah may use currency systems that do not exist in your AuAuctions setup - listings with unknown currencies are still imported but tagged with the source currency name. Adjust your `economy` config or run the AuAuctions admin tools if you need to remap them.
- Item stacks are re-serialized through AuAuctions' format - NBT, custom model data, and components are preserved.

We recommend doing a small batch test on a staging server before running this against your live database.

## Failure Log

If any rows fail, AuAuctions writes:

```
plugins/AuAuctions/convert-failures-axauctions.log
plugins/AuAuctions/convert-failures-fadah.log
```

Each line states the source row id and the reason - typical causes are:

- Empty or corrupt item bytes
- Unknown seller/buyer id (orphaned reference in the source DB)
- Item that deserializes to `AIR` or `null`
- Item format the converter cannot decode (very old plugin versions)

The number of imported and failed rows is shown in chat as soon as the import finishes, along with a clickable hint to open the log.

## Switching Database Types

There is no built-in command to migrate AuAuctions data between database backends (e.g. SQLite to MySQL). To switch:

1. Export the existing data using your database tooling (`mysqldump`, `pg_dump`, `sqlite3 .dump`, etc.).
2. Update `database.type` and the connection details in `config.yml`.
3. Restart the server so AuAuctions creates the schema in the new database.
4. Import your dump.

If you do not need to keep history, simply changing `database.type` and restarting is enough - AuAuctions will start with an empty database.
