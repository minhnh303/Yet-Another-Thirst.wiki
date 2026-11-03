# API Reference

Yet-Another-Thirst provides a public API and platform service abstractions in its `common` source set to query and manipulate thirst values and water purity.

## 1. Unified API Access (`YetAnotherThirstAPI`)

The primary entry point is:
`dev.minhnh.yetanotherthirst.api.YetAnotherThirstAPI`

### Methods

| Method | Return Type | Description |
| :--- | :---: | :--- |
| `getThirstState(Player player)` | `ThirstState` | Returns the player's underlying thirst state object. |
| `getThirst(Player player)` | `int` | Returns current thirst value (`0`–`20`). |
| `setThirst(Player player, int thirst)` | `void` | Sets current thirst value and triggers client sync. |
| `getQuenched(Player player)` | `int` | Returns current quenched buffer value (`0`–`20`). |
| `setQuenched(Player player, int quenched)` | `void` | Sets current quenched value and triggers client sync. |
| `getExhaustion(Player player)` | `float` | Returns current thirst exhaustion value (`0.0`–`4.0`). |
| `setExhaustion(Player player, float exhaustion)` | `void` | Sets exhaustion value and triggers client sync. |
| `addExhaustion(Player player, float amount)` | `void` | Adds exhaustion value and triggers client sync. |
| `isThirstEnabled(Player player)` | `boolean` | Checks if thirst is enabled for the player. |
| `setThirstEnabled(Player player, boolean enabled)` | `void` | Toggles thirst state and triggers client sync. |
| `drink(Player player, int thirst, int quenched)` | `void` | Simulates drinking, adding thirst and quenched points with client sync. |
| `sync(Player player)` | `void` | Manually syncs `ServerPlayer` thirst state to client. |
| `registerDrink(Item item, int thirst, int quenched)` | `void` | Dynamically registers an item as a drink (does not overwrite user configs). |
| `registerFood(Item item, int thirst, int quenched)` | `void` | Dynamically registers an item as hydrating food (does not overwrite user configs). |
| `isWaterFilledContainer(ItemStack stack)` | `boolean` | Checks if stack contains water (potion, bowl, bucket). |
| `getPurity(ItemStack stack)` | `int` | Reads `Purity` NBT integer tag (`0`–`3`). |
| `setPurity(ItemStack stack, int purity)` | `void` | Updates stack `Purity` NBT integer tag (`0`–`3`). |
| `givePurityEffects(Player player, int purity)` | `boolean` | Applies purity debuffs (nausea, hunger, poison, thirsty) based on purity level. |

---

## 2. Registering Hydration via Code

```java
import dev.minhnh.yetanotherthirst.api.YetAnotherThirstAPI;

// Register a beverage (restores thirst and quenched buffer)
YetAnotherThirstAPI.registerDrink(MyItems.CUSTOM_DRINK.get(), 6, 8);

// Register a hydrating food (restores both hunger and thirst)
YetAnotherThirstAPI.registerFood(MyItems.CUSTOM_FRUIT.get(), 2, 3);
```

---

## 3. Platform Service Interface (`IPlatformHelper`)

For direct platform capability interaction via `Services.PLATFORM`:

```java
import dev.minhnh.yetanotherthirst.platform.Services;
import dev.minhnh.yetanotherthirst.core.thirst.ThirstState;
import net.minecraft.world.entity.player.Player;

ThirstState state = Services.PLATFORM.getThirstState(player);
int thirst = state.getThirst();
int quenched = state.getQuenched();

state.setThirst(15);
state.setQuenched(10);
Services.PLATFORM.syncThirst(player);
```

---

## 4. Water Purity API

```java
import dev.minhnh.yetanotherthirst.api.YetAnotherThirstAPI;

ItemStack stack = player.getItemInHand(InteractionHand.MAIN_HAND);
if (YetAnotherThirstAPI.isWaterFilledContainer(stack)) {
    int purity = YetAnotherThirstAPI.getPurity(stack); // 0 (Dirty) to 3 (Purified)
    boolean shouldHydrate = YetAnotherThirstAPI.givePurityEffects(player, purity);
}
```
