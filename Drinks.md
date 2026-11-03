# Drinks

Yet-Another-Thirst offers diverse ways to quench thirst, from natural sources to handcrafted drinks and extensive third-party mod beverages.

## Environmental Drinking

### 1. Rain Drinking
- When standing in the rain, look directly up into the sky to drink falling raindrops.
- Can be toggled via `drinkRainWater` in `common.toml` / `common.json`.
- Triggers the **Singin' in the Rain** advancement.

### 2. Hand Drinking
- **Shift + Right-Click** an open water source block with an empty hand to drink directly from it.
- Disabled by default for gameplay balance (`canDrinkByHand = false`).
- By default, restores `3` thirst and `2` quenched points (`handDrinkingThirst`, `handDrinkingQuenched`).
- Requires both hands to be empty if `drinkBothHandsNeeded = true`.
- Applies the purity debuffs of the source block directly to the player.
- Triggers the **Desperate Measures** advancement.

---

## Custom Drink Items

| Item | ID | Thirst | Quenched | Boilable |
| :--- | :--- | :---: | :---: | :---: |
| **Terracotta Water Bowl** | `yet_another_thirst:terracotta_water_bowl` | `5` | `7` | Yes |
| **Wooden Water Bowl** | `yet_another_thirst:wooden_water_bowl` | `5` | `7` | No |

---

## Built-in Drink Values

Yet-Another-Thirst comes with built-in hydration values for vanilla items and numerous popular mods. No manual configuration is required.

### Vanilla Minecraft
- **Water Bottle** (`minecraft:potion` with water): `6` thirst, `8` quenched
- **Honey Bottle**: `3` thirst, `4` quenched
- **Milk Bucket**: `2` thirst, `4` quenched

### Modded Beverages

| Mod Namespace | Supported Drinks & Items |
| :--- | :--- |
| **Create** (`create`) | Builder's Tea |
| **Farmer's Delight** (`farmersdelight`) | Apple Cider, Melon Juice, Milk Bottle, Soups, Stews |
| **Farmer's Respite** (`farmersrespite`) | Green, Yellow, Black, Rose Hip, Dandelion, and Gambler's Teas; Coffee, Melon Juice, Apple Cider (including Long and Strong variants) |
| **Brewin' and Chewin'** (`brewinandchewin`) | Beer, Vodka, Rice Wine, Mead, Egg Grog, Glittering Grenadine, Bloody Mary, Salty Folly, Pale Jane, Saccharine Rum, Strongroot Ale, Dread Nog, Kombucha, Red Rum, Steel Toe Stout |
| **Collector's Reap** (`collectorsreap`) | Pink Limeade, Berry Limeade, Limeade, Pomegranate Black Tea, Lime Green Tea, Popsicles |
| **Farm & Charm** (`farm_and_charm`) | Nettle Tea, Ribwort Tea, Strawberry Tea (cups and pots), Soups, Fruit Dishes |
| **Tough As Nails** (`toughasnails`) | Canteens (Leather, Copper, Iron, Gold, Diamond, Netherite), Water Bottles (Dirty, Purified), Juices, Ice Cream |
| **Cold Sweat** (`cold_sweat`) | Filled Waterskins (Normal, Cold, Hot) |
| **Supernatural** (`supernatural`) | Blood Bottle |
| **[Let's Do] Brewery** (`brewery`) | Beers (Barley, Haley, Hops, Nettle, Oat, Wheat), Dark Brew, Whiskeys (AK, Carrascon, Cristel Walker, Jamesons) |
| **[Let's Do] Bakery** (`bakery`) | Cakes, Pies, Cupcakes, Pastries |
| **[Let's Do] Beachparty** (`beachparty`) | Open Coconut, Cocktails, Milkshakes, Popsicles, Ice Creams, Sundaes |
| **[Let's Do] HerbalBrews** (`herbalbrews`) | Green, Black, Hibiscus, Lavender, Yerba Mate, Rooibos, and Oolong Teas; Coffee, Milk Coffee, Flasks |
| **Vanilla Delight** (`vanilladelight`) | Juices, Teas, Milkshakes, Fruit Slices, Salads, Stews, Custards, Puddings, Pie Slices |
| **Fruits Delight** (`fruitsdelight`) | Juices, Teas, Fruit Wines, Fruits, Popsicles, Shaved Ice, Jellies |
| **Delightful** (`delightful`) | Teas, Lavender/Azalea Drinks, Prickly Pear Juice, Milkshakes, Jam Jars, Popsicles, Ice Creams |
| **Hearth & Harvest** (`hearthandharvest`) | Goat/Chocolate Milk, Fruit Juices, Beer, Root Beer, Hard Cider, Mead, Moonshine, Fruit Wines, Jams, Pickled Vegetables |
| **Crock Pot** (`crockpot`) | Milk Bottle, Syrup, Avaj, Hot Cocoa, Veg Stinger, Teas, Gazpacho, Soups, Stews, Popsicles, Ice Cream |

---

## Tooltip & HUD Integrations

### AppleSkin Integration
- **Tooltip Values**: Appends thirst and quenched icons and restoration numbers to item tooltips.
- **HUD Preview**: Flashes predicted hydration restoration on the droplet bar when holding drink items.

### Jade Integration
- Shows hydration values and drink icons directly inside the Jade HUD tooltip.
