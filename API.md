# Developer API

Other plugins can query listings, listen to listing lifecycle events, and register custom currencies for AuAuctions.

## Adding the Dependency

AuAuctions is published via JitPack.

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.auvq:AuAuctions:v1.0.0")
}
```

### Gradle (Groovy)

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.auvq:AuAuctions:v1.0.0'
}
```

### Maven

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.auvq</groupId>
    <artifactId>AuAuctions</artifactId>
    <version>v1.0.0</version>
    <scope>provided</scope>
</dependency>
```

Replace `v1.0.0` with the release tag or commit hash you want to build against.

Add AuAuctions as a soft dependency in `plugin.yml` or `paper-plugin.yml`:

```yaml
softdepend:
  - AuAuctions
```

## Accessing the API

`AuAuctionsProvider.get()` returns an `Optional<AuAuctionsAPI>` only after AuAuctions has finished enabling. Wait until your own plugin's `onEnable` completes (or listen for `PluginEnableEvent` on AuAuctions) before calling it.

```java
import me.auvq.auAuctions.api.AuAuctionsAPI;
import me.auvq.auAuctions.api.AuAuctionsProvider;

if (!AuAuctionsAPI.isLoaded()) {
    getLogger().warning("AuAuctions not loaded yet.");
    return;
}

AuAuctionsProvider api = AuAuctionsAPI.get();
```

`AuAuctionsAPI.get()` throws `IllegalStateException` if the plugin has not yet registered its provider, so always guard with `isLoaded()` when you cannot guarantee load order.

| Method | Return | Description |
|--------|--------|-------------|
| `AuAuctionsAPI.isLoaded()` | `boolean` | True once AuAuctions has registered the provider. |
| `AuAuctionsAPI.get()` | `AuAuctionsProvider` | Provider instance. Throws `IllegalStateException` if not loaded. |

## Listing Operations

`AuAuctionsProvider` exposes read-only access to the in-memory listing cache plus a hook for registering custom currencies.

### getActiveListings

```java
List<Listing> active = api.getActiveListings();
for (Listing listing : active) {
    Bukkit.broadcastMessage(listing.getItemName() + " for " + listing.getPrice());
}
```

Returns every listing currently in the `ACTIVE` state.

### getListing

```java
UUID id = UUID.fromString("...");
Optional<Listing> result = api.getListing(id);
result.ifPresent(listing -> getLogger().info("Found: " + listing.getItemName()));
```

Returns the listing with the given ID, or `Optional.empty()` if it does not exist.

### getListingsForSeller

```java
List<Listing> mine = api.getListingsForSeller(player.getUniqueId());
```

Returns every listing (any state) created by the given seller.

### getActiveCount

```java
int slotsUsed = api.getActiveCount(player.getUniqueId());
if (slotsUsed >= 10) {
    player.sendMessage("You have reached the listing cap.");
}
```

Returns the number of currently active listings for the seller. Cheaper than calling `getListingsForSeller` and filtering.

### registerCurrency

```java
api.registerCurrency(new GemsCurrencyHook(), 0.05);
```

Registers a custom `CurrencyHook` with a tax rate between `0.0` and `0.99`. See the [Custom Currency Hook](#custom-currency-hook) section.

| Method | Return | Description |
|--------|--------|-------------|
| `getActiveListings()` | `List<Listing>` | All currently active listings. |
| `getListing(UUID)` | `Optional<Listing>` | Listing by ID, or empty if not found. |
| `getListingsForSeller(UUID)` | `List<Listing>` | All listings (any state) created by a seller. |
| `getActiveCount(UUID)` | `int` | Active listing count for a seller. |
| `registerCurrency(CurrencyHook, double)` | `void` | Register a custom currency with the given tax rate (0.0 to 0.99). |

## The Listing Type

`Listing` is the read-only data type returned by every query. All accessors are non-blocking; the underlying object lives in the RAM-first cache.

```java
UUID       id        = listing.getId();           // unique listing id
UUID       sellerId  = listing.getSellerId();     // seller uuid
long       price     = listing.getPrice();        // price in smallest unit
String     currency  = listing.getCurrency();     // currency name
ListingState state   = listing.getState();        // current lifecycle state
ItemStack  item      = listing.getItem();         // deserialized copy of the item
String     name      = listing.getItemName();     // item display name
String     material  = listing.getItemMaterial(); // material type name
int        amount    = listing.getItemAmount();   // stack size
boolean    enchanted = listing.isItemEnchanted(); // true if item has enchantments
long       createdAt = listing.getCreatedAt();    // epoch ms when created
long       expiryAt  = listing.getExpiryAt();     // epoch ms when listing expires
UUID       buyerId   = listing.getBuyerId();      // buyer uuid, null until sold
```

| Method | Return | Description |
|--------|--------|-------------|
| `getId()` | `UUID` | Unique listing identifier. |
| `getSellerId()` | `UUID` | UUID of the player who created the listing. |
| `getPrice()` | `long` | Listed price in the smallest currency unit. |
| `getCurrency()` | `String` | Name of the currency used for the listing. |
| `getState()` | `ListingState` | Current lifecycle state. |
| `getItem()` | `ItemStack` | A fresh deserialized copy of the listed item. |
| `getItemName()` | `String` | Display name of the listed item. |
| `getItemMaterial()` | `String` | Material type name of the listed item. |
| `getItemAmount()` | `int` | Stack size of the listed item. |
| `isItemEnchanted()` | `boolean` | True if the item has any enchantments. |
| `getCreatedAt()` | `long` | Epoch milliseconds when the listing was created. |
| `getExpiryAt()` | `long` | Epoch milliseconds when the listing expires. |
| `getBuyerId()` | `UUID` (nullable) | Buyer UUID, or `null` if not yet sold. |

`getItem()` returns a defensive copy. Mutating it does not affect the underlying listing.

## ListingState Enum

```java
public enum ListingState {
    ACTIVE,      // Visible and available for purchase
    PROCESSING,  // Purchase in progress, listing is temporarily locked
    SOLD,        // Purchased by a buyer
    EXPIRED,     // Duration elapsed without a sale
    CANCELLED    // Cancelled by the seller or an admin
}
```

| State | Meaning |
|-------|---------|
| `ACTIVE` | Listing is in the browse GUI and accepting purchases. |
| `PROCESSING` | Buyer has clicked through; listing is locked while the transaction completes. |
| `SOLD` | Successfully purchased. The seller can collect the payout from the collection bin. |
| `EXPIRED` | Duration elapsed before a buyer was found. The seller can reclaim the item. |
| `CANCELLED` | Removed by the seller or an admin before sale or expiry. |

```java
if (listing.getState() == ListingState.ACTIVE) {
    // Safe to advertise
}
```

## Events

All events live in the `me.auvq.auAuctions.api.event` package. Register them with Bukkit's normal `@EventHandler` system.

### ListingCreateEvent

Fired before a listing is created on the entity thread. **Cancellable.** Cancelling stops the listing from being inserted and refunds nothing (no item or money has changed hands yet).

```java
@EventHandler
public void onListingCreate(ListingCreateEvent event) {
    Player seller = event.getSeller();
    ItemStack item = event.getItem();
    long price = event.getPrice();
    String currency = event.getCurrency();

    if (item.getType() == Material.BEDROCK) {
        seller.sendMessage("You cannot list bedrock.");
        event.setCancelled(true);
    }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `getSeller()` | `Player` | The player creating the listing. |
| `getItem()` | `ItemStack` | The item being listed. |
| `getPrice()` | `long` | The listed price. |
| `getCurrency()` | `String` | The currency name. |
| `isCancelled()` / `setCancelled(boolean)` | `boolean` | Cancellation flag. |

### ListingPurchaseEvent

Fired before a purchase is processed on the entity thread. **Cancellable.** Cancelling stops the transaction; no money or item is moved.

```java
@EventHandler
public void onListingPurchase(ListingPurchaseEvent event) {
    Player buyer = event.getBuyer();
    Listing listing = event.getListing();

    if (listing.getPrice() > 1_000_000 && !buyer.hasPermission("server.bigspender")) {
        buyer.sendMessage("Big purchases require permission.");
        event.setCancelled(true);
    }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `getBuyer()` | `Player` | The player making the purchase. |
| `getListing()` | `Listing` | The listing being purchased. |
| `isCancelled()` / `setCancelled(boolean)` | `boolean` | Cancellation flag. |

### ListingExpireEvent

Fired when a listing expires due to its duration elapsing. **Not cancellable.** Called asynchronously.

```java
@EventHandler
public void onListingExpire(ListingExpireEvent event) {
    Listing listing = event.getListing();
    getLogger().info(listing.getItemName() + " expired without a sale.");
}
```

| Field | Type | Description |
|-------|------|-------------|
| `getListing()` | `Listing` | The listing that expired. |

### ListingCancelEvent

Fired when a listing is cancelled by the seller or an admin. **Not cancellable.** Called asynchronously.

```java
@EventHandler
public void onListingCancel(ListingCancelEvent event) {
    Listing listing = event.getListing();
    UUID cancelledBy = event.getCancelledBy(); // null if system-cancelled
    boolean isAdmin = event.isAdmin();

    if (isAdmin) {
        getLogger().info("Admin " + cancelledBy + " removed listing " + listing.getId());
    }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `getListing()` | `Listing` | The listing that was cancelled. |
| `getCancelledBy()` | `UUID` (nullable) | UUID of the player who cancelled, or `null` if system-cancelled. |
| `isAdmin()` | `boolean` | True if cancelled via admin command. |

## Custom Currency Hook

Implement `CurrencyHook` to plug a custom economy into AuAuctions. Register the hook once at plugin enable time.

```java
public interface CurrencyHook {
    String getName();
    double getBalance(Player player);
    boolean withdraw(Player player, long amount);
    boolean deposit(Player player, long amount);
    boolean depositOffline(UUID playerId, long amount);
    boolean supportsOffline();
}
```

| Method | Return | Description |
|--------|--------|-------------|
| `getName()` | `String` | Unique display name for this currency (e.g. `"Gems"`). |
| `getBalance(Player)` | `double` | Player's current balance. |
| `withdraw(Player, long)` | `boolean` | Deduct amount. Return true on success. |
| `deposit(Player, long)` | `boolean` | Credit online player. Return true on success. |
| `depositOffline(UUID, long)` | `boolean` | Credit offline player by UUID. Return true on success. |
| `supportsOffline()` | `boolean` | Whether `depositOffline` is implemented reliably. |

### Example: a server-balance currency

```java
import me.auvq.auAuctions.api.AuAuctionsAPI;
import me.auvq.auAuctions.api.AuAuctionsProvider;
import me.auvq.auAuctions.api.CurrencyHook;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;

public final class GemsHook implements CurrencyHook {

    private final ConcurrentMap<UUID, Long> balances = new ConcurrentHashMap<>();

    @Override
    public String getName() {
        return "Gems";
    }

    @Override
    public double getBalance(Player player) {
        return balances.getOrDefault(player.getUniqueId(), 0L);
    }

    @Override
    public boolean withdraw(Player player, long amount) {
        return balances.merge(player.getUniqueId(), -amount, (existing, delta) -> {
            long next = existing + delta;
            return next < 0 ? null : next;
        }) != null;
    }

    @Override
    public boolean deposit(Player player, long amount) {
        balances.merge(player.getUniqueId(), amount, Long::sum);
        return true;
    }

    @Override
    public boolean depositOffline(UUID playerId, long amount) {
        balances.merge(playerId, amount, Long::sum);
        return true;
    }

    @Override
    public boolean supportsOffline() {
        return true;
    }
}
```

Register it during your plugin's enable:

```java
public final class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        if (!AuAuctionsAPI.isLoaded()) {
            getLogger().warning("AuAuctions not loaded; gems currency disabled.");
            return;
        }

        AuAuctionsProvider api = AuAuctionsAPI.get();
        api.registerCurrency(new GemsHook(), 0.05); // 5% tax
    }
}
```

The currency name returned by `getName()` is what players reference in `/auction sell <price> <currency>` and is what appears in `Listing.getCurrency()`. Make it short and unique.

If `supportsOffline()` returns `false`, AuAuctions will redirect payouts to the seller's collection bin until they next come online.

## Maven Repository (alternative)

If you prefer not to use Gradle, the Maven snippet from [Adding the Dependency](#adding-the-dependency) is the recommended path. JitPack builds release tags on demand the first time they are requested.

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.auvq</groupId>
        <artifactId>AuAuctions</artifactId>
        <version>v1.0.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

The `provided` scope mirrors Gradle's `compileOnly` so the plugin jar is not bundled into your build output.
