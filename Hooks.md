# Hooks

AuAuctions integrates with several third-party plugins. Every hook is optional. The plugin runs fully standalone with none of them installed - just no economy, no PAPI placeholders, and no custom items.

When a hooked plugin is detected on startup, you'll see a confirmation message in console (`PacketEvents detected`, `PlaceholderAPI hook registered`, `ItemsAdder detected`, etc.). If a hook is missing, the dependent feature is skipped silently and AuAuctions continues running.

All hooks are listed in `plugin.yml` under `softdepend`, which means AuAuctions loads after them but does not require them.

## Vault

Primary economy hook. Vault itself is just an abstraction layer - you also need an economy provider plugin behind it (EssentialsX, CMI, EconomyAPI, etc.).

- **Required version:** Vault 1.7+ (any modern build)
- **Enables:** the `Vault` currency option (default selection in the currency selector)
- **Install:** drop `Vault.jar` and an economy provider into `plugins/`, then restart
- **Configure:** see [Economy](Economy.md). The `Vault` block in `economy.yml` is enabled by default.

When Vault or its provider is missing, the Vault currency entry is not registered. If no other currencies are registered, the auction house is unusable - install at least one currency.

## PlaceholderAPI

PlaceholderAPI unlocks three things at once:

1. AuAuctions registers the `auauctions` expansion. All `%auauctions_*%` placeholders become available globally - in scoreboards, chat plugins, holograms, and other menus. See [Placeholders](Placeholders.md) for the full list.
2. Custom currencies via PAPI placeholders. The `placeholder_currencies` block in `economy.yml` lets you wire any token/coin economy that exposes a balance placeholder. See [Economy](Economy.md).
3. External `%placeholder%` resolution inside AuAuctions configs. Anywhere AuAuctions parses lore/names/messages, PAPI placeholders from other expansions are resolved against the viewing player.

- **Required version:** PlaceholderAPI 2.11+
- **Install:** drop `PlaceholderAPI.jar` into `plugins/` and run `/papi ecloud download <expansion>` for any expansions you need
- **Configure:** nothing - the hook self-registers when PlaceholderAPI is found

Without PlaceholderAPI, `%auauctions_*%` placeholders return raw text in external plugins, the `placeholder_currencies` block is ignored, and external placeholders inside AuAuctions configs render as literal `%text%`.

## PlayerPoints

Adds the PlayerPoints currency option for sales priced in points instead of coins.

- **Required version:** PlayerPoints 3.2+
- **Install:** drop `PlayerPoints.jar` into `plugins/`
- **Configure:** set `PlayerPoints.register: true` in `economy.yml` (it's `false` by default to avoid surprise registrations)

When PlayerPoints is detected but `register` is left `false`, AuAuctions logs `PlayerPoints detected. Enable it in economy.yml for multi-currency support.` and skips registration.

## CoinsEngine

Adds CoinsEngine currencies. Multi-currency aware - one CoinsEngine install can register multiple currencies (gold, gems, tokens) in AuAuctions, each with its own tax and display.

- **Required version:** CoinsEngine 2.4+ (uses ExcellentEconomy API)
- **Install:** drop `CoinsEngine.jar` into `plugins/`
- **Configure:** add a sub-block under `CoinsEngine` in `economy.yml` for each currency ID, with `register: true`. The currency ID must match what CoinsEngine itself uses.

```yaml
CoinsEngine:
  coins:
    register: true
    tax: 0
    display:
      raw: Coins
      gui: '<gold>{price} Coins'
  gems:
    register: true
    tax: 5
    display:
      raw: Gems
      gui: '<aqua>{price} Gems'
```

If a currency ID listed in `economy.yml` doesn't exist in CoinsEngine, AuAuctions logs `CoinsEngine currency 'xyz' not found.` and skips it - other currencies still register.

## PacketEvents

Required for sign GUI input - the popup sign that lets players type a search query or sell price by hand. Without PacketEvents, AuAuctions falls back to chat input for the same actions, which works fine but interrupts chat.

- **Required version:** PacketEvents 2.5+
- **Enables:** `search.sign_search: true` and `search.sign_sell: true` in `config.yml`
- **Install:** download from https://modrinth.com/plugin/packetevents and drop into `plugins/`
- **Configure:** customize the prompt text via `search.sign_lines.search` and `search.sign_lines.sell` in `config.yml`

When `sign_search: true` is set in config but PacketEvents is missing, you'll see a startup warning:

```
sign_search is enabled but PacketEvents is not installed. Falling back to chat search.
Install PacketEvents to use sign search: https://modrinth.com/plugin/packetevents
```

The plugin still functions - input just falls back to chat. Same applies to sign sell.

## ItemsAdder

Lets `ItemResolver` recognise ItemsAdder items in any place AuAuctions parses a material string - GUI configs, category patterns, and the blacklist.

- **Required version:** ItemsAdder 3.6+
- **Install:** standard ItemsAdder install with your packs configured

Reference custom items using either the `itemsadder:` or `ia:` prefix:

```yaml
material: 'itemsadder:my_namespace:my_item'
material: 'ia:my_namespace:my_item'
```

The legacy hyphen form (`itemsadder-my_namespace:my_item`) also works.

**In `guis/*.yml`** (any item slot in any GUI):

```yaml
items:
  custom_button:
    material: 'itemsadder:ruby:gem'
    name: '<red>Ruby Shop'
```

**In `categories.yml`** (matching listings by ItemsAdder ID):

```yaml
gems:
  patterns:
    - 'itemsadder:ruby:*'
    - 'itemsadder:diamond:gem'
```

**In `blacklist`** (config.yml):

```yaml
blacklist:
  materials:
    - 'itemsadder:cursed:scroll'
```

If ItemsAdder is missing or the item ID can't be resolved, the slot falls back to `STONE` and a warning is logged.

## Oraxen

Same resolution pattern as ItemsAdder, for Oraxen items.

- **Required version:** Oraxen 1.180+
- **Install:** standard Oraxen install
- **Reference format:** `oraxen:item_id` or `oraxen-item_id`

```yaml
material: 'oraxen:custom_sword'
```

Works in `guis/*.yml`, `categories.yml`, and the blacklist - identical to ItemsAdder.

## Nexo

Same resolution pattern, for Nexo items (the Oraxen successor).

- **Required version:** Nexo 1.0+
- **Install:** standard Nexo install
- **Reference format:** `nexo:item_id` or `nexo-item_id`

```yaml
material: 'nexo:enchanted_blade'
```

Works in `guis/*.yml`, `categories.yml`, and the blacklist.

## ExcellentEconomy / Nightcore

CoinsEngine is built on top of ExcellentEconomy from the Nightcore family. The `economy/impl` package contains the bridge code (`CoinsEngineCurrency.java`) that talks to it. You don't need to install ExcellentEconomy separately - it ships inside CoinsEngine.

If you're using a different Nightcore-based economy, the `placeholder_currencies` block in `economy.yml` is the recommended path: any economy with a balance placeholder and give/take console commands works as an alternative provider. See [Economy](Economy.md) for the syntax.

## Floodgate / Geyser

Bedrock player support is implicit. AuAuctions stores everything by UUID, and Floodgate/Geyser hand out real UUIDs for Bedrock players, so they show up correctly as sellers and buyers without any extra configuration.

There is no dedicated Floodgate hook - it just works. GUI input fallbacks (chat for search/sell) are the path of least resistance for Bedrock players, since the sign GUI is a Java-edition packet flow.

## bStats

Anonymous metrics. Reports server count, player count, and Java version to bStats - no listing data, no player data.

- **Plugin ID:** 24001
- **Disable:** edit `plugins/bStats/config.yml` and set `enabled: false` (this disables bStats globally for every plugin)
- **View stats:** https://bstats.org/plugin/bukkit/AuAuctions/24001

## Modrinth Update Check

On enable, AuAuctions makes a single HTTP request to `https://api.modrinth.com/v2/project/auauctions/version?limit=1` to check the latest published version. If a newer version exists, admins (`auauctions.admin` permission) see a notification 5 seconds after joining.

- **Transmits:** the running plugin version, in the User-Agent header (`AuAuctions/<version>`)
- **Does not transmit:** player data, server data, listing data, or anything else
- **Disable:** there is no built-in toggle; block the outbound request at the firewall if needed

The check fails silently if Modrinth is unreachable - it never blocks startup or interferes with the plugin running.

## Discord Webhooks

Not a plugin hook - a built-in HTTP integration. Configured in `webhooks.yml`. See [Webhooks](Webhooks.md) for the full reference. Mentioned here for completeness because it's another external integration: AuAuctions posts JSON embeds to a Discord webhook URL when listings are created or purchased.

## Missing Hooks

If a custom item prefix is used (`itemsadder:`, `oraxen:`, `nexo:`) but the corresponding plugin isn't installed - or the item ID doesn't exist - AuAuctions logs a warning and falls back to a `STONE` block. The GUI still opens; the item just renders as stone.

If an unknown vanilla material is used (`material: 'BLARGH_BLOCK'`), same thing: warning, stone fallback.

If a hook plugin is installed but its API is incompatible with the version AuAuctions was built against, the hook self-disables on the first failure with a `LinkageError` warning, and any further references gracefully fall back to stone.
