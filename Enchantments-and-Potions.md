# Enchantments and Potions

Names CrateReloaded accepts in [[Item Format]] strings. Besides these aliases, the server's own names also work:
`sharpness:5`, `minecraft:` keys and pre-1.20.5 Bukkit names such as `damage_all`. Names are case-insensitive.

## Enchantments

Write as `<name>:<level>`, e.g. `diamond_sword 1 sharpness:5 unbreaking:3`.

| Alias | Enchantment (`minecraft:` key) |
|---|---|
| `environmental_protection` | `protection` |
| `protection` | `protection` |
| `fire_protection` | `fire_protection` |
| `fall_protection` | `feather_falling` |
| `explosion_protection` | `blast_protection` |
| `projectile_protection` | `projectile_protection` |
| `oxygen` | `respiration` |
| `water_worker` | `aqua_affinity` |
| `thorns` | `thorns` |
| `depth_strider` | `depth_strider` |
| `frost_walker` | `frost_walker` |
| `binding_curse` | `binding_curse` |
| `sharpness` | `sharpness` |
| `smite` | `smite` |
| `bane_of_arthropods` | `bane_of_arthropods` |
| `fire_aspect` | `fire_aspect` |
| `looting` | `looting` |
| `sweeping_edge` | `sweeping_edge` (`sweeping` before 1.20.5) |
| `efficiency` | `efficiency` |
| `silk_touch` | `silk_touch` |
| `unbreaking` | `unbreaking` |
| `fortune` | `fortune` |
| `power` | `power` |
| `punch` | `punch` |
| `flame` | `flame` |
| `infinity` | `infinity` |
| `luck` | `luck_of_the_sea` |
| `lure` | `lure` |
| `mending` | `mending` |
| `vanishing_curse` | `vanishing_curse` |
| `channeling` | `channeling` |
| `impaling` | `impaling` |
| `multishot` | `multishot` |
| `piercing` | `piercing` |
| `quick_charge` | `quick_charge` |
| `durability` | `unbreaking` |
| `dig_speed` | `efficiency` |
| `damage_all` | `sharpness` |
| `damage_undead` | `smite` |
| `damage_arthropods` | `bane_of_arthropods` |
| `loot_bonus_blocks` | `fortune` |
| `loot_bonus_mobs` | `looting` |
| `arrow_damage` | `power` |
| `arrow_knockback` | `punch` |
| `arrow_fire` | `flame` |
| `arrow_infinite` | `infinity` |
| `protection_environmental` | `protection` |
| `protection_fire` | `fire_protection` |
| `protection_fall` | `feather_falling` |
| `protection_explosions` | `blast_protection` |
| `protection_projectile` | `projectile_protection` |

Aliases for enchantments that a server version doesn't have yet are skipped silently.

## Potion effects

For `effect:` on potions and tipped arrows, with `power:` (level) and `duration:` (seconds).

| Alias | Effect (`minecraft:` key) |
|---|---|
| `absorption` | `absorption` |
| `blindness` | `blindness` |
| `confusion` | `nausea` |
| `nausea` | `nausea` |
| `resistance` | `resistance` |
| `haste` | `haste` |
| `fire_resistance` | `fire_resistance` |
| `harm` | `instant_damage` |
| `instant_damage` | `instant_damage` |
| `heal` | `instant_health` |
| `instant_health` | `instant_health` |
| `health_boost` | `health_boost` |
| `hunger` | `hunger` |
| `strength` | `strength` |
| `invisibility` | `invisibility` |
| `jump` | `jump_boost` |
| `jump_boost` | `jump_boost` |
| `levitation` | `levitation` |
| `luck` | `luck` |
| `unluck` | `unluck` |
| `night_vision` | `night_vision` |
| `poison` | `poison` |
| `regeneration` | `regeneration` |
| `saturation` | `saturation` |
| `slowness` | `slowness` |
| `fatigue` | `mining_fatigue` |
| `mining_fatigue` | `mining_fatigue` |
| `slow_falling` | `slow_falling` |
| `conduit_power` | `conduit_power` |
| `dolphins_grace` | `dolphins_grace` |
| `speed` | `speed` |
| `water_breath` | `water_breathing` |
| `weakness` | `weakness` |
| `wither` | `wither` |
| `damage_resistance` | `resistance` |
| `fast_digging` | `haste` |
| `increase_damage` | `strength` |
| `slow` | `slowness` |
| `slow_digging` | `mining_fatigue` |

## Base potion types

For `type:` on potions (a base potion without custom effects), e.g. `potion 1 type:SWIFTNESS`.
Use the server's `PotionType` names. These older names are translated automatically:

| Old name | Current name |
|---|---|
| `SPEED` | `SWIFTNESS` |
| `JUMP` | `LEAPING` |
| `INSTANT_HEAL` | `HEALING` |
| `INSTANT_DAMAGE` | `HARMING` |
| `REGEN` | `REGENERATION` |
| `UNCRAFTABLE` | `WATER` |

Long and strong variants are `LONG_<TYPE>` and `STRONG_<TYPE>` (1.20.5+), e.g. `STRONG_SWIFTNESS`.
