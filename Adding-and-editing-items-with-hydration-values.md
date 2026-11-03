# Adding and Editing Items with Hydration Values

You can customize hydration values directly inside `config/yet_another_thirst/items.toml` (or `items.json` on Fabric) under the `[items]` section.

All custom item and tag assignments are maintained in this single configuration file.

## Configuration Fields

### 1. `drinks`
A list of items that restore hydration when consumed.
Format: `[["item-id", thirst, quenched], ["#item-tag", thirst, quenched]]`
- **Example**: `["minecraft:potion", 6, 8]` (restores 3 droplets of thirst, and 4 droplets of quenched buffer).

### 2. `foods`
A list of items that restore hydration when eaten. These foods restore both hunger (handled by the item's vanilla food properties) and thirst.
Format: `[["item-id", thirst, quenched], ["#item-tag", thirst, quenched]]`
- **Example**: `["minecraft:apple", 2, 3]` (restores 1 droplet of thirst, and 1.5 droplets of quenched buffer, in addition to hunger).

### 3. `itemsBlacklist`
A list of item IDs or tags that are explicitly excluded from restoring thirst, even if caught by default lists or tags.
Format: `["item-id", "#item-tag"]`
- **Example**: `["minecraft:suspicious_stew", "#c:poisonous_foods"]`

---

## Formatting Rules

- **Item IDs**: Must include the namespace prefix (e.g. `"minecraft:melon_slice"` or `"farmersdelight:melon_popsicle"`).
- **Item Tags**: Prefix with `#` to apply thirst values to all items in that tag group (e.g. `"#c:juices"` or `"#minecraft:fishes"`).
- **Thirst**: Integer from `0` to `20`, where `2` points equals `1` droplet.
- **Quenched**: Integer from `0` to `20`, where `2` points equals `1` droplet of protection.

---

## Dynamic Runtime Reload
Drink and food configuration values are reloaded dynamically at server start, world join, or tag update events without requiring a full Minecraft restart.
