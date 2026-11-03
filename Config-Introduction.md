# Config Introduction

Yet-Another-Thirst features a modular configuration structure located in:

📂 `config/yet_another_thirst/`

Depending on the mod loader, configuration files use **TOML** (Forge, NeoForge) or **JSON** (Fabric). Automatic migration handles upgrading from legacy single-file configs, and 1.21 builds support configuration auto-healing to inject new keys into existing files without resetting changes.

---

## File Overview

| File | Loader Format | Authority | Contents |
| :--- | :--- | :---: | :--- |
| `common.toml` / `common.json` | TOML / JSON | Server | General hydration rules, mob effects, dehydration damage, climate depletion, water purity chances, world altitudes, and hand drinking. |
| `items.toml` / `items.json` | TOML / JSON | Server | Water bottle stack sizes, custom drinks and juicy foods lists, blacklist, Filter Frame speeds and durabilities, Water Boiler capacity and energy. |
| `compat.toml` / `compat.json` | TOML / JSON | Server | AppleSkin, Tough As Nails, Cold Sweat, Supernatural, Vampirism, and EnvironmentZ integrations. |
| `client.toml` / `client.json` | TOML / JSON | Client | HUD droplet bar horizontal and vertical pixel offsets. |

---

## 1. `common.toml` / `common.json`

### `[general]`
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `extraHydrationConvertsToQuenched` | Boolean | `true` | Convert overflow hydration into quenched buffer points. |
| `thirstDepletesInPeaceful` | Boolean | `false` | Allow thirst to deplete in Peaceful difficulty. |
| `drinkRainWater` | Boolean | `true` | Allow players to drink rain by looking straight up during storms. |
| `depletesWhenNausea` | Boolean | `true` | Deplete thirst faster while the player has Nausea. |
| `sprintPrevention` | Boolean | `true` | Block sprinting when thirst drops to or below the sprint threshold. |
| `sprintThreshold` | Integer | `6` | Thirst level at or below which sprinting is disabled (6 = 3 droplets). |
| `dehydrationHaltsHealthRegen` | Boolean | `true` | Suspend natural food regeneration while the thirst bar is not completely full. |
| `suspendThirstEffects` | List of Strings | `["tombstone:ghostly_shape"]` | Effects that completely suspend thirst ticking, damage, and sprint lockout. |
| `pauseDepletionEffects` | List of Strings | `["farmersdelight:nourishment", ...]` | Effects that pause exhaustion depletion from movement. |
| `regenThirstEffects` | List of Strings | `["farmersdelight:nourishment", ...]` | Effects that periodically restore thirst. |
| `regenThirstInterval` | Integer | `40` | Tick interval between regeneration pulses from regen effects. |
| `regenThirstAmount` | Integer | `1` | Thirst points restored per regeneration pulse. |

### `[effects]`
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `hydrationEffectThirstPerTick` | Integer | `1` | Base thirst restored per tick per level of the Hydration effect. |
| `hydrationEffectQuenchedPerTick` | Integer | `1` | Base quenched restored per tick per level of the Hydration effect. |
| `thirstyEffectExhaustionPerTick` | Double | `0.005` | Base thirst exhaustion added per tick per level of the Thirsty effect. |

### `[dehydration]`
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `dehydrationDamage` | Double | `1.0` | Damage dealt per dehydration pulse when thirst is 0. |
| `damageIntervalTicks` | Integer | `40` | Tick interval between dehydration damage pulses. |
| `dehydrationDamageEasyLimit` | Double | `10.0` | Minimum health remaining on Easy difficulty when damaged by dehydration. |
| `dehydrationDamageNormalLimit` | Double | `0.0` | Minimum health remaining on Normal difficulty (0.0 = lethal). |
| `dehydrationDamageHardLimit` | Double | `0.0` | Minimum health remaining on Hard difficulty (0.0 = lethal). |

### `[depletion]`
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `thirstDepletionModifier` | Double | `1.2` | Thirst depletion rate relative to vanilla hunger exhaustion. |
| `netherThirstDepletionModifier` | Double | `3.0` | Depletion multiplier in ultra-warm dimensions (Nether). |
| `fireResistanceDehydrationModifier` | Double | `0.0` | Depletion multiplier while Fire Resistance is active (0.0 = halts depletion). |
| `biomeDehydrationModifier` | Boolean | `true` | Scale depletion based on biome temperature and humidity. |
| `fireProtectionDehydrationModifier` | Boolean | `true` | Reduce heat-based depletion based on equipped Fire Protection armor enchantments. |
| `environmentModifierHarshness` | Double | `0.5` | Strength with which cool or humid biomes reduce dehydration. |

### `[purity]`
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `defaultPurity` | Integer | `2` | Fallback purity for water items lacking a tag (0=Dirty, 1=Slightly Dirty, 2=Acceptable, 3=Purified). |
| `quenchWhenDebuffed` | Boolean | `true` | Grant drink hydration even if dirty water applied a debuff. |
| `dirtyNauseaChance` | Double | `1.0` | Chance of Nausea+Hunger+Thirsty after drinking Dirty water. |
| `dirtyPoisonChance` | Double | `0.3` | Chance of Poison after drinking Dirty water. |
| `slightlyDirtyNauseaChance` | Double | `0.5` | Chance of Nausea+Hunger+Thirsty from Slightly Dirty water. |
| `slightlyDirtyPoisonChance` | Double | `0.1` | Chance of Poison from Slightly Dirty water. |
| `acceptableNauseaChance` | Double | `0.05` | Chance of Nausea+Hunger+Thirsty from Acceptable water. |
| `acceptablePoisonChance` | Double | `0.0` | Chance of Poison from Acceptable water. |
| `purifiedNauseaChance` | Double | `0.0` | Chance of Nausea+Hunger+Thirsty from Purified water. |
| `purifiedPoisonChance` | Double | `0.0` | Chance of Poison from Purified water. |

### `[world]`
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `mountainsY` | Integer | `100` | Y-level above which harvested water gains +1 purity (mountain springs). |
| `cavesY` | Integer | `48` | Y-level below which harvested water gains +1 purity (cave springs). |
| `runningWaterPurificationAmount` | Integer | `1` | Purity levels added to flowing non-source water. |

### `[handDrinking]`
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `canDrinkByHand` | Boolean | `false` | Enable Shift+Right-Click water harvesting with bare hands. |
| `handDrinkingThirst` | Integer | `3` | Thirst points restored per hand drink. |
| `handDrinkingQuenched` | Integer | `2` | Quenched points restored per hand drink. |
| `drinkBothHandsNeeded` | Boolean | `false` | Require both main hand and off hand to be empty to drink. |

---

## 2. `items.toml` / `items.json`

### `[items]`
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `waterBottleStackSize` | Integer | `64` | Maximum stack size for water bottles (1-64). |
| `drinks` | List of Lists | *(Defaults)* | Items that restore thirst when consumed. Format: `[["item_id", thirst, quenched]]`. |
| `foods` | List of Lists | *(Defaults)* | Foods that restore thirst in addition to hunger. Format: `[["item_id", thirst, quenched]]`. |
| `itemsBlacklist` | List of Strings | `[]` | Items or `#tags` barred from restoring thirst. |

### `[filter]` (Filter Frame - Requires Create)
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `filterBaseSpeed` | Integer | `1` | Base throughput speed of the Filter Frame. |
| `dirtyWaterDecayMultiplier` | Double | `4.0` | Core wear multiplier when filtering Dirty water. |
| `slightlyDirtyWaterDecayMultiplier` | Double | `2.0` | Core wear multiplier when filtering Slightly Dirty water. |
| `acceptableWaterDecayMultiplier` | Double | `1.0` | Core wear multiplier when filtering Acceptable water. |
| `fabricFilterDurability` | Integer | `10000` | Total mB durability of a Fabric Filter Core. |
| `fabricFilterMaxPurity` | Integer | `1` | Maximum purity achievable with a Fabric Core (1 = Slightly Dirty). |
| `sandFilterDurability` | Integer | `50000` | Total mB durability of a Sand Filter Core. |
| `sandFilterMaxPurity` | Integer | `2` | Maximum purity achievable with a Sand Core (2 = Acceptable). |
| `carbonFilterDurability` | Integer | `250000` | Total mB durability of a Carbon Filter Core. |
| `carbonFilterMaxPurity` | Integer | `3` | Maximum purity achievable with a Carbon Core (3 = Purified). |

### `[boiler]` (Water Boiler - Forge & NeoForge)
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `waterBoilerCapacity` | Integer | `2000` | Internal fluid tank capacity in mB for input and output tanks. |
| `waterBoilerBoilTime` | Integer | `200` | Cooking time in ticks to process a water batch (200 = 10s). |
| `waterBoilerEnergyConsumption` | Integer | `32` | Energy consumption rate in FE/t when heated electrically. |

---

## 3. `compat.toml` / `compat.json`

### `[compatibility]`
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `appleSkinThirstTooltip` | Boolean | `true` | Display YAT thirst/quenched values on item tooltips with AppleSkin. |
| `appleSkinThirstHudPreview` | Boolean | `true` | Preview hydration restoration on the HUD droplet bar with AppleSkin. |
| `toughAsNailsMode` | Enum | `"AUTO_DISABLE_YAT"` | Tough As Nails mode: `OFF`, `AUTO_DISABLE_YAT`, `ITEMS_ONLY`, `FORCE_YAT`. |
| `coldSweatDehydrationModifier` | Boolean | `true` | Use Cold Sweat body temperature for heat dehydration scaling. |
| `coldSweatReplacesEnvironmentModifiers` | Boolean | `true` | Let Cold Sweat body temperature replace biome/Nether environment modifiers. |
| `coldSweatHotBodyTemperature` | Double | `50.0` | Body temperature threshold where extra dehydration begins. |
| `coldSweatBurningBodyTemperature` | Double | `100.0` | Body temperature threshold where dehydration multiplier hits maximum. |
| `coldSweatMaxDehydrationModifier` | Double | `1.75` | Maximum dehydration multiplier at or above burning temperature. |
| `supernaturalVampireSuspendsThirst` | Boolean | `true` | Suspend thirst and hide HUD for Supernatural vampires. |
| `vampirismVampireSuspendsThirst` | Boolean | `true` | Suspend thirst and hide HUD for Vampirism vampires. |
| `environmentzDehydrationModifier` | Boolean | `true` | Scale dehydration with EnvironmentZ body temperature (Fabric). |
| `environmentzReplacesEnvironmentModifiers` | Boolean | `true` | Replace biome/Nether climate scaling with EnvironmentZ body temperature (Fabric). |
| `environmentzTemperatureTiers` | List | `[]` | Configurable temperature thresholds and multipliers (e.g. `[{"threshold": 20, "modifier": 1.0}]`). |
| `environmentzShowTemperatureText` | Boolean | `true` | Show temperature text overlay alongside EnvironmentZ thermometer icon (Fabric). |
| `environmentzTemperatureTextType` | String | `"PLAYER"` | Display mode: `"PLAYER"` (body temp) or `"THERMOMETER"` (ambient temp). |
| `environmentzTemperatureTextUnit` | String | `""` | Temperature unit suffix (e.g. `"°C"`). |
| `environmentzTemperatureTextXOffset` | Integer | `0` | Horizontal pixel offset for temperature text. |
| `environmentzTemperatureTextYOffset` | Integer | `0` | Vertical pixel offset for temperature text. |
| `environmentzTemperatureTextColor` | Integer | `16777215` | Hex RGB color integer for temperature text (default: `0xFFFFFF`). |

---

## 4. `client.toml` / `client.json`

### `[hud]`
| Key | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `hudXOffset` | Integer | `0` | Horizontal pixel offset for the thirst droplets HUD bar (positive = right). |
| `hudYOffset` | Integer | `0` | Vertical pixel offset for the thirst droplets HUD bar (positive = down). |
