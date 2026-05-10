# Filters

The browse GUI exposes four interactive filters: **search**, **sort**, **category**, and **currency**. They stack - every filter the player has set narrows the list further. Sort then orders what survived.

This page documents the search syntax (terms, enchant aliases, price tags), the priority ranking that decides which results appear first, and the cycle behavior of the sort/category/currency buttons. For category configuration see [Categories.md](Categories.md). For economy currency setup see [Economy.md](Economy.md).

## Search

Click the search button (default `OAK_SIGN`, slot 51 in `guis/main.yml`). The player is prompted in chat for a query - or via a sign GUI if `search.sign_search: true` is set in `config.yml` and PacketEvents is installed.

Click the search button again while a query is active to clear it. The search button lore swaps to show the active query and a "click to clear" hint.

### Term splitting

The query is split on whitespace and each token must match (logical AND). All term matching is case-insensitive, and small caps Unicode (`ᴅɪᴀᴍᴏɴᴅ`) is normalized to ASCII when `search.normalize_small_caps: true` (default).

```
diamond sword unb3
```

This matches listings whose name or material contains "diamond" AND contains "sword" AND have Unbreaking III. Order does not matter.

### What each term matches

For each term, AuAuctions checks the following fields. The term passes if **any** of them hits:

| Field                         | Example query    | Matches                                       |
|-------------------------------|------------------|-----------------------------------------------|
| Item display name (lowercase) | `kit master`     | A renamed item called "Kit Master"            |
| Material name (underscored)   | `diamond_sword`  | `DIAMOND_SWORD`                               |
| Material name (spaced)        | `diamond sword`  | `DIAMOND_SWORD` (space converted to `_`)      |
| Enchantment name              | `mending`        | Any item with the Mending enchant             |
| Enchant alias + level         | `prot4`          | Any item with Protection IV exactly           |
| Potion effect name            | `regeneration`   | Potions/tipped arrows whose effect contains it|
| Seller display name           | `notch`          | Listings sold by Notch                        |
| Shulker contents              | `netherite`      | Shulker boxes containing a netherite item     |

Length cap: queries longer than `search.max_length` (default 32) are silently truncated, not rejected.

### Enchant aliases

A token ending in digits is parsed as an enchant reference. The leading letters are the enchant key (or alias); the trailing digits are the level. Level 0 (no digits) means "any level". The level match is exact - `prot4` matches Protection IV but not Protection V.

```
prot4         -> Protection level 4 exactly
unb           -> Unbreaking any level
mending       -> Mending (single-level enchant)
sharpness5    -> Sharpness V (full enchant name without alias)
projprot3     -> Projectile Protection III
```

Combine multiple enchants - every term must hit on the same listing:

```
prot4 unb3 mending          -> all three on one item
sharp5 unb3 fire2 looting3  -> fully enchanted sword
```

The full list of default aliases is at the bottom of this page.

### Material aliases (prefix matched)

Aliases defined in `search.aliases` map a short word to wildcard material patterns. Typing the full alias **or any prefix of length 3+** matches. So `armo`, `armor`, `armour`, and `set` all map to the same patterns.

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

Wildcard syntax for the patterns:

| Pattern         | Meaning              | Matches                          |
|-----------------|----------------------|----------------------------------|
| `DIAMOND_SWORD` | Exact match          | only `DIAMOND_SWORD`             |
| `*_SWORD`       | Suffix (ends with)   | `DIAMOND_SWORD`, `IRON_SWORD`, ...|
| `DIAMOND_*`     | Prefix (starts with) | `DIAMOND_SWORD`, `DIAMOND_AXE`, ...|
| `*GOLDEN_APPLE*`| Contains             | both `GOLDEN_APPLE` and `ENCHANTED_GOLDEN_APPLE`|

Comma-separated keys (`'armor, armour, set'`) make multiple words share the same pattern list.

If the **whole query** resolves to an alias, alias-matching is the only check applied (faster, broader). If a single token within a multi-term query resolves to an alias, it acts like the other field checks for that term.

### Price tags

`min:N` and `max:N` filter by price. They are stripped from the query before name matching, so they can be mixed with other terms freely.

```
diamond min:1000             -> diamonds priced >= 1000
sword max:50000              -> swords priced <= 50000
prot4 min:10000 max:500000   -> Prot IV armor, 10k-500k
```

Invalid numbers fall back to `0` (min) or unlimited (max) and the tag is still removed from the visible query.

### Search priority ranking

Within the filtered results, AuAuctions sorts by a priority score so the closest match appears first. Lower scores rank higher.

| Priority | Match type                                  |
|---------:|---------------------------------------------|
| 1        | Item name or material **equals** the term   |
| 2        | Name or material **starts with** the term   |
| 3        | Name or material **contains** the term, OR potion effect contains it |
| 4        | Enchanted book matching enchant, exact-level enchant on item, shulker content match, or seller name contains term |
| 5        | Anything else that satisfied the filter     |

When two listings tie on priority, the one whose matched field is **shorter** wins - so searching `dia` ranks `Diamond` (7 chars) above `Diamond Sword` (13 chars). Searching `sword` ranks `Sword` above `Netherite Sword`.

This tiebreaker does not apply when the sort mode is `CHEAPEST` or `PRICIEST` (price comparator runs after the priority comparator instead).

### Sign search

```yaml
search:
  sign_search: true
  sign_lines:
    search:
      - ''
      - '↑↑↑↑↑↑↑↑↑↑'
      - 'Search'
      - ''
```

Same query syntax as chat search - terms, enchant aliases, price tags all work. Requires PacketEvents and a server restart (cannot be hot-reloaded with `/ahadmin reload`).

## Sort

The sort button (default `CAULDRON`, slot 47) cycles between modes when clicked. Left-click = next, right-click = previous.

| Mode        | Order                                |
|-------------|--------------------------------------|
| `NEWEST`    | Most recently listed first (default) |
| `OLDEST`    | Oldest listings first                |
| `CHEAPEST`  | Lowest price first                   |
| `PRICIEST`  | Highest price first                  |
| `NAME_AZ`   | Item name A->Z                        |
| `NAME_ZA`   | Item name Z->A                        |
| `FAVORITES` | Newest first, restricted to favorited materials (only available when `features.favorites: true`) |

The available cycle is determined by the `items.sorting.states` block in `guis/main.yml`. Only states defined there are reachable. The default config exposes `newest`, `priciest`, `cheapest`:

```yaml
items:
  sorting:
    slot: 47
    material: CAULDRON
    name: '<green>ꜱᴏʀᴛ'
    action: cycle_sort
    states:
      newest:
        lore:
          - ''
          - '<green>• <white>Recently Listed'
          - '<dark_gray>  Highest Price'
          - '<dark_gray>  Lowest Price'
      priciest:
        lore:
          - ''
          - '<dark_gray>  Recently Listed'
          - '<green>• <white>Highest Price'
          - '<dark_gray>  Lowest Price'
      cheapest:
        lore:
          - ''
          - '<dark_gray>  Recently Listed'
          - '<dark_gray>  Highest Price'
          - '<green>• <white>Lowest Price'
```

To enable name sorting and favorites:

```yaml
items:
  sorting:
    states:
      newest: { lore: [...] }
      cheapest: { lore: [...] }
      priciest: { lore: [...] }
      name_az: { lore: [...] }
      name_za: { lore: [...] }
      favorites: { lore: [...] }
```

Each state name must be a lowercase `SortMode` enum value. Unknown states are logged as warnings and skipped. If no valid states are defined, the cycle falls back to `NEWEST` only.

When a search query is active and the sort is **not** price-based, the search priority ranking runs **before** the sort comparator - so the closest matches still rise to the top with `NAME_AZ` ordering them within each priority bucket. When sort is `CHEAPEST` or `PRICIEST`, price wins outright over the per-term tiebreaker.

## Category filter

The category button (default `HOPPER`, slot 48) cycles through categories defined in `categories.yml`. Left-click = next, right-click = previous. The cycle is `All -> category 1 -> category 2 -> ... -> All`.

Categories filter listings by predicates (item type, NBT, enchantments, contents, seller, etc.) - see [Categories.md](Categories.md) for the full predicate reference.

The button hides itself if no categories are defined or `categories.yml` is missing.

## Currency filter

The currency button (default `GOLD_INGOT`, slot 50) cycles through every currency registered by the configured economy provider. Left-click = next, right-click = previous. Cycle wraps `All -> currency 1 -> currency 2 -> ... -> All`.

Each registered currency name (from Vault, EcoBits, EcoPlugin, etc.) becomes a state. The button is still rendered when only one currency exists but the cycle is a no-op.

```yaml
items:
  currency_filter:
    slot: 50
    material: GOLD_INGOT
    name: '<green>ᴄᴜʀʀᴇɴᴄʏ'
    action: cycle_currency
    lore_current: '<br><white>Current: <gold>{currency}<br>'
    lore_active: '<green>• <white>{name}'
    lore_inactive: '<dark_gray>  {name}'
    lore_hint: '<br><yellow>Click to cycle'
    all_label: 'All'
```

## Examples

```
diamond
```
All diamond items, ranked: exact "Diamond" -> "Diamond *" -> contains "diamond" -> enchant/seller matches.

```
prot4 unb3 mending
```
Armor with Protection IV, Unbreaking III, AND Mending - all three on the same item.

```
armor max:50000
```
All armor pieces (helmets/chestplates/leggings/boots) priced <= 50000.

```
sharp5 looting3 fire2
```
Swords with Sharpness V, Looting III, and Fire Aspect II.

```
notch
```
Listings sold by player Notch (matches via seller name field).

```
gapple min:5000
```
Golden apples (any variant - `*GOLDEN_APPLE` matches both regular and enchanted) priced >= 5000.

```
ᴅɪᴀᴍᴏɴᴅ
```
Same as `diamond` - small caps Unicode is normalized.

## Default enchant aliases

Defined in `Settings.DEFAULT_ENCHANT_ALIASES`. Append a digit (e.g. `prot4`) to require an exact level. No digit means any level.

| Alias       | Enchant                  | Max level |
|-------------|--------------------------|----------:|
| `prot`      | `protection`             | 4         |
| `fireprot`  | `fire_protection`        | 4         |
| `blastprot` | `blast_protection`       | 4         |
| `projprot`  | `projectile_protection`  | 4         |
| `proj`      | `projectile_protection`  | 4         |
| `feather`   | `feather_falling`        | 4         |
| `depth`     | `depth_strider`          | 3         |
| `aqua`      | `aqua_affinity`          | 1         |
| `resp`      | `respiration`            | 3         |
| `soul`      | `soul_speed`             | 3         |
| `swift`     | `swift_sneak`            | 3         |
| `frost`     | `frost_walker`           | 2         |
| `sharp`     | `sharpness`              | 5         |
| `bane`      | `bane_of_arthropods`     | 5         |
| `loot`      | `looting`                | 3         |
| `fire`      | `fire_aspect`            | 2         |
| `kb`        | `knockback`              | 2         |
| `sweep`     | `sweeping_edge`          | 3         |
| `eff`       | `efficiency`             | 5         |
| `fort`      | `fortune`                | 3         |
| `silk`      | `silk_touch`             | 1         |
| `inf`       | `infinity`               | 1         |
| `multi`     | `multishot`              | 1         |
| `pierce`    | `piercing`               | 4         |
| `quick`     | `quick_charge`           | 3         |
| `channel`   | `channeling`             | 1         |
| `luck`      | `luck_of_the_sea`        | 3         |
| `men`       | `mending`                | 1         |
| `unb`       | `unbreaking`             | 3         |
| `unbr`      | `unbreaking`             | 3         |
| `wind`      | `wind_burst`             | 3         |
| `windburst` | `wind_burst`             | 3         |

Other vanilla enchants without aliases also work - type the full key:

| Full key   | Max level |
|------------|----------:|
| `smite`    | 5         |
| `thorns`   | 3         |
| `power`    | 5         |
| `punch`    | 2         |
| `flame`    | 1         |
| `loyalty`  | 3         |
| `impaling` | 5         |
| `riptide`  | 3         |
| `vanishing_curse`| 1   |
| `binding_curse`  | 1   |
| `breach`   | 4         |
| `density`  | 5         |

Any custom enchant key falls back to a max level of 5 for validation purposes.

### Adding custom enchant aliases

```yaml
search:
  enchant_aliases:
    flames: FIRE_ASPECT
    looting: LOOTING
    arrows: INFINITY
```

Custom entries are merged on top of defaults - keys are case-insensitive on lookup. The value is the Minecraft enchant namespace key (without the `minecraft:` prefix).

### Adding custom material aliases

```yaml
search:
  aliases:
    swords:
      - '*_SWORD'
    pickaxes:
      - '*_PICKAXE'
    'food, edibles':
      - 'BREAD'
      - 'COOKED_*'
      - '*_APPLE'
      - 'CAKE'
    netherite:
      - 'NETHERITE_*'
```

- Comma-separated keys share the same pattern list.
- Wildcards: `*` at the start, end, or both (contains).
- Patterns are matched against the listing's `Material.name()` lowercased.
- Prefix matching (>=3 chars) means typing `swo` resolves to the `swords` alias.

If two aliases would match the same prefix, the first one encountered (insertion order in the config) wins. Use distinct prefixes to avoid surprises.
