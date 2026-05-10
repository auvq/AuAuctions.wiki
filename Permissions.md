# Permissions

All permission nodes are declared in `plugin.yml`. Runtime gating happens in `command/AuctionCommand.java`, `command/AdminCommand.java`, and a few feature-specific files referenced below.

## Permission Reference

| Permission | Default | Description |
|------------|---------|-------------|
| `auauctions.use` | true | Required for `/ah` and every subcommand. Without it the command is hidden. |
| `auauctions.sell` | true | Use `/ah sell` and the sell GUI. |
| `auauctions.search` | true | Use `/ah search <query>`. |
| `auauctions.view` | true | Use `/ah view <player>`. |
| `auauctions.history` | true | Use `/ah history`. Also requires `features.history` enabled. |
| `auauctions.collect` | true | Use `/ah collect` (alias for opening My Items / collection). |
| `auauctions.favorites` | true | Use `/ah favorites`. Also requires `features.favorites` enabled. |
| `auauctions.stats` | true | Use `/ah stats`. Also requires `features.stats` enabled. |
| `auauctions.inbox` | true | Use `/ah inbox` and `/ah notifications`. Also requires `features.inbox` enabled. |
| `auauctions.open` | op | Use `/ah open <menu>` to jump directly to any GUI. |
| `auauctions.admin` | op | Parent admin node. Grants unlimited listing slots and admin shift-click removal in the browse GUI. Auto-grants every child below. |
| `auauctions.admin.reload` | op | `/ahadmin reload`. |
| `auauctions.admin.audit` | op | `/ahadmin audit`. |
| `auauctions.admin.forceopen` | op | `/ahadmin forceopen <player> [menu]`. |
| `auauctions.admin.limit` | op | Reserved for per-player slot management commands. |
| `auauctions.admin.history` | op | `/ahadmin history <player>`. |
| `auauctions.admin.migrate` | op | Reserved for database migration commands. |
| `auauctions.admin.convert` | op | `/ahadmin import <plugin>` (AxAuctions, Fadah). |
| `auauctions.fee.exempt` | false | Skip listing fee on `/ah sell` (`SellHandler.java`). |
| `auauctions.bypass.commandblock` | op | Run commands while an auction GUI is open (`GuiManager.java`). |
| `auauctions.limit.<N>` | false | Wildcard. Replaces base `max_listings` with `N` (highest match wins). See below. |
| `auauctions.priority.<1-10>` | false | Wildcard. Sets listing priority (highest match wins, requires `priority.enabled`). See below. |

## Wildcard: Listing Limits

Source: `util/Formatters.java` (`computeEffectiveLimit`).

Resolution order for the maximum listing slots a player has:

1. If the player has `auauctions.admin`, they get unlimited slots (`Integer.MAX_VALUE`).
2. Otherwise, every effective `auauctions.limit.<N>` permission is scanned and the **highest** `N` is used.
3. If no `limit.N` permission is set, the base `max_listings` value from `config.yml` is used.

`auauctions.limit.<N>` **replaces** the base limit, it does not add to it. Granting `limit.50` to a player whose group already has `limit.10` results in 50 slots, not 60. Database-stored extra slots (purchased or admin-granted) are added on top.

Example:

```yaml
# config.yml
max_listings: 10
# LuckPerms
group.vip: auauctions.limit.25
group.mvp: auauctions.limit.50
```

A player in both groups effectively has 50 listing slots.

## Wildcard: Listing Priority

Source: `transaction/handler/SellHandler.java` (`calculatePriority`).

When `priority.enabled: true` in `config.yml`, on each new listing the plugin loops `i = 10 downTo 1` and assigns the priority of the first `auauctions.priority.<i>` the seller has. Players without any priority permission, or with `priority.enabled: false`, list at priority 0.

Higher-priority listings sort first under the default sort order.

```yaml
# LuckPerms
group.vip: auauctions.priority.5
group.mvp: auauctions.priority.10
```

## Disabling Features Per Player

Negate the relevant permission in your permissions plugin. The command is hidden and any GUI button bound to that permission disappears.

```yaml
# LuckPerms example
groups:
  jailed:
    permissions:
      - auauctions.use=false
  no-sell:
    permissions:
      - auauctions.sell=false
      - auauctions.favorites=false
```

| Feature | Permission |
|---------|-----------|
| Auction house entirely | `auauctions.use` |
| Selling | `auauctions.sell` |
| Search | `auauctions.search` |
| View other players | `auauctions.view` |
| History | `auauctions.history` |
| `/ah collect` shortcut | `auauctions.collect` |
| Favorites | `auauctions.favorites` |
| Statistics | `auauctions.stats` |
| Inbox / notifications | `auauctions.inbox` |

For server-wide disabling, use the `features` section in `config.yml` instead of permissions.

## GUI Button Visibility

Source: `gui/BaseGui.java` (`placeLayoutItems`).

Any item in a `guis/*.yml` file accepts a `permission` key. Players without that permission do not see the button and the slot is treated as empty. The underlying command still works if the player has its permission directly.

```yaml
favorites:
  slot: 50
  material: NETHER_STAR
  name: '<yellow>ꜰᴀᴠᴏʀɪᴛᴇꜱ'
  action: open_favorites
  permission: auauctions.favorites
```

Set the `permission` key to any node, including custom ones such as `myserver.vip`, to restrict UI elements without affecting commands.
