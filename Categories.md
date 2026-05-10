# Categories

Categories group listings by item type so players can browse swords, armour, blocks, potions, and so on without typing search queries. Categories are matched on the fly against each listing's material and item display name. There is no per-listing category column in the database - assignment is purely runtime.

The file lives at `plugins/AuAuctions/categories.yml`. If `categories.yml` is missing but a legacy `filters.yml` exists, the loader reads the legacy file. Otherwise the default `categories.yml` is written on first start.

Reload with `/ahadmin reload`. The match logic is implemented in `me.auvq.auAuctions.listing.CategoryMatcher`.

---

## Top-level

### enabled

Master switch for the entire category system. When `false`, no categories are loaded, the cycle button in the browse GUI is rendered with `lore_none` text, and clicks on it are no-ops. The button is not removed from the layout - to hide it entirely, delete the `items.category` block in `guis/main.yml`.

```yaml
enabled: true
```

When `enabled: true` but no category blocks are defined, the button still cycles through nothing (treated as if disabled at click time).

---

## Category definition

Every top-level key other than `enabled` is treated as a category id. The key is the internal id (used as a stable identifier in code and configs). The order of keys in the file is the cycle order in the GUI.

### name

Display name shown in the cycle button lore and used wherever the category label appears in messages. MiniMessage tags are supported, but in practice the cycle button wraps the name with its own colours via `lore_active` / `lore_inactive`, so plain text usually looks best.

```yaml
weapons:
  name: Weapons
```

If `name` is omitted, the category id is used as the display name.

### items

List of matching rules. A listing belongs to the category when **any** rule matches (OR logic). A category with no `items` list is loaded but matches nothing - the loader skips categories whose `items` key is missing entirely.

Each rule entry is a map with a `material` pattern, a `name` pattern, or both. If both are present the rule matches when **either** pattern hits.

```yaml
weapons:
  name: Weapons
  items:
    - material: '*_SWORD'
    - material: TRIDENT
    - material: '*BOW'
    - material: MACE
    - material: '*ARROW'
    - material: SHIELD
```

A rule entry that is just a string is ignored - always use the `material:` / `name:` map form.

---

## Pattern matching

Matching is **case-insensitive**. Both the pattern and the value are lower-cased before comparison.

### material patterns

Match against the Bukkit material name of the listed item (e.g. `DIAMOND_SWORD`, `OAK_PLANKS`).

| Pattern | Matches |
|---------|---------|
| `DIAMOND_SWORD` | Exact material |
| `*_SWORD` | Materials ending with `_SWORD` |
| `COOKED_*` | Materials starting with `COOKED_` |
| `*CONCRETE*` | Materials containing `CONCRETE` |
| `*` | Any material |

Wildcards are only valid at the **start** and/or **end** of the pattern. Internal wildcards like `DIA*OND` are treated as literal text and will not match anything. A pattern of exactly `*` matches everything.

### name patterns

Match against the item's display name (the renamed text on an anvil-renamed item). The name is taken from the listing's cached lower-cased display name; if the item has no custom name, the rule is skipped.

```yaml
spawners:
  name: Spawners
  items:
    - material: SPAWNER
    - name: '*spawner*'
```

Use name patterns for items whose material does not describe their purpose - custom heads, trinkets, named tools, plugin-specific items. The same wildcard rules apply (`*foo`, `foo*`, `*foo*`, exact).

---

## The "All" filter

There is no `all` category in `categories.yml`. The browse GUI inserts an implicit "All" state at the front of the cycle that disables the category filter entirely (every listing passes). The label of this implicit state is controlled by `items.category.all_label` in `guis/main.yml`:

```yaml
items:
  category:
    all_label: 'All'
```

If you do define a category whose id is literally `all` in `categories.yml`, the browse GUI's cycle code skips it - the implicit "All" state is the canonical way to express "no filter". Don't name a category `all`.

---

## Browse GUI integration

### Cycle button

The category filter is a single cycle button in `guis/main.yml` (`items.category`). Its slot, material, sounds, and lore templates all live in that file. The button shows the current selection and the full list of available categories, with the active row highlighted via `lore_active` and inactive rows via `lore_inactive`.

```yaml
items:
  category:
    slot: 48
    material: HOPPER
    name: '<green>ꜰɪʟᴛᴇʀ'
    action: cycle_category
    lore_current: '<br><white>Current: <gold>{category}<br>'
    lore_active: '<green>• <white>{name}'
    lore_inactive: '<dark_gray>  {name}'
    lore_hint: '<br><yellow>Click to cycle'
    lore_none: '<br><gray>No filters available'
    all_label: 'All'
```

Left-click advances forward, right-click steps backward. Cycling wraps from the last category back to "All" rather than back to the first category - "All" sits between the last and first slots in the cycle.

### Switching category

Players switch categories by clicking the cycle button in the browse GUI. There is no `/ah category <id>` command - the filter is GUI-only. The browse GUI is opened by `/ah`, `/ah search <query>`, `/ah view <player>`, or any layout button with `action: open_browse`.

Changing category resets the page index to 0 and triggers a fresh render so the new filter applies immediately.

---

## Default categories.yml

The bundled default ships seven categories covering the common vanilla item groups:

```yaml
enabled: true

weapons:
  name: Weapons
  items:
    - material: '*_SWORD'
    - material: TRIDENT
    - material: '*BOW'
    - material: MACE
    - material: '*ARROW'
    - material: SHIELD

armor:
  name: Armor
  items:
    - material: '*_HELMET'
    - material: '*_CHESTPLATE'
    - material: '*_LEGGINGS'
    - material: '*_BOOTS'
    - material: ELYTRA
    - material: '*HORSE_ARMOR'

tools:
  name: Tools
  items:
    - material: '*_PICKAXE'
    - material: '*_AXE'
    - material: '*_SHOVEL'
    - material: '*_HOE'
    - material: SHEARS
    - material: FLINT_AND_STEEL
    - material: FISHING_ROD
    - material: SPYGLASS
    - material: BRUSH

food:
  name: Food
  items:
    - material: '*_APPLE'
    - material: BREAD
    - material: COOKED_*
    - material: '*STEW'
    - material: '*SOUP'
    - material: CAKE
    - material: COOKIE
    - material: PUMPKIN_PIE
    - material: GOLDEN_CARROT
    - material: MELON_SLICE

minerals:
  name: Minerals
  items:
    - material: '*_ORE'
    - material: '*_INGOT'
    - material: DIAMOND
    - material: EMERALD
    - material: COAL
    - material: QUARTZ
    - material: REDSTONE
    - material: LAPIS_LAZULI
    - material: AMETHYST_SHARD
    - material: RAW_*
    - material: NETHERITE_SCRAP
    - material: ANCIENT_DEBRIS

blocks:
  name: Blocks
  items:
    - material: '*_PLANKS'
    - material: '*_LOG'
    - material: '*_STONE'
    - material: '*_BRICKS'
    - material: '*_WOOD'
    - material: '*GLASS'
    - material: '*CONCRETE*'
    - material: '*TERRACOTTA'
    - material: '*WOOL'
    - material: DIRT
    - material: SAND
    - material: GRAVEL
    - material: CLAY

potions:
  name: Potions
  items:
    - material: POTION
    - material: SPLASH_POTION
    - material: LINGERING_POTION
    - material: TIPPED_ARROW
    - material: EXPERIENCE_BOTTLE
```

Categories are not exclusive - an item can match multiple categories. A `TIPPED_ARROW` matches both `weapons` (`*ARROW`) and `potions` (`TIPPED_ARROW`). The browse filter only cares whether the active category matches, so overlap is fine.
