# Economy

AuAuctions integrates with currency plugins through `CurrencyHook` implementations. Every active hook registers as a separate currency in the auction house, and players can list, browse, and buy in any of them.

Currency definitions live in `plugins/AuAuctions/economy.yml`. Tax, listing fees, and tax rounding live in `config.yml` under `auction:`. All hooks are optional - the plugin runs fully on Vault alone, and registers extra currencies only when their plugins are detected.

When a hook plugin is detected on startup, you'll see `Registered currency: <name> (tax: X%)` in console. If the plugin isn't installed, the entry in `economy.yml` is skipped silently.

## Built-in Currencies

### Vault

Works with any Vault-compatible economy provider (EssentialsX, CMI, ezEconomy, etc.). Enabled by default - this is the currency most servers use.

```yaml
Vault:
  register: true
  tax: 0
  display:
    raw: Vault
    gui: '<gold>{price} coins'
    item:
      material: GOLD_INGOT
      name: '<gold>Vault'
      lore: ['', '<yellow>Click to select']
```

Requires the Vault plugin and an economy provider plugin. If `Vault` is not installed, the hook silently does nothing - no error.

Supports offline deposits, so a buyer's payment goes straight to the seller's account whether they're online or not.

### Experience

Uses player XP as the currency. Disabled by default. No external plugin required.

```yaml
Experience:
  register: false
  tax: 0
  display:
    raw: Experience
    gui: '<aqua>{price} XP'
    item:
      material: EXPERIENCE_BOTTLE
      name: '<aqua>Experience'
      lore: ['', '<yellow>Click to select']
```

Balance is the player's total XP (computed from level + progress, not just `getTotalExperience()`). Withdraws subtract that amount; deposits add via `player.giveExp()`.

Offline deposits are queued in `pending_xp.dat` in the plugin folder and granted the next time the player logs in. The file is written atomically with a `.tmp + move` to survive crashes.

### PlayerPoints

Requires the `PlayerPoints` plugin. Disabled by default - even with the plugin installed you must flip `register: true` to use it.

```yaml
PlayerPoints:
  register: false
  tax: 0
  display:
    raw: Points
    gui: '<aqua>{price} Points'
    item:
      material: EMERALD
      name: '<aqua>Points'
      lore: ['', '<yellow>Click to select']
```

PlayerPoints stores balances as `int`, so the plugin caps amounts above `Integer.MAX_VALUE` at withdraw/deposit time and the transaction fails cleanly. Set `auction.max_price` in `config.yml` accordingly.

### CoinsEngine / ExcellentEconomy

Same hook for both - CoinsEngine and ExcellentEconomy are the same plugin (NightExpress's currency framework), and AuAuctions reads them through the `ExcellentEconomyAPI`.

Each sub-key under `CoinsEngine:` is a CoinsEngine currency ID (e.g. `coins`, `gems`, `tokens`). You can register as many CoinsEngine currencies as you want, side by side.

```yaml
CoinsEngine:
  coins:
    register: true
    tax: 0
    display:
      raw: Coins
      gui: '<gold>{price} Coins'
      item:
        material: GOLD_NUGGET
        name: '<gold>Coins'
        lore: ['', '<yellow>Click to select']
  gems:
    register: true
    tax: 5
    display:
      raw: Gems
      gui: '<light_purple>{price} Gems'
      item:
        material: DIAMOND
        name: '<light_purple>Gems'
        lore: ['', '<yellow>Click to select']
```

If the `CoinsEngine` block is missing from `economy.yml` entirely, no currencies are registered - you must add at least one explicit entry. To disable a currency without deleting its config, set `register: false`.

Offline deposits use `depositAsync` with a 5-second timeout. If CoinsEngine doesn't respond in time the operation fails and the money is rolled back to the buyer.

## Tax

Tax is applied on the seller side: the buyer always pays the full listed price, and the seller receives `price - tax`. Set per currency in `economy.yml`:

```yaml
Vault:
  tax: 5
```

The value is a percentage. `5` = 5%. Internally clamped to `0` minimum and `0.99` maximum (99%).

A 5% tax on a 1000 coin sale: buyer pays 1000, seller receives 950, the 50 vanishes (it isn't deposited anywhere - it's just a sink).

### Tax rounding

Set in `config.yml` under `auction:`. Affects how the tax amount is rounded when it doesn't divide evenly.

```yaml
auction:
  tax_rounding: round   # round (nearest), ceil (up), floor (down)
```

Default is `round`. Anything other than `floor` or `round` falls through to `ceil` behaviour, so unknown values still round in the server's favour.

### Tax exempt below

Skip tax on small listings entirely. Useful for currencies with decimal balances where a tiny listing would round to zero tax anyway, or to avoid taxing trivial sales.

```yaml
auction:
  tax_exempt_below: 100   # listings under 100 are not taxed (0 = tax everything)
```

### Confirm GUI display

When tax is enabled, the purchase confirm GUI shows the percentage and seller payout via the `tax_lore` block in `guis/confirm.yml`:

```yaml
confirm:
  lore:
    - ''
    - '<white>Price: <gold>{formatted_price}'
    - ''
    - '<yellow>Click to buy'
  tax_lore:
    - '<white>Tax: <red>{tax_percent}%'
    - '<white>Seller receives: <gold>{formatted_seller_receives}'
```

When tax is `0` the `tax_lore` lines are omitted from the lore.

## Listing Fee

Charged to the seller at the moment they create the listing. Distinct from sales tax - the fee is paid up front whether or not the item ever sells. Configured in `config.yml`:

```yaml
auction:
  listing_fee: 0           # flat fee, in the listing's currency
  listing_fee_percent: 0   # percentage of the listing price
```

Both can be combined. Total fee = `listing_fee + (price * listing_fee_percent / 100)`.

The fee is charged in **the listing's currency** - list a 1000 gem item with `listing_fee: 50`, and the seller pays 50 gems, not 50 Vault coins.

If the fee charge fails (insufficient funds) the listing is rejected before the item leaves the player's inventory. If a downstream step fails after the fee is charged, the fee is refunded automatically.

### Fee exempt permission

Players with `auauctions.fee.exempt` skip listing fees on `/ah sell`. Use this for staff or donor ranks. The permission is checked on every listing attempt, including relisting expired items from the collection bin.

## Custom Currencies via PlaceholderAPI

Any plugin that exposes a balance through PlaceholderAPI and provides `give`/`take` console commands can be wired up as a currency. Requires the `PlaceholderAPI` plugin.

The default `economy.yml` has the section commented out. Uncomment and fill it in:

```yaml
placeholder_currencies:
  tokens:
    register: true
    tax: 0
    placeholder: '%tokenmanager_tokens%'
    give-command: 'tm give {player} {amount}'
    take-command: 'tm take {player} {amount}'
    display:
      raw: Tokens
      gui: '<white>{price} <gold>Tokens'
      item:
        material: SUNFLOWER
        name: '<gold>Tokens'
        lore: ['', '<yellow>Click to select']
```

| Key | Description |
|-----|-------------|
| `placeholder` | PAPI placeholder that returns the balance as a number. Commas are stripped before parsing. |
| `give-command` | Console command to grant currency. `{player}` and `{amount}` are replaced. |
| `take-command` | Console command to remove currency. `{player}` and `{amount}` are replaced. |
| `display.raw` | Internal name used in messages and the API. |
| `display.gui` | Format used in GUI lore. `{price}` becomes the formatted amount. |
| `display.item` | Item shown in the currency selector GUI. |

Both `give-command` and `give_command` (underscore) are accepted, same for `take`.

The hook tracks **pending debits** internally - between when a withdraw is requested and when the take command actually executes on the main thread, the placeholder balance hasn't updated yet. The hook subtracts the in-flight debit from the placeholder reading so a player can't double-spend by listing twice in the same tick.

If the placeholder returns something the hook can't parse as a number, a warning is logged and the balance is treated as `0`.

## Custom Currencies via API

For currencies that don't fit the PAPI pattern - for example, a hand-rolled token system or a currency that lives in another plugin's database - implement `CurrencyHook` directly.

```java
public final class MyCurrency implements CurrencyHook {

    @Override
    public @NonNull String getName() {
        return "MyCurrency";
    }

    @Override
    public double getBalance(@NonNull Player player) {
        return MyPlugin.getInstance().getBalance(player.getUniqueId());
    }

    @Override
    public boolean withdraw(@NonNull Player player, long amount) {
        return MyPlugin.getInstance().withdraw(player.getUniqueId(), amount);
    }

    @Override
    public boolean deposit(@NonNull Player player, long amount) {
        return MyPlugin.getInstance().deposit(player.getUniqueId(), amount);
    }

    @Override
    public boolean depositOffline(@NonNull UUID playerId, long amount) {
        return MyPlugin.getInstance().depositOffline(playerId, amount);
    }

    @Override
    public boolean supportsOffline() {
        return true;
    }
}
```

Register it after AuAuctions has loaded:

```java
AuAuctionsAPI.get().registerCurrency(new MyCurrency(), 0.05);
```

The second argument is the tax rate as a fraction (`0.05` = 5%). It's clamped to `[0, 0.99]`.

If `supportsOffline()` returns `false`, payouts to offline sellers fall back to the collection bin or the offline-payout queue depending on the operation.

## Multi-Currency UX

When more than one currency is registered, AuAuctions exposes a few extra UI elements automatically.

### Currency selector

On `/ah sell`, before the price prompt, the player gets `currency_selector.yml`:

```yaml
title: 'ꜱᴇʟᴇᴄᴛ ᴄᴜʀʀᴇɴᴄʏ'
size: 27
content_slots: [10, 11, 12, 13, 14, 15, 16]
```

The selector pulls each currency's `display.item` block. With one currency registered, the selector is skipped - the lone currency is used by default.

### Currency filter

The browse GUI gets a cycle button at slot 50 of `main.yml`:

```yaml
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

Clicking cycles `All -> Vault -> Coins -> Gems -> All`. The button is hidden when only one currency is registered.

### Per-listing currency

Each listing stores its currency name on creation. Browse, buy, cancel, expire, and admin actions all use that stored value - there's no automatic conversion between currencies.

## Default Currency

There's no `default_currency` config key. The "default" is whichever currency was registered first, in the order: `Vault -> Experience -> PlayerPoints -> CoinsEngine entries -> placeholder_currencies entries -> API-registered hooks`.

In practice, with Vault enabled (the default) Vault is the default. If you disable Vault and enable Experience, Experience becomes the default. The default is only used in fallback paths - anywhere a player or listing has an explicit currency, that one wins.

## Disabling a Currency

Set `register: false` rather than deleting the block. Keeps the display config around if you re-enable later.

```yaml
PlayerPoints:
  register: false
```

For CoinsEngine sub-currencies:

```yaml
CoinsEngine:
  gems:
    register: false
```

## Summary Table

| Currency | Plugin Required | Offline Payouts | Default |
|----------|-----------------|-----------------|---------|
| Vault | Vault + economy provider | Yes | Enabled |
| Experience | None | Yes (via `pending_xp.dat`) | Disabled |
| PlayerPoints | PlayerPoints | Yes | Disabled |
| CoinsEngine | CoinsEngine / ExcellentEconomy | Yes (5s timeout) | Disabled per-currency |
| Placeholder | PlaceholderAPI + target plugin | Yes (offline name lookup) | Disabled |
| Custom (API) | Implementor's plugin | Implementor decides | N/A |
