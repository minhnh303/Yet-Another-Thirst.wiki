# Temperature

Yet-Another-Thirst dynamically adjusts your dehydration rate based on biome climate, dimensions, armor enchantments, and active temperature mods.

## Environmental Dehydration Factors

Under standard conditions without third-party temperature mods, dehydration scales based on the local environment:

- **Arid & Hot Biomes**: Higher biome temperature accelerates dehydration.
- **Cool & Humid Biomes**: Humid or cold climates reduce dehydration (governed by `environmentModifierHarshness`, default: `0.5`).
- **Ultra-warm Dimensions**: In dimensions designated as ultra-warm (such as the Nether), dehydration is multiplied by `netherThirstDepletionModifier` (default: `3.0x`).

---

## Heat Protection & Enchantments

- **Fire Resistance**: Active Fire Resistance completely halts or mitigates heat-induced dehydration (`fireResistanceDehydrationModifier`, default: `0.0x`).
- **Fire Protection Enchantment**: Each level of Fire Protection on equipped armor decreases heat acceleration (`fireProtectionDehydrationModifier`).

---

## Cold Sweat Integration

When **Cold Sweat** is loaded:

- **Model Replacement**: YAT replaces its default biome and Nether environment calculations with Cold Sweat's body temperature model (`coldSweatReplacesEnvironmentModifiers`).
- **Hot Body Temperature**: Accelerated dehydration starts when the player's body temperature rises above `coldSweatHotBodyTemperature` (default: `50.0`).
- **Burning Temperature**: Dehydration reaches the maximum multiplier at `coldSweatBurningBodyTemperature` (default: `100.0`).
- **Maximum Multiplier**: Scales up to `coldSweatMaxDehydrationModifier` (default: `1.75x`).

---

## EnvironmentZ Integration (Fabric)

When **EnvironmentZ** is loaded on Fabric:

- **Body Temperature Scaling**: Dehydration scales based on player body temperature using configurable threshold tiers (`environmentzTemperatureTiers`). The modifier used matches the highest threshold reached; values below the lowest tier use a neutral `1.0x` modifier.
- **Environment Override**: Setting `environmentzReplacesEnvironmentModifiers = true` enables EnvironmentZ body temperature to replace standard biome and Nether environment modifiers.
- **HUD Temperature Text**:
  - Automatically aligns with EnvironmentZ's thermometer HUD icon.
  - Can display either player body temperature (`PLAYER`) or ambient thermometer temperature (`THERMOMETER`) via `environmentzTemperatureTextType`.
  - Configurable unit string (e.g. `"°C"`), pixel offsets (`environmentzTemperatureTextXOffset`, `environmentzTemperatureTextYOffset`), and text color (`environmentzTemperatureTextColor`).
- **Admin Diagnostics**: Running `/thirst query <player>` in-game prints EnvironmentZ body temperature, thermometer reading, and the active dehydration modifier.
