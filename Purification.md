# Purification & Machines

Yet-Another-Thirst offers multiple ways to purify water, from early-game manual boiling to automated machine filtration.

## Manual Boiling (Furnace & Campfire)

Cooking or smelting a filled water container upgrades its purity by **`+1`** level per cooking cycle:

| Input Purity | Process | Output Purity |
| :---: | :---: | :---: |
| **`0`** (Dirty) | Furnace / Campfire | **`1`** (Slightly Dirty) |
| **`1`** (Slightly Dirty) | Furnace / Campfire | **`2`** (Acceptable) |
| **`2`** (Acceptable) | Furnace / Campfire | **`3`** (Purified) |

### Supported Containers
- **Water Bottle** (`minecraft:potion` with water)
- **Terracotta Water Bowl** (`yet_another_thirst:terracotta_water_bowl`)
- **Water Bucket** (`minecraft:water_bucket`)

### Custom Bowls
- **Clay Bowl**: Crafted using 3 Clay Balls in a V-shape.
- **Terracotta Bowl**: Smelt a Clay Bowl in a furnace or campfire.
- **Terracotta Water Bowl**: Fill a Terracotta Bowl from any water source block or filled cauldron.
- **Wooden Water Bowl**: Fill a vanilla Wooden Bowl from water. *Note: Wooden bowls cannot be boiled in a furnace or campfire.*

---

## Water Boiler (Forge & NeoForge)

The **Water Boiler** (`yet_another_thirst:water_boiler`) is a 2-block tall multiblock machine designed for batch water purification. It accepts water of any purity level and boils it directly into **Purified (`3`)** water.

### Specifications
- **Tank Capacity**: 2,000 mB input tank, 2,000 mB output tank (configurable via `waterBoilerCapacity`).
- **Boil Time**: 200 ticks (10 seconds) per cycle (configurable via `waterBoilerBoilTime`).
- **Energy Consumption**: 32 FE/t when powered by Forge Energy (configurable via `waterBoilerEnergyConsumption`).
- **Rendering**: Dynamic in-world fluid level rendering through the glass viewport.

### Heating Options
1. **Solid Fuel**: Standard furnace fuels (coal, charcoal, blaze rods, wood) placed in the fuel slot.
2. **Forge Energy (FE / RF)**: Connect energy cables to power the heating coil electrically.
3. **Immersive Engineering External Heater**: Place an IE External Heater adjacent to the boiler to heat it automatically.

### Automation & IO
- **Top Face**: Accepts input water containers (buckets, bottles, bowls).
- **Bottom Face**: Extracts empty or filled output containers.
- **Side Faces**: Accepts solid fuel.
- **Fluid Pipes**: Direct fluid pipe connections for input and output tanks.

---

## Modular Filter Frame (Requires Create)

The **Filter Frame** (`yet_another_thirst:filter_frame`) is an in-line fluid filtration block that purifies piped water without heat. Water pumped through the frame is purified up to the maximum rating of the installed filter core.

### Filter Core Tiers

| Core Tier | Item ID | Max Purity Output | Base Durability | Wear Multiplier (Dirty / Slightly Dirty / Acceptable) |
| :--- | :--- | :---: | :---: | :---: |
| **Fabric** | `yet_another_thirst:fabric_filter_core` | **`1`** (Slightly Dirty) | 10,000 mB | 4.0x / 2.0x / 1.0x |
| **Sand** | `yet_another_thirst:sand_filter_core` | **`2`** (Acceptable) | 50,000 mB | 4.0x / 2.0x / 1.0x |
| **Carbon** | `yet_another_thirst:carbon_filter_core` | **`3`** (Purified) | 250,000 mB | 4.0x / 2.0x / 1.0x |

### Core Durability & Clogging
As water flows through the Filter Frame, core durability depletes based on the input water's contamination level. Once durability reaches `0`, the core becomes **Clogged** and blocks further fluid flow until cleaned or replaced.

### Cleaning & Recycling Clogged Cores

| Clogged Core | Cleaning Method | Result |
| :--- | :--- | :--- |
| **Clogged Fabric Filter** | Right-click a water cauldron, shapeless craft with a water bucket, or wash via Create fan splashing | Clean Fabric Filter Core |
| **Clogged Sand Filter** | Bulk wash using Create fan splashing | Clean Sand Filter Core |
| **Clogged Carbon Filter** | Smelt in a furnace or cook on a campfire | Clean Carbon Filter Core |

### Create Integration
- **Wrench Support**: Use a Create Wrench (`IWrenchable`) on the Filter Frame to reverse input and output port directions.
- **Engineer's Goggles**: Looking at a Filter Frame wearing Engineer's Goggles displays stored fluid levels, purity, and remaining filter core durability.
- **Create Fluid Tanks**: Engineer's Goggles display the water purity tag of water stored in Create Fluid Tanks.
- **Fluid Pipes & Pumps**: Mechanical pumps and Open-Ended Pipes preserve water block purity when drawing water from the world.
- **Spouts**: Spouts preserve purity when filling bottles, bowls, or buckets.
