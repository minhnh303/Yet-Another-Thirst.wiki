# Water Purity

Not all water is safe to drink. Yet-Another-Thirst features a water purity system, requiring players to filter or boil water before consumption.

## Purity Levels

Water-filled containers carry a `Purity` integer NBT tag ranging from `0` to `3`:

| Level | Name | Tooltip Color | Nausea + Hunger + Thirsty Chance | Poison Chance |
| :---: | :--- | :---: | :---: | :---: |
| **0** | Dirty | Brown | `100%` | `30%` |
| **1** | Slightly Dirty | Gray-Brown | `50%` | `10%` |
| **2** | Acceptable | Blue-Gray | `5%` | `0%` |
| **3** | Purified | Bright Blue | `0%` | `0%` |

*Note: All probability values are configurable in `config/yet_another_thirst/common.toml` (or `common.json` on Fabric). The Nausea + Hunger + Thirsty debuff applies Minecraft's Nausea and Hunger, alongside the mod's custom **Thirsty** status effect which accelerates thirst exhaustion.*

---

## Harvesting Water Purity

When filling a water container from a water block in the world, the purity level is calculated dynamically:

- **Source Blocks**: Standard surface water source blocks default to **Dirty** (`0`).
- **Running Water**: Flowing water receives a purity boost (default: `+1` level, configurable via `runningWaterPurificationAmount`).
- **Altitude Spring Water**:
  - **Mountain Springs**: Water harvested at or above Y-level `100` receives a `+1` purity boost (configurable via `mountainsY`).
  - **Cave Springs**: Water harvested at or below Y-level `48` receives a `+1` purity boost (configurable via `cavesY`).
- **Cauldrons**:
  - Cauldrons store a block-state purity property (`BLOCK_PURITY`).
  - **Worst-Case Mixing**: Mixing water of different purities adopts the **worst-case (minimum)** purity. Adding lower-quality water into a cleaner cauldron pulls the entire cauldron down to the lower purity level.
  - Dispenses water matching the cauldron's internal purity level.
  - Cauldron water can be used to wash clogged Fabric filter cores.

---

## Supported Containers

- **Glass Bottle & Water Potion**: Default drink restoring `6` thirst and `8` quenched buffer.
- **Terracotta Water Bowl**: Restores `5` thirst and `7` quenched buffer; can be boiled in furnaces or campfires.
- **Wooden Water Bowl**: Restores `5` thirst and `7` quenched buffer; cannot be boiled.
- **Water Bucket**: Preserves purity tag across world interactions, crafting, and dispenser events without water block duplication.

---

## Mod Integrations

### Jade Compatibility
- **In-World Tooltips**: Looking at water blocks or water-filled cauldrons displays the exact purity tier.
- **Fluid Handlers & Tanks**: Prepends water purity (e.g., "Purified Water", "Acceptable Water") to fluid tooltips in any modded tank or pipeline.
- **Item Frames**: Inspecting water containers inside item frames displays item purity.

### Create Integration
- Open-Ended Pipes and Mechanical Pumps preserve position-based purity when drawing fluids.
- Spouts and Item Drains preserve container purity during filling and emptying operations.
- Engineer's Goggles overlay displays water purity inside Create Fluid Tanks.
- Create Hose Pulley water transfers preserve incoming fluid purity.

### Immersive Engineering
- Fluid harvested by Immersive Engineering fluid pumps preserves position-based purity tags.

### Dispensers
- Dispenser behaviors for glass bottles and water buckets are purity-aware, tagging collected water with the source block's purity level.
