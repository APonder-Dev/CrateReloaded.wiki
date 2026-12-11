# CrateReloaded Wiki

CrateReloaded is a crate plugin for Paper, Spigot and Folia servers. Players open **key**, **mystery** or **supply** crates and
receive weighted rewards: items, commands or both. Openings can be animated (CSGO, Roulette, Rectangle, Heart…),
and rewards that can't be delivered right away go to a **claim** menu.

This wiki covers **CrateReloaded 2.4.3**, the multi-version modernization in
[APonder-Dev/CrateReloaded](https://github.com/APonder-Dev/CrateReloaded). Configuration written for 2.3.x and 2.4.x
keeps working.

## New in 2.4.3

- **Fixes:** crates with more than 54 rewards load again, with a paged preview, and `confirmation.enabled` opens
  the confirmation menu ([2.4.3 release](https://github.com/APonder-Dev/CrateReloaded/releases/tag/v2.4.3)).

## New in 2.4.2

- **Folia support:** the same jar runs on Folia ([Compatibility](https://github.com/APonder-Dev/CrateReloaded/wiki/Compatibility)).
- **In-game reward editor:** `/cr edit <crate>` to change chances, add and remove rewards ([In-game editor](https://github.com/APonder-Dev/CrateReloaded/wiki/Rewards#in-game-editor)).
- **Claims in SQLite or MySQL,** shared between servers with MySQL ([Storage](https://github.com/APonder-Dev/CrateReloaded/wiki/Claims#storage)).
- **Open requirements:** a permission to open a crate, or a cost in keys, experience or money ([Open requirements](https://github.com/APonder-Dev/CrateReloaded/wiki/Crates#open-requirements)).
- **MiniMessage** colours and gradients, animated holograms and PlaceholderAPI in rewards ([Variables](https://github.com/APonder-Dev/CrateReloaded/wiki/Variables#minimessage)).
- New commands `/cr simulate`, `/cr toggle` and `/cr unset`, preview lore and buttons, and more: see the
  [2.4.2 release](https://github.com/APonder-Dev/CrateReloaded/releases/tag/v2.4.2).

## Features

- **Crate types:** key crates bound to blocks, mystery crates opened from the hand, supply chests
- **Animations:** CSGO, CSGO_REVERSE, Roulette, Rectangle, Rectangle reverse, Heart, or instant
- **Rewards:** items, console commands and messages, weighted chances, `always:()` and `unique:()` rewards,
  permission rules, rewards only some players can win, an effect when a reward is won
- **In-game reward editor** for chances and rewards, saved back to the crate file
- **Open requirements:** a permission or a cost in keys, experience or money (Vault) to open a crate
- **Claims:** rewards that can't be delivered right away are kept safely until collected with `/cr claim`, in YAML,
  SQLite or MySQL
- **Previews and confirmation menus,** holograms (DecentHolograms, HolographicDisplays,
  FancyHolograms or CMI), particles and sounds
- **Text:** built-in variables, custom variables, PlaceholderAPI and MiniMessage (Paper 1.18.2+)
- **Translations:** eight bundled languages, all messages editable
- **NPC crates** with Citizens, built in
- **API** for other plugins, including custom reward tags
- **Multi-version:** one jar for Minecraft 1.8.8 to 26.x, Paper, Spigot and Folia ([[Compatibility]])

## Start here

| I want to… | Page |
|---|---|
| Install the plugin | [[Installation]] |
| See what crates look like in game | [[Screenshots]] |
| Try the bundled example crates | [[Getting Started]] |
| Upgrade from 2.3.x | [[Upgrading to 2.4]] |
| See every command and permission | [[Commands and Permissions]] |
| Create a crate | [[Crates]] |
| Define rewards | [[Rewards]] |
| Edit rewards in game | [[Rewards]] (In-game editor) |
| Make opening a crate cost something or need a permission | [[Crates]] (Open requirements) |
| Write item strings (`name:`, `lore:`, enchantments, potions, heads…) | [[Item Format]] |
| Use placeholders such as `{player}` or `{crate}` | [[Variables]] |
| Look up enchantment and potion names | [[Enchantments and Potions]] |
| Add particles and sounds | [[Effects]] and [[Effect Classes]] |
| Translate or edit messages | [[Translating]] |
| Open crates from NPCs | [[NPC Crates]] |
| Understand the claim system, or store claims in SQLite or MySQL | [[Claims]] |
| Tune `config.yml` | [[Configuration]] |
| Check which Minecraft versions are tested, or run on Folia | [[Compatibility]] |
| Fix a problem | [[FAQ and Troubleshooting]] |
| Build from source | [[Building from Source]] |
| Hook into CrateReloaded from another plugin | [[Developer API]] |

## Quick start

1. Put `CrateReloaded-2.4.3.jar` in your `plugins` folder ([[Installation]]) and start the server once.
2. Edit `plugins/CrateReloaded/crates/crate.yml`. The bundled file has a working example of every crate type and
   animation; see [[Getting Started]].
3. `/cr reload`
4. Key crates: look at a block and run `/cr set <crate>`. Then give a key with `/cr give to <player> <crate>`.

## Get help

- **Questions** about setup, config or permissions: ask in [Discussions Q&A](https://github.com/APonder-Dev/CrateReloaded/discussions/categories/q-a).
- **Bugs:** use the [bug report form](https://github.com/APonder-Dev/CrateReloaded/issues/new?template=bug_report.yml).
  If the plugin won't start, or clashes with a server version or another plugin, use the
  [compatibility report](https://github.com/APonder-Dev/CrateReloaded/issues/new?template=compatibility.yml).
  Fixed issues stay open until you confirm the fix works.
- **Ideas:** post them in [Discussions Ideas](https://github.com/APonder-Dev/CrateReloaded/discussions/categories/ideas), where others can upvote them.
- **Security problems** (such as a way to duplicate rewards): report them
  [privately](https://github.com/APonder-Dev/CrateReloaded/security/advisories/new), never in a public issue.
- **Contributing:** answers, wiki fixes, translations and pull requests are all welcome. See [[Contributing]].

## Support the project

CrateReloaded is free and open source. If it helps your server, you can support its development through
[GitHub Sponsors](https://github.com/sponsors/APonder-Dev).
