# API Reference

If you are a developer writing an integration or another mod, Yet-Another-Thirst provides classes and helper methods in its `common` source set to query and manipulate thirst values or water purity.

---

## 1. Registering Hydration via Code

If you want to register hydration values for your mod's items dynamically during initialization:

```java
import dev.minhnh.yetanotherthirst.core.thirst.ThirstValues;

// Register a drink item (does not restore hunger)
ThirstValues.registerDrink(MyItems.MY_DRINK.get(), 6, 8);

// Register a food item (restores both hunger and thirst)
ThirstValues.registerFood(MyItems.MY_JUICY_FOOD.get(), 2, 3);
```

*Note: Code registrations will not overwrite user configs defined in `common.toml`.*

---

## 2. Managing Player Thirst

You can interact with a player's thirst level through platform helper services.

### Accessing Thirst State
To retrieve or modify the player's thirst state:

```java
import dev.minhnh.yetanotherthirst.platform.Services;
import dev.minhnh.yetanotherthirst.core.thirst.ThirstState;
import net.minecraft.world.entity.player.Player;

// Retrieve the player's thirst state interface
ThirstState state = Services.PLATFORM.getThirstState(player);

int thirst = state.getThirst();       // 0 - 20
int quenched = state.getQuenched();   // 0 - 20
float exhaustion = state.getExhaustion();

// Set values
state.setThirst(15);
state.setQuenched(10);
state.setExhaustion(0.0f);

// Sync with client
Services.PLATFORM.syncThirst(player);
```

---

## 3. Water Purity API

The `WaterPurity` class manages item and block purity.

### Check if Item contains Water
```java
import dev.minhnh.yetanotherthirst.core.purity.WaterPurity;

ItemStack stack = player.getItemInHand(InteractionHand.MAIN_HAND);
if (WaterPurity.isWaterFilledContainer(stack)) {
    // This is a water container (e.g. water bottle, water bucket, or water bowl)
}
```

### Getting / Setting Purity
Purity values are stored as NBT integer tags (`Purity: 0-3`) on item stacks.
```java
int purity = WaterPurity.getPurity(stack); // returns 0 (Dirty) to 3 (Purified)

// Set stack purity
WaterPurity.addPurity(stack, 3); // Mark as Purified
```

### Applying Purity Effects
To manually apply the bad-status effects (poison, hunger, nausea) to a player based on drinking water purity:
```java
// Returns true if the drink should still restore hydration after effects are applied
boolean shouldHydrate = WaterPurity.givePurityEffects(player, purity);
```
