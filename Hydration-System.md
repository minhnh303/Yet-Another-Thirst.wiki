# Hydration System

Yet-Another-Thirst adds a realistic hydration mechanic alongside Minecraft's hunger system.

## Core Stats

| Stat | Range | Description | Default |
| :--- | :---: | :--- | :---: |
| **Thirst** | `0` to `20` | Restored by drinking water and eating juicy foods. Displayed as droplets above the armor/hunger bar. | `20` |
| **Quenched** | `0` to `20` | Overflow hydration buffer that protects your main thirst bar from depletion. | `5` |
| **Exhaustion** | `0.0` to `4.0` | Accumulated from actions (sprinting, jumping, mining) and hunger exhaustion. | `0.0` |

---

## Exhaustion & Depletion Mechanics

- **Hunger Exhaustion Feed**: Vanilla hunger exhaustion increments thirst exhaustion proportionally based on `thirstDepletionModifier` (default: `1.2x`).
- **Quenched Buffer**: When exhaustion triggers depletion, quenched buffer points are consumed before the main thirst bar drops.
- **Dehydration Damage**:
  - Triggers when thirst reaches `0`. Deals periodic damage (default: `1.0` damage every `40` ticks).
  - Uses the custom damage type `yet_another_thirst:dehydrate` with distinct death messages (and `no_knockback` in Minecraft 1.21).
  - **Difficulty Limits**: On Easy difficulty, damage stops once health reaches `10.0` (5 hearts). On Normal and Hard difficulties, dehydration can kill.
- **Sprint Prevention**: Sprinting is blocked when thirst drops to or below `sprintThreshold` (default: `6` or 3 droplets).
- **Health Regeneration Suspension**: Natural health regeneration from a full food bar is halted whenever the player's thirst bar is not completely full (`dehydrationHaltsHealthRegen`).
- **State Persistence**: A player's thirst capability state (e.g. disabled via `/thirst enable false`) persists across death and respawn.

---

## Environmental & Effect Modifiers

- **Ultra-warm Dimensions**: Thirst depletion is multiplied in dimensions designated as ultra-warm (default: `3.0x` in the Nether).
- **Biome Climate**: Hot and arid biomes increase depletion, while humid or cold biomes decrease it (`biomeDehydrationModifier` and `environmentModifierHarshness`).
- **Fire Resistance**: Active Fire Resistance completely halts or reduces heat-induced dehydration (`fireResistanceDehydrationModifier`, default: `0.0x`).
- **Fire Protection Enchantment**: Each armor level of Fire Protection reduces heat-based dehydration acceleration (`fireProtectionDehydrationModifier`).
- **Nausea**: Nausea debuffs accelerate dehydration exhaustion (`depletesWhenNausea`).

---

## Dynamic Effect Configuration

Yet-Another-Thirst supports configuring lists of potion effects in `common.toml` (or `common.json` on Fabric) to alter thirst mechanics:

### 1. Suspend Thirst (`suspendThirstEffects`)
Freezes the thirst level, renders the player immune to dehydration damage, and prevents sprint lockout.
- *Default*: `["tombstone:ghostly_shape"]`
- *Format*: `'effect_id'` or `'effect_id operator amplifier'` (e.g., `'minecraft:speed >= 1'`, `'minecraft:invisibility'`)

### 2. Pause Depletion (`pauseDepletionEffects`)
Pauses exhaustion-based thirst depletion. The player can still drink, receive regeneration, and take dehydration damage if already at `0`.
- *Default*:
  - `farmersdelight:nourishment`
  - `bakery:stuffed`
  - `farm_and_charm:satiation`
  - `farm_and_charm:sustenance`
  - `farm_and_charm:feast`

### 3. Regenerate Thirst (`regenThirstEffects`)
Periodically restores thirst points over time.
- *Default*:
  - `farmersdelight:nourishment`
  - `farm_and_charm:sustenance`
- *Timing*: Restores `regenThirstAmount` (default: `1`) every `regenThirstInterval` ticks (default: `40`).

---

## Custom Status Effects

| Effect | Item ID | Type | Description |
| :--- | :--- | :---: | :--- |
| **Hydration** | `yet_another_thirst:hydration` | Beneficial | Restores thirst and quenched points every tick scaled by effect amplifier: `hydrationEffectThirstPerTick * (amplifier + 1)` and `hydrationEffectQuenchedPerTick * (amplifier + 1)`. |
| **Thirsty** | `yet_another_thirst:thirsty` | Harmful | Adds thirst exhaustion every tick scaled by effect amplifier: `thirstyEffectExhaustionPerTick * (amplifier + 1)`. Applied when drinking dirty water. |

---

## Vampire Immunity

When playing with **Vampirism** or **Supernatural**:
- Vampire players automatically have their thirst mechanics suspended.
- Thirst ticking is stopped, dehydration damage is bypassed, and the thirst HUD is hidden.
- Configurable via `vampirismVampireSuspendsThirst` and `supernaturalVampireSuspendsThirst` in `compat.toml` / `compat.json`.
