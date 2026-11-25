# Item Format

Items are written as one string, used in a crate's `item:`, inside `item:(…)` and `display:(…)` rewards, and in
`config.yml` buttons:

```
<material> <amount> [option:value] [option:value] ...
```

- Separate options with spaces. Inside names and lore, write spaces as `_`.
- Colour codes use `&` (`&a`, `&l`, …). Hex colours are written `{#rrggbb}`, e.g. `name:{#ff8800}Orange_Key`.
- Material names are Bukkit material names, case-insensitive (`diamond_sword`, `NETHER_STAR`).
- `/cr util item` prints the string for the item in your hand, which is the easiest way to get it right.

## Options

| Option | Example | Notes |
|---|---|---|
| `name` | `name:&6Golden_Key` | Display name |
| `lore` | `lore:&7Line_one\|&7Line_two` | `\|` starts a new line |
| `<enchantment>:<level>` | `sharpness:5 unbreaking:3` | Modern names (`sharpness`) or pre-1.20.5 names (`damage_all`) |
| `glow` | `glow:true` | Enchantment glint without visible enchantments |
| `hide` | `hide:true` | Hides every tooltip section the server supports. `hide:false` changes nothing. |
| `flag` | `flag:HIDE_ENCHANTS` | A single item flag. Unknown flags are skipped. `HIDE_POTION_EFFECTS` is called `HIDE_ADDITIONAL_TOOLTIP` on 1.20.5+. |
| `unbreakable` | `unbreakable:true` | |
| `durability` | `durability:100` | Damage value |
| `custommodeldata` | `custommodeldata:1001` | Resource-pack model |
| `color` | `color:255,0,0` | Leather armour dye (R,G,B) |
| `skull` | `skull:eyJ0ZXh0dXJlcyI6...` | Player-head texture (base64). `player:<name>` is deprecated. |
| `{…}` | `{CustomModelData:5}` | Raw item NBT/components as one token without spaces, applied by the server |

### Potions and tipped arrows

| Option | Example | Notes |
|---|---|---|
| `type` | `type:SWIFTNESS` | Base potion. Old names (`SPEED`, `JUMP`, `INSTANT_HEAL`, `INSTANT_DAMAGE`, `REGEN`) are translated. |
| `effect` | `effect:haste` | Custom effect, by modern or old name (`fast_digging`, `damage_resistance`, …) |
| `power` | `power:2` | Effect level (1 = level I) |
| `duration` | `duration:60` | Seconds |
| `splash` | `splash:true` | |

Repeat `effect` / `power` / `duration` for several effects.

## Examples

```
diamond_sword 1 name:&bFrost_Blade lore:&7Cold_to_the_touch sharpness:3 unbreakable:true
potion 1 name:&dSpeed effect:speed power:2 duration:180
potion 1 type:STRONG_SWIFTNESS
player_head 1 name:&aMystery_Head skull:<base64>
leather_chestplate 1 color:0,0,0 hide:true
diamond_sword 1 {sword_enchant}          # custom variable from config.yml, see Variables
```

## Notes

- Item NBT that version 2.3.8 appended to saved claims (`… hide:true {Enchantments:[…]}`) is ignored when read.
  The plain options before it already describe the item.
- A crate's `item:` is how the plugin recognises keys and crate items. With `crate.compare: 0` (default) items
  are matched by material, name and lore. Level `1` also compares enchantments and flags.
