# CrateReloaded Wiki

CrateReloaded is a crate plugin for Paper servers. Players open **key**, **mystery** or **supply** crates and
receive weighted rewards: items, commands or both. Openings can be animated (CSGO, Roulette, Rectangle, Heart…),
and rewards that can't be delivered right away go to a **claim** menu.

This wiki covers **CrateReloaded 2.4.0**, the multi-version modernization in
[APonder-Dev/CrateReloaded](https://github.com/APonder-Dev/CrateReloaded). Configuration written for 2.3.x keeps
working.

## Start here

| I want to… | Page |
|---|---|
| Install the plugin and pick the right jar | [[Installation]] |
| Upgrade from 2.3.x | [[Upgrading to 2.4]] |
| See every command and permission | [[Commands and Permissions]] |
| Create a crate | [[Crates]] |
| Define rewards | [[Rewards]] |
| Write item strings (`name:`, `lore:`, enchantments, potions, heads…) | [[Item Format]] |
| Use placeholders such as `{player}` or `{crate}` | [[Variables]] |
| Add particles and sounds | [[Effects]] |
| Understand the claim system | [[Claims]] |
| Tune `config.yml` | [[Configuration]] |
| Check which Minecraft versions are tested | [[Compatibility]] |
| Fix a problem | [[FAQ and Troubleshooting]] |
| Build from source | [[Building from Source]] |
| Hook into CrateReloaded from another plugin | [[Developer API]] |

## Quick start

1. Install the jar for your server version ([[Installation]]) and start the server once.
2. Edit `plugins/CrateReloaded/crate.yml`. The bundled file has working examples of every crate type.
3. `/cr reload`
4. Key crates: look at a block and run `/cr set <crate>`. Then give a key with `/cr give to <player> <crate>`.
