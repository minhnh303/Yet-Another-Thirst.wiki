# Commands

Yet-Another-Thirst provides administrative commands for inspecting, modifying, and toggling player thirst states.

All commands require **Operator Permission Level 2** (OP).

---

## 1. Query Thirst

```bash
/thirst query <player>
```

- **Description**: Displays the current thirst and quenched saturation values for the target player.
- **EnvironmentZ Support**: When EnvironmentZ is present, this command additionally prints the player's core body temperature, ambient thermometer reading, and active temperature-based dehydration multiplier.

---

## 2. Set Thirst

```bash
/thirst set <player> <thirst> <quenched>
```

- **Arguments**:
  - `<player>`: Target player selector.
  - `<thirst>`: Integer between `0` and `20` (where `20` = 10 full droplets).
  - `<quenched>`: Integer between `0` and `20` (where `20` = 10 full droplets).
- **Description**: Sets the player's thirst and quenched levels directly and synchronizes the client HUD immediately.

---

## 3. Enable or Disable Thirst

```bash
/thirst enable <players> <true|false>
```

- **Arguments**:
  - `<players>`: Target player selector or player name(s).
  - `<enabled>`: `true` to enable thirst, `false` to disable thirst.
- **Description**: Enables or disables the thirst system for the selected player(s). When disabled, thirst does not deplete, dehydration damage is bypassed, and the droplet HUD is hidden.
- **Persistence**: Player disabled status persists across player death and respawn.

