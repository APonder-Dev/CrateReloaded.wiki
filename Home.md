# CrateReloaded Wiki

CrateReloaded is a crate plugin for Paper servers. Players open **key**, **mystery** or **supply** crates and
receive weighted rewards: items, commands or both. Openings can be animated (CSGO, Roulette, Rectangle, Heart…),
and rewards that can't be delivered right away go to a **claim** menu.

This wiki covers **CrateReloaded 2.4.0**, the multi-version modernization in
[APonder-Dev/CrateReloaded](https://github.com/APonder-Dev/CrateReloaded). Configuration written for 2.3.x keeps
working.

## Features

- **Crate types:** key crates bound to blocks, mystery crates opened from the hand, supply chests
- **Animations:** CSGO, CSGO_REVERSE, Roulette, Rectangle, Rectangle reverse, Heart, or instant
- **Rewards:** items, console commands and messages, weighted chances, `always:()` and `unique:()` rewards,
  permission rules
- **Claims:** rewards that can't be delivered right away are kept safely until collected with `/cr claim`
- **Previews and confirmation menus,** holograms (DecentHolograms, FancyHolograms or CMI), particles and sounds
- **Placeholders:** built-in variables, custom variables and PlaceholderAPI
- **Translations:** eight bundled languages, all messages editable
- **API** for other plugins
- **Multi-version:** Minecraft 1.20, 1.21 and 26.x

## Start here

| I want to… | Page |
|---|---|
| Install the plugin and pick the right jar | [[Installation]] |
| Try the bundled example crates | [[Getting Started]] |
| Upgrade from 2.3.x | [[Upgrading to 2.4]] |
| See every command and permission | [[Commands and Permissions]] |
| Create a crate | [[Crates]] |
| Define rewards | [[Rewards]] |
| Write item strings (`name:`, `lore:`, enchantments, potions, heads…) | [[Item Format]] |
| Use placeholders such as `{player}` or `{crate}` | [[Variables]] |
| Look up enchantment and potion names | [[Enchantments and Potions]] |
| Add particles and sounds | [[Effects]] and [[Effect Classes]] |
| Translate or edit messages | [[Translating]] |
| Open crates from NPCs | [[NPC Crates]] |
| Understand the claim system | [[Claims]] |
| Tune `config.yml` | [[Configuration]] |
| Check which Minecraft versions are tested | [[Compatibility]] |
| Fix a problem | [[FAQ and Troubleshooting]] |
| Build from source | [[Building from Source]] |
| Hook into CrateReloaded from another plugin | [[Developer API]] |

## Quick start

1. Install the jar for your server version ([[Installation]]) and start the server once.
2. Edit `plugins/CrateReloaded/crates/crate.yml`. The bundled file has a working example of every crate type and
   animation; see [[Getting Started]].
3. `/cr reload`
4. Key crates: look at a block and run `/cr set <crate>`. Then give a key with `/cr give to <player> <crate>`.

## Get help

- **Questions** about setup, config or permissions: ask in [Discussions Q&A](https://github.com/APonder-Dev/CrateReloaded/discussions/categories/q-a).
- **Bugs:** use the [bug report form](https://github.com/APonder-Dev/CrateReloaded/issues/new?template=bug_report.yml).
- **Ideas:** post them in [Discussions Ideas](https://github.com/APonder-Dev/CrateReloaded/discussions/categories/ideas), where others can upvote them.
- **Contributing:** answers, wiki fixes, translations and pull requests are all welcome.

## Support the project

CrateReloaded is free and open source. If it helps your server, you can support its development through
[GitHub Sponsors](https://github.com/sponsors/APonder-Dev) or [Buy Me a Coffee](https://buymeacoffee.com/aponder.dev).
