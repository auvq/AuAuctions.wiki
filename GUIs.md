# GUIs

Every menu in AuAuctions is defined as a YAML file in `plugins/AuAuctions/guis/`. The file controls the inventory size, title, slot layout, item appearance, click actions, and any feature-specific schema (sort states, lore templates, currency cycles, dual-size confirm panels, etc.).

GUI files:

| File | Purpose |
|------|---------|
| `main.yml` | Browse listings (auction house front page). |
| `my_items.yml` | Seller's own active listings + collection bin. |
| `sell.yml` | Click-to-list inventory frame. |
| `confirm.yml` | Purchase confirmation. Dual layout for shulker preview. |
| `history.yml` | Purchase/sale transaction log. |
| `favorites.yml` | Listings matching favorited materials. |
| `notifications.yml` | Inbox of dismissable system events. |
| `stats.yml` | Per-player and server-wide stats panel. |
| `currency_selector.yml` | Currency picker shown when listing items. |
| `admin_removal.yml` | Staff confirmation for removing a listing. |

Reload all layouts in-place with `/ahadmin reload`.

---

## Top-Level Keys

### title

Inventory title. Parsed as MiniMessage. Supports `{page}` and `{max_page}` placeholders on paginated GUIs, and additional placeholders on per-GUI specials (`{item}` on confirm/admin removal, `{sell_count}` / `{sell_limit}` on browse).

```yaml
title: 'ᴀᴜᴄᴛɪᴏɴ ʜᴏᴜꜱᴇ ({page}/{max_page})'
title: 'ᴘᴜʀᴄʜᴀꜱᴇ | {item}'
title: 'ʀᴇᴍᴏᴠᴇ | {item}'
```

The page placeholder is rewritten live on every page change without reopening the inventory; the title packet is sent through `TitleUpdater` so the client never sees a flicker. PlaceholderAPI placeholders (`%player_name%`, `%vault_eco_balance%`, etc.) are NOT resolved in titles, only inside item names and lore.

### size

Number of slots in the chest inventory. Must be a multiple of 9 between 9 and 54. Sub-section sizes (in `confirm.yml`) follow the same rule.

```yaml
size: 54
size: 27
size: 36
```

### content_slots

The slot indices reserved for dynamic content -- listings, collection items, history rows, currency icons. Everything in `items:` is a static layout fixture and is rendered first; `content_slots` are filled afterwards by the paginated renderer or the GUI-specific handler.

Range syntax expands inclusively, single integers are accepted, and entries can be mixed.

```yaml
content_slots: [0-44]
content_slots: [0-26]
content_slots: [0-8, 18-26, 36-44]
content_slots: [10, 11, 12, 13, 14, 15, 16]
```

The number of content slots also determines the page size. `main.yml` with `[0-44]` shows 45 listings per page; `notifications.yml` with `[0-26]` shows 27 entries per page.

### expired_label

Used only in `my_items.yml`. Inserted into the lore of expired listings as the prefix marking them as expired. Optional; defaults to `<dark_gray>| <red>Expired`.

```yaml
expired_label: '<dark_gray>| <red>Expired'
```

---

## Item Properties

Items are children of the top-level `items:` map. The key (e.g. `prev_page`, `sorting`, `back`) is internal -- only the schema below is read.

```yaml
items:
  my_button:
    slot: 49
    material: CHEST
    name: '<light_purple>ʏᴏᴜʀ ɪᴛᴇᴍꜱ'
    lore:
      - ''
      - '<white>View your listings'
    action: open_my_items
    sound: ui.button.click
```

### slot / slots

Either a single integer slot or a list (range syntax permitted). `slot` and `slots` are mutually exclusive -- if both are present, `slot` wins.

```yaml
slot: 49

slots: [0, 1, 2, 3]
slots: [9-17, 36-44]
```

If a referenced slot is greater than or equal to the inventory size, it is silently dropped during rendering.

### material

Standard Bukkit material name (uppercase). Resolved via `ItemResolver`, which also accepts player heads through the `head-NAME` and `basehead-...` prefixes used elsewhere in AuAuctions.

```yaml
material: HOPPER
material: GRAY_STAINED_GLASS_PANE
material: PLAYER_HEAD
material: FLOWER_BANNER_PATTERN
```

Item metadata is built once at load time and cached per-key, so changing `material` requires `/ahadmin reload`.

### name

Display name. MiniMessage. Italic is suppressed automatically (every name is wrapped with `<!italic>`), so you do not need to add it yourself.

```yaml
name: '<green>ꜱᴏʀᴛ'
name: '<light_purple>ʏᴏᴜʀ ɪᴛᴇᴍꜱ'
```

PlaceholderAPI placeholders (`%player_name%`, `%vault_eco_balance_formatted%`, ...) resolve at render time, but ONLY if the name actually contains `%...%` -- otherwise the item is treated as static and cached. Page placeholders `{page}`, `{max_page}`, `{sell_count}`, `{sell_limit}` are also resolved when present.

### lore

List of lore lines. Each string is parsed as MiniMessage with `<!italic>` injected. Every line accepts `<br>` or `<newline>` to split into multiple visual lines.

```yaml
lore:
  - ''
  - '<white>View your listings,'
  - '<white>sell items, and collect'
```

A single-string `lore: 'one line'` form is also accepted for brevity. Listing items use [Listing Lore Templates](#listing-lore-templates) instead of this field; the per-item `lore:` only applies to layout fixtures.

### action

Either a single action string or a list. The first action in the list governs slot routing (sound, navigation switch); all actions are dispatched in order when the slot is clicked.

```yaml
action: open_my_items

action:
  - 'console: give {player} stone 1'
  - 'message: <green>You got stone!'
```

See [Actions](#actions) for the full list of supported strings. Actions marked as features can be disabled in `config.yml` -- if so, the item is hidden, not greyed out.

### sound

Minecraft sound key played when the slot is clicked. Plays at the viewer's location at full volume and pitch.

```yaml
sound: ui.button.click
sound: entity.experience_orb.pickup
```

### permission

Bukkit permission node required to see the item. Players without the node have the slot left empty and click events on that slot are ignored.

```yaml
permission: auauctions.staff
```

### hide_tooltip

Hides the entire tooltip (Paper 1.20.5+ component-level behavior). Used for filler glass panes.

```yaml
hide_tooltip: true
```

### hide_additional_tooltip

Hides the secondary tooltip section (potion effect lines, banner patterns, the "When in main hand" attribute summary, etc.). The base name and lore are preserved. Buttons that use vanilla materials with built-in flavor text -- the cauldron sort button, the hopper category filter -- set this to keep the GUI clean.

```yaml
hide_additional_tooltip: true
```

`HIDE_ADDITIONAL_TOOLTIP` is also added implicitly to every layout item, and to every listing display that is not a shulker box / bundle. Containers keep their preview because that is the value-add of the listing.

### custom_model_data

Resource-pack custom model data integer.

```yaml
custom_model_data: 12345
```

### glow

Adds an enchantment glint without enchantments. Synonyms: `enchant_glint`, `glint`. Pair with `hide_additional_tooltip: true` to suppress the "Sharpness I" line that some implementations of glint show.

```yaml
glow: true
```

---

## Actions

Action strings sit in the `action:` field of an item. Single strings are common; lists are used when chaining behaviors.

### Built-in navigation actions

| Action | Effect |
|--------|--------|
| `open_main` | Open the browse GUI (`main.yml`). From within a confirm or admin-removal GUI, restores the previous page/search query. |
| `open_my_items` | Open `my_items.yml` (your active listings). |
| `open_sell` | Open `sell.yml` (the click-to-list frame). |
| `open_history` | Open `history.yml` (transactions). |
| `open_collection` | Synonym for `open_my_items` -- the collection bin is a tab on that GUI. |
| `open_notifications` | Open `notifications.yml`. |
| `open_inbox` | Synonym for `open_notifications`. |
| `open_favorites` | Open `favorites.yml`. |
| `open_stats` | Open `stats.yml`. |
| `prev_page` | Decrement page on a paginated GUI. No-op on page 1. |
| `next_page` | Increment page. No-op on the last page. |
| `refresh` | Re-render the current GUI without closing. |

All `open_*` actions go through `GuiManager.openByAction`. If the targeted feature is disabled in `config.yml` (`features.*: false`), the player gets the `error.feature_disabled` message and the menu does not open.

### Browse GUI actions

These are valid only on `main.yml` (or any GUI whose viewer is a `BrowseGui`).

| Action | Effect |
|--------|--------|
| `cycle_sort` | Step through `sort.states` listed in `main.yml`. Right-click cycles backward. Plays `sounds.sort_cycle`. |
| `cycle_category` | Step through categories defined in `categories.yml`. Right-click cycles backward. |
| `cycle_currency` | Step through currencies defined in `economy.yml`. Right-click cycles backward. |
| `search_prompt` | If a search/seller filter is already active, clear it. Otherwise prompt for input via sign GUI (Paper 1.20+) or chat fallback. |

### My Items GUI actions

| Action | Effect |
|--------|--------|
| `cancel_all` | Cancel every active listing the viewer owns and return items to the collection bin. |
| `cycle_sort` | Same semantics as the Browse cycle, but `FAVORITES` is excluded. |

### Notifications GUI actions

| Action | Effect |
|--------|--------|
| `mark_all_read` | Dismiss every notification in the viewer's inbox. |

### Confirm GUI actions

| Action | Effect |
|--------|--------|
| `confirm_purchase` | Hand off to `PurchaseHandler.purchase`. Debounced 1s to prevent double-clicks. |

### Admin Removal GUI actions

| Action | Effect |
|--------|--------|
| `return_to_seller` | Force-expire the listing and route the item to the seller's collection bin; sends them a notification. |
| `destroy_listing` | Two-click confirmation. First click swaps the destroy button to the `destroy_confirm` template; second click within the same session permanently deletes the listing and notifies the seller. |

### Command and message actions

These work on any item in any GUI.

| Prefix | Effect |
|--------|--------|
| `console: <command>` | Run as console. `{player}` is substituted with the viewer's name. |
| `player: <command>` | Run as the viewer. `{player}` is substituted. |
| `message: <text>` | Send a MiniMessage-formatted message to the viewer. |

```yaml
items:
  bonus:
    slot: 4
    material: NETHER_STAR
    name: '<gold>ᴅᴀɪʟʏ ʙᴏɴᴜꜱ'
    action:
      - 'console: eco give {player} 100'
      - 'message: <green>+$100 daily bonus!'
    sound: entity.experience_orb.pickup
```

---

## Listing Lore Templates

Browse, my-items, and favorites GUIs render listings via top-level `listing_lore:` templates. Each template is a list of MiniMessage lines applied to every listing of that category.

The lore key chosen depends on context:

| GUI | Default | Own listing | Admin viewer |
|-----|---------|-------------|--------------|
| `main.yml` | `listing_lore.default` | `listing_lore.own` | `listing_lore.staff` |
| `my_items.yml` | `listing_lore.active` | -- | -- |
| `my_items.yml` (expired) | `listing_lore.expired` | -- | -- |
| `favorites.yml` | `listing_lore.default` | -- | -- |

### Available placeholders

These resolve inside listing lore templates:

| Placeholder | Resolves to |
|-------------|-------------|
| `{lore}` / `%lore%` | The original lore lines of the item being listed (preserves enchantments, custom descriptions, etc.). Inserted as a single block. |
| `{item}` / `%item%` | The item's display name as plain text. |
| `{amount}` / `%amount%` | Stack size (1-64). |
| `{price}` / `%price%` | Raw numeric price formatted via `number_format`. |
| `{formatted_price}` / `%formatted_price%` | Price wrapped in the currency's display format (e.g. `<gold>$100` or `<aqua>100 gems`). |
| `{seller}` / `%seller%` | Seller's display name (with MiniMessage tags stripped). |
| `{currency}` / `%currency%` | The currency's internal name (`vault`, `points`, ...). |
| `{time_left}` / `%time_left%` | Live countdown to expiry. The slot containing this placeholder is tracked and updated every second without re-rendering the rest of the lore. |
| `{deletion}` / `%deletion%` | Live countdown to deletion (collection bin retention period). Same auto-refresh treatment as `{time_left}`. |
| `{tax}` / `%tax%` | Tax amount in the listing's currency. |
| `{tax_percent}` / `%tax_percent%` | Tax rate as a percentage. |

### main.yml templates

```yaml
listing_lore:
  favorited_label: '<red>❤ <gold>Favorited'
  favorite_hint: '<gray>Right click to favorite'
  default:
    - ''
    - '{lore}'
    - ''
    - '<white>Price: {formatted_price}'
    - '<white>Seller: <gold>{seller}'
    - '<white>Expires: <gray>{time_left}'
    - ''
    - '<yellow>Click to purchase'
  own:
    - ''
    - '{lore}'
    - ''
    - '<white>Price: {formatted_price}'
    - '<white>Expires: <gray>{time_left}'
    - ''
    - '<yellow>Click to manage'
  staff:
    - ''
    - '{lore}'
    - ''
    - '<white>Price: {formatted_price}'
    - '<white>Seller: <gold>{seller}'
    - '<white>Expires: <gray>{time_left}'
    - ''
    - '<yellow>Click to purchase'
    - '<red>Shift click to remove'
```

### favorited_label

Inserted as the first lore line whenever the viewer has favorited that material. The last two lore lines (typically the blank + click hint) are dropped to keep the lore length stable. Defaults to `<gold>Favorited` if missing.

### favorite_hint

Reserved for future GUI overlays. Defaults to `<gray>Right click to favorite`.

### my_items.yml templates

```yaml
expired_label: '<dark_gray>| <red>Expired'

listing_lore:
  active:
    - '{lore}'
    - ''
    - '<white>Price: {formatted_price}'
    - '<white>Expires: <gray>{time_left}'
    - ''
    - '<yellow>Click to cancel'
  expired:
    - '{lore}'
    - ''
    - '<white>Price: {formatted_price}'
    - '<red>Expired'
    - ''
    - '<yellow>Click to collect'
    - '<yellow>Right click to re-list'
```

### Listing display behavior

Listings preserve the original item's vanilla container preview. Shulker boxes and bundles always show their contents in tooltip; other listings have `HIDE_ADDITIONAL_TOOLTIP` flagged so attribute lines, banner patterns, and similar are suppressed -- the configured lore template is the single source of truth.

The first lore line that contains `{time_left}` or `{deletion}` is identified as the timer slot. The renderer caches the lore prefix and color, then mutates only that single component every second. Lines without a timer placeholder are immutable after first render.

---

## Special Button Schemas

Some items are not just static layout fixtures -- they require additional config children to define their behavior across multiple states.

### Sort button (main.yml, my_items.yml)

The sort button cycles through ordering modes. Each mode listed under `states:` becomes a cycleable option, in declaration order. Modes not listed are not selectable.

```yaml
sorting:
  slot: 47
  material: CAULDRON
  name: '<green>ꜱᴏʀᴛ'
  hide_additional_tooltip: true
  action: cycle_sort
  sound: ui.button.click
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

Recognized state keys: `newest`, `oldest`, `favorites`, `cheapest`, `priciest`, `name_az`, `name_za`. Unknown keys log a warning at startup. The `favorites` mode is silently dropped from `my_items.yml` even if listed (favorites only make sense for browse).

The button items for each state are pre-built and cached at load. Right-clicking the button cycles backward through `states` in declaration order. Cycling resets `currentPage` to 0 and triggers an async re-render.

### Category filter (main.yml)

The category button cycles through the category IDs defined in `categories.yml`. The `all` pseudo-category is implicit -- the button's `__null__` state corresponds to "no filter" and shows under whatever `all_label:` you configure.

```yaml
category:
  slot: 48
  material: HOPPER
  hide_additional_tooltip: true
  name: '<green>ꜰɪʟᴛᴇʀ'
  action: cycle_category
  sound: ui.button.click
  lore_current: '<br><white>Current: <gold>{category}<br>'
  lore_active: '<green>• <white>{name}'
  lore_inactive: '<dark_gray>  {name}'
  lore_hint: '<br><yellow>Click to cycle'
  lore_none: '<br><gray>No filters available'
  all_label: 'All'
```

| Key | Purpose |
|-----|---------|
| `lore_current` | Header line. `{category}` resolves to the active category's display name (or `all_label` when nothing selected). |
| `lore_active` | Format for the currently selected entry. `{name}` is the category's display name. |
| `lore_inactive` | Format for non-selected entries. |
| `lore_hint` | Footer line, shown only when at least one category exists. |
| `lore_none` | Replaces the entire body when categories are disabled or empty. |
| `all_label` | Label used for the implicit "all categories" entry. |

`<br>` is honored anywhere in these strings to insert blank lines.

### Currency filter (main.yml)

Identical schema to the category button, but driven by `economy.yml`.

```yaml
currency_filter:
  slot: 50
  material: GOLD_INGOT
  name: '<green>ᴄᴜʀʀᴇɴᴄʏ'
  action: cycle_currency
  sound: ui.button.click
  lore_current: '<br><white>Current: <gold>{currency}<br>'
  lore_active: '<green>• <white>{name}'
  lore_inactive: '<dark_gray>  {name}'
  lore_hint: '<br><yellow>Click to cycle'
  all_label: 'All'
```

If only one currency is configured, the button still renders but the cycle action is a no-op.

### Search button (main.yml)

The search button has three lore states. Only the matching block is rendered for the current state.

```yaml
search:
  slot: 51
  material: OAK_SIGN
  name: '<green>ꜱᴇᴀʀᴄʜ'
  lore_hint: '<yellow>Click to search'
  lore_query: '<white>Query: <gold>{query}'
  lore_clear: '<yellow>Click to clear'
  action: search_prompt
  sound: ui.button.click
```

| Key | Used when |
|-----|-----------|
| `lore_hint` | No search is active. Prompts the player to start a search. |
| `lore_query` | A text query is active. `{query}` resolves to the sanitized query (MiniMessage tags stripped). |
| `lore_clear` | Appended below `lore_query` -- click to wipe the active filter. |
| `lore_player` (optional) | Used when the GUI is filtered by a specific seller (`/auctions player Steve`). `{player}` resolves to the seller's name. |

Clicking the button while a query or seller filter is active clears the filter and re-renders. Clicking with no filter routes through `SignInputHook` (a sign GUI prompt on Paper 1.20+) with a chat fallback for Bedrock players.

---

## confirm.yml: Dual Layouts

The purchase confirm GUI has two layouts driven by the type of item being bought. If the listed item is a shulker box, bundle, or other vanilla container, the `large` layout opens (54-slot) so the contents preview can be rendered into real slots. Otherwise, the `small` layout opens (27-slot, single-row preview).

```yaml
title: 'ᴘᴜʀᴄʜᴀꜱᴇ | {item}'

small:
  size: 27
  items:
    confirm:
      slot: 11
      material: LIME_STAINED_GLASS_PANE
      name: '<green>ᴄᴏɴꜰɪʀᴍ'
      lore:
        - ''
        - '<white>Price: <gold>{formatted_price}'
        - ''
        - '<yellow>Click to buy'
      tax_lore:
        - '<white>Tax: <red>{tax_percent}%'
        - '<white>Seller receives: <gold>{formatted_seller_receives}'
      action: confirm_purchase
      sound: ui.button.click
    preview:
      slot: 13
    cancel:
      slot: 15
      material: RED_STAINED_GLASS_PANE
      name: '<red>ᴄᴀɴᴄᴇʟ'
      lore: ['', '<yellow>Click to go back']
      action: open_main
      sound: ui.button.click
    filler:
      slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 14, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26]
      material: GRAY_STAINED_GLASS_PANE
      name: ' '
      hide_tooltip: true

large:
  size: 54
  container_slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26]
  items:
    separator:
      slots: [27, 28, 29, 30, 31, 32, 33, 34, 35]
      material: GRAY_STAINED_GLASS_PANE
      name: ' '
      hide_tooltip: true
    confirm:
      slot: 38
      material: LIME_STAINED_GLASS_PANE
      name: '<green>ᴄᴏɴꜰɪʀᴍ'
      lore:
        - ''
        - '<white>Price: <gold>{formatted_price}'
        - ''
        - '<yellow>Click to buy'
      tax_lore:
        - '<white>Tax: <red>{tax_percent}%'
        - '<white>Seller receives: <gold>{formatted_seller_receives}'
      action: confirm_purchase
      sound: ui.button.click
    preview:
      slot: 40
    cancel:
      slot: 42
      material: RED_STAINED_GLASS_PANE
      name: '<red>ᴄᴀɴᴄᴇʟ'
      lore: ['', '<yellow>Click to go back']
      action: open_main
      sound: ui.button.click
    filler:
      slots: [36, 37, 39, 41, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53]
      material: GRAY_STAINED_GLASS_PANE
      name: ' '
      hide_tooltip: true
```

### large.container_slots

Slots that receive the listed shulker/bundle's contents. Items are placed in declaration order, one per content slot, no overflow. Holding the cursor over them shows the original item tooltip (vanilla behavior). Clicks on these preview slots are cancelled at the inventory level and have no effect.

### preview

A no-`material` item entry. The configured `slot:` is filled with the actual listed item (with full original metadata, name, and lore intact). `preview` is special-cased -- if you set `material:` here it is ignored.

### tax_lore

Optional appendix appended to the `confirm` button's lore but only when the listing's currency has a non-zero tax rate. Drop the field entirely if you do not want any tax line.

| Placeholder | Resolves to |
|-------------|-------------|
| `{tax_percent}` | Tax rate as a percentage (e.g. `5`). |
| `{tax}` | Absolute tax amount in the listing's currency. |
| `{formatted_seller_receives}` | The seller's net payout, currency-formatted. |
| `{seller_receives}` | The seller's net payout as a raw number. |

If a listing's currency has no tax configured, `tax_lore` is skipped silently.

### Title placeholders

`{item}` resolves to the item's display name. `{price}` resolves to the formatted price. Both also work with the `%...%` PAPI-style brackets.

---

## admin_removal.yml

Two-button confirmation panel shown when staff shift-clicks a listing in `main.yml` (requires `auauctions.admin`).

```yaml
title: 'ʀᴇᴍᴏᴠᴇ | {item}'
size: 27

items:
  return_to_seller:
    slots: [0, 1, 2, 3]
    material: GREEN_STAINED_GLASS_PANE
    name: '<green>ʀᴇᴛᴜʀɴ ᴛᴏ ꜱᴇʟʟᴇʀ'
    lore: [...]
    action: return_to_seller
    sound: ui.button.click

  preview:
    slot: 4

  destroy:
    slots: [5, 6, 7, 8]
    material: RED_STAINED_GLASS_PANE
    name: '<red>ᴅᴇꜱᴛʀᴏʏ ᴘᴇʀᴍᴀɴᴇɴᴛʟʏ'
    lore: [...]
    action: destroy_listing
    sound: ui.button.click

  destroy_confirm:
    material: RED_STAINED_GLASS_PANE
    name: '<dark_red>ᴀʀᴇ ʏᴏᴜ ꜱᴜʀᴇ?'
    lore:
      - ''
      - '<red>Click again to confirm'
      - '<red>permanent destruction!'

  filler:
    slots: [9, 10, 11, 12, 13, 14, 15, 16, 17, 19, 20, 21, 22, 23, 24, 25]
    material: GRAY_STAINED_GLASS_PANE
    name: ' '
    hide_tooltip: true

  back:
    slot: 18
    material: FLOWER_BANNER_PATTERN
    name: '<gray>ʙᴀᴄᴋ'
    lore: [...]
    action: open_main
    sound: ui.button.click

  cancel:
    slot: 26
    material: BARRIER
    name: '<red>ᴄᴀɴᴄᴇʟ'
    lore: [...]
    action: open_main
    sound: ui.button.click
```

The `destroy_confirm` item has no `slot` -- it is a template overlay applied to whichever slots `destroy` occupies after the first click, used as the second-stage warning. The action stays bound to `destroy_listing`; the second click commits.

After either button is clicked, the player is reopened to the browse GUI at the page they came from (`reopenBrowsePreserved`). They are never left looking at an empty inventory.

---

## currency_selector.yml

Shown when listing an item in a multi-currency economy. The viewer picks which currency the listing should be denominated in.

```yaml
title: 'ꜱᴇʟᴇᴄᴛ ᴄᴜʀʀᴇɴᴄʏ'
size: 27

content_slots: [10, 11, 12, 13, 14, 15, 16]

items:
  back:
    slot: 22
    material: FLOWER_BANNER_PATTERN
    name: '<gray>ʙᴀᴄᴋ'
    lore: ['', '<yellow>Click to return']
    action: open_main
    sound: ui.button.click

  filler:
    slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 17, 18, 19, 20, 21, 23, 24, 25, 26]
    material: GRAY_STAINED_GLASS_PANE
    name: ' '
    hide_tooltip: true
```

The currency icons are drawn from `economy.yml` -- each currency's `display.item:` block (material, name, lore) is rendered into the matching `content_slots[i]`. If you add a 4th currency, slot 13 fills next; if you add an 8th, the layout overflows silently and only the first 7 are reachable. Increase `size` and extend `content_slots` to accommodate more.

Clicking a currency icon closes the GUI and dispatches the actual sell -- the price entered earlier is kept in flight on the GUI object and committed via `SellHandler.sell` (or `sellFromSlot` if the player is using the click-to-list flow).

---

## sell.yml

The click-to-list frame. Acts as a passive prompt -- the inventory frame is just instructional UI; the actual listing is captured by clicks on the player's bottom inventory slots.

```yaml
title: 'ꜱᴇʟʟ ɪᴛᴇᴍꜱ'
size: 54

content_slots: [0-35]

sell_hint: '<yellow>Click to sell this item'

items:
  info:
    slot: 48
    material: BOOK
    name: '<gray>ꜱᴇʟʟ ɪɴꜱᴛʀᴜᴄᴛɪᴏɴꜱ'
    lore:
      - ''
      - '<white>Click an item from your'
      - '<white>inventory to sell it'
      - ''
      - '<gray>You will be prompted for a price'
      - '<gray>A listing fee may apply'

  back:
    slot: 49
    material: FLOWER_BANNER_PATTERN
    name: '<gray>ʙᴀᴄᴋ'
    lore: ['', '<yellow>Click to return']
    action: open_my_items
    sound: ui.button.click
```

### sell_hint

Top-level field appended to the lore of items in the player's bottom inventory while the GUI is open. Optional; defaults to nothing if missing. Do not put it under `items:` -- it lives at the same level as `title` / `size`.

### content_slots

Reserved for future preview content (e.g. items the seller has staged). Currently unused by `SellGui` but the slot indices still suppress click handling, which is why they are declared.

---

## history.yml

```yaml
title: 'ᴛʀᴀɴꜱᴀᴄᴛɪᴏɴꜱ ({page}/{max_page})'
size: 54

content_slots: [0-44]

empty:
  enabled: true
  material: PAPER
  name: 'ɴᴏ ᴛʀᴀɴꜱᴀᴄᴛɪᴏɴꜱ'
  lore:
    - ''
    - '<dark_gray>Purchases and sales appear here'

entry_lore:
  - '{lore}'
  - ''
  - '<dark_gray>ᴛʀᴀɴꜱᴀᴄᴛɪᴏɴ'
  - ''
  - '<white>Seller: <gold>{seller}'
  - '<white>Buyer: <gold>{buyer}'
  - '<white>Price: <gold>{formatted_price}'
  - '<white>Date: <gray>{date}'
```

### empty

Rendered into the first content slot when the viewer has no transactions. Set `enabled: false` to render nothing instead.

### entry_lore

Per-row template. Available placeholders:

| Placeholder | Resolves to |
|-------------|-------------|
| `{lore}` | Original lore of the sold item. |
| `{seller}` | Seller's resolved name. |
| `{buyer}` | Buyer's resolved name. |
| `{price}` | Raw price. |
| `{formatted_price}` | Currency-formatted price. |
| `{currency}` | Currency name. |
| `{date}` | Sale timestamp formatted via `time_format`. |

History pagination uses standard `prev_page` / `next_page` actions. There is no sort cycle; the database returns rows in `sold_at DESC` order.

---

## favorites.yml

Listings filtered to only those whose material is in the viewer's favorites list. Behaves as a thin wrapper over the browse GUI -- it uses its own lore template but shares the same paginated rendering pipeline.

```yaml
title: 'ꜰᴀᴠᴏʀɪᴛᴇꜱ ({page}/{max_page})'
size: 54

content_slots: [0-44]

listing_lore:
  default:
    - '{lore}'
    - ''
    - '<dark_gray>ꜰᴀᴠᴏʀɪᴛᴇᴅ ɪᴛᴇᴍ'
    - ''
    - '<white>Price: {formatted_price}'
    - '<white>Seller: <gold>{seller}'
    - '<white>Expires: <gray>{time_left}'
    - ''
    - '<yellow>Left click to purchase'
    - '<yellow>Right click to unfavorite'
```

Right-clicking a row removes the material from the player's favorites and re-renders the page. Left-clicking opens the confirm GUI as usual.

---

## notifications.yml

```yaml
title: 'ɴᴏᴛɪꜰɪᴄᴀᴛɪᴏɴꜱ ({page}/{max_page})'
size: 36

content_slots: [0-26]

notification_item:
  material: PAPER
  name: '<gold>{type}'
  lore:
    - ''
    - '<white>{message}'
    - ''
    - '<gray>{date}'
    - ''
    - '<yellow>Click to dismiss'
```

### notification_item

Top-level template for each row. Placeholders:

| Placeholder | Resolves to |
|-------------|-------------|
| `{type}` | Notification type label (e.g. "Item sold", "Listing expired"). |
| `{message}` | The notification body text. |
| `{date}` | Timestamp formatted via `time_format`. |

Clicking a notification dismisses it and re-renders the page. The `mark_all_read` action wipes the entire inbox in one DB write.

---

## stats.yml

```yaml
title: 'ꜱᴛᴀᴛɪꜱᴛɪᴄꜱ'
size: 27

items:
  personal:
    slot: 11
    material: PLAYER_HEAD
    name: '<gold>ʏᴏᴜʀ ꜱᴛᴀᴛꜱ'
    lore:
      - ''
      - '<dark_gray>ᴘᴇʀꜱᴏɴᴀʟ'
      - ''
      - '<white>Items sold: <gold>{sold_count}'
      - '<white>Items bought: <gold>{bought_count}'
      - '<white>Total earned: <gold>{total_earned}'
      - '<white>Total spent: <gold>{total_spent}'
      - '<white>Active listings: <gold>{active_count}'

  server:
    slot: 15
    material: BEACON
    name: '<gold>ꜱᴇʀᴠᴇʀ ꜱᴛᴀᴛꜱ'
    lore:
      - ''
      - '<dark_gray>ɢʟᴏʙᴀʟ'
      - ''
      - '<white>Active listings: <gold>{total_active}'
      - '<white>Transactions today: <gold>{today_count}'
      - '<white>Total volume: <gold>{total_volume}'

  back:
    slot: 22
    material: FLOWER_BANNER_PATTERN
    name: '<gray>ʙᴀᴄᴋ'
    lore: ['', '<yellow>Click to return']
    action: open_main
    sound: ui.button.click
```

### Personal placeholders

| Placeholder | Resolves to |
|-------------|-------------|
| `{sold_count}` | Number of items the viewer has sold. |
| `{bought_count}` | Number of items the viewer has bought. |
| `{total_earned}` | Total currency earned (currency-formatted). |
| `{total_spent}` | Total currency spent. |
| `{active_count}` | Active listings the viewer currently has up. |

### Server placeholders

| Placeholder | Resolves to |
|-------------|-------------|
| `{total_active}` | Total active listings server-wide. |
| `{today_count}` | Transactions completed in the last 24 hours. |
| `{total_volume}` | Currency volume across all transactions today. |

---

## PlaceholderAPI Integration

Any `name:` or `lore:` line containing `%...%` triggers PAPI resolution at render time. The result is cached for 1 second to avoid repeated expansion. PAPI placeholders compose freely with the GUI's own `{...}` placeholders -- the GUI placeholders are substituted first, then PAPI is run over what remains.

```yaml
items:
  balance_display:
    slot: 4
    material: GOLD_INGOT
    name: '<gold>$%vault_eco_balance_formatted%'
    lore:
      - ''
      - '<gray>Page {page} of {max_page}'
      - '<white>Online players: <gold>%server_online%'
```

If PlaceholderAPI is not installed, `%...%` strings are left untouched -- the placeholder text appears verbatim in the rendered tooltip.

---

## Style Conventions

Conventions used across the bundled GUIs that you should mirror when authoring new layouts:

- **Titles** use small caps Unicode characters (`ᴀʙᴄᴅᴇꜰɢʜɪᴊᴋʟᴍɴᴏᴘǫʀꜱᴛᴜᴠᴡxʏᴢ`) with `(<page>/<max_page>)` suffix.
- **Filler glass panes** use `GRAY_STAINED_GLASS_PANE`, `name: ' '`, and `hide_tooltip: true`.
- **Back buttons** use `FLOWER_BANNER_PATTERN`. **Page nav buttons** use `ARROW`.
- **Lore format**: blank line on top, `{lore}` block (or `<dark_gray>` context), blank, `<white>Label: <gold>Value` rows, blank, `<yellow>Action hint` at the bottom.
- **Colors**: `<green>` success, `<red>` error/destructive, `<yellow>` action hint, `<gold>` money/values, `<white>` labels, `<gray>` descriptions, `<dark_gray>` muted/inactive.
- **Sounds** are MiniMessage-free string keys -- standard Bukkit sound notation. Common picks: `ui.button.click`, `entity.experience_orb.pickup`, `block.note_block.pling`.
- **MiniMessage italic** is suppressed automatically; do not add `<!italic>` yourself.

---

## Reload Behavior

`/ahadmin reload` reloads every GUI YAML in place, clears the cached `MyItemsGui`/`BrowseGui` per-player instances, and re-warms the display cache for all active listings. Players currently inside a GUI keep their open inventory until they close it -- the new layout takes effect on next open.

If you change `material`, `name`, `lore`, `slot`, or any of the static layout fixtures, those are picked up immediately. If you change `listing_lore.*` templates, they apply on next render of any listing.

Layouts ship with `saveResource(false)` semantics -- AuAuctions never overwrites a customized YAML on disk. Delete the file to regenerate the default.
