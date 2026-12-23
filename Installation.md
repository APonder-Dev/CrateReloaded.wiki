# Installation

## 1. Download the jar

There is **one jar for every version**: `CrateReloaded-2.4.3.jar`. It runs on Paper, Spigot and Folia from
Minecraft 1.8.8 to 26.3, on whatever Java the server already uses (8 or newer). If you used a 2.4.0 jar ending in
`-mc26`, `-mc121` or `-mc120`, replace it with this one.

Minecraft older than 1.8.8 is not supported: the plugin logs why and disables itself. Servers newer than 26.3 start
with a warning that the version is untested. Minecraft 26.4 and 26.4.1 already work with that warning, and the pre-release
[2.4.4-alpha.3](https://github.com/APonder-Dev/CrateReloaded/releases/tag/v2.4.4-alpha.3) supports them without the warning (see [[Compatibility]]).

On Minecraft 1.8 there is no particle API, so particle effects are skipped (logged once at startup); crate sounds
and the other particle-free effects still play.

On **Folia** (supported from 2.4.2) the plugin uses Folia's own schedulers; there is nothing to set. Crate particle
effects (EffectLib) are off there, with one log line. See [[Compatibility]].

MiniMessage text (`<gradient:red:gold>`, `<#ff8800>`) and animated hologram lines need Paper 1.18.2 or newer. On
Spigot and older Paper, use `&` colour codes.

Download it from [Releases](https://github.com/APonder-Dev/CrateReloaded/releases), or build it yourself
([[Building from Source]]).

## 2. Install

1. Stop the server.
2. Remove any older `CrateReloaded*.jar` from `plugins/` (including a 2.4.0 `-mc26`, `-mc121` or `-mc120` jar).
3. Copy the new jar into `plugins/`.
4. Start the server. On first start `plugins/CrateReloaded/` is created with `config.yml`, `crates/crate.yml` and
   `messages/`.

### Updating from 2.4.1 or 2.4.0

Replace the jar as above; nothing else is needed. Your `config.yml`, crate files, `location.yml` and claims are kept
and work as before.

- An existing `config.yml` is never overwritten, so the new 2.4.2 settings are not added to it. Each uses its
  default until you add it yourself: `claim.storage` ([[Claims]]), `message-cooldown`, `give-console-output`,
  `crate.lag-compensation` and `crate.hologram.animation-speed` ([[Configuration]]).
- New crate settings (`open-permission`, `open-cost`, `preview.lore`, `preview.buttons`, `preview.hide-unavailable`)
  are optional. A newly created `crate.yml` ends with a commented `ExampleKey` that shows all of them; see
  [[Crates]].
- New permissions: `cr.edit` and `cr.simulate` (ops by default) and `cr.toggle` (everyone by default). See
  [[Commands and Permissions]].

Updating from 2.3.x: see [[Upgrading to 2.4]].

## 3. Optional plugins

CrateReloaded works on its own. These add features when installed:

| Plugin | Adds |
|---|---|
| [DecentHolograms](https://www.spigotmc.org/resources/96927/), [HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays) (2.x or 3.x), [FancyHolograms](https://modrinth.com/plugin/fancyholograms) or CMI | Holograms above crate blocks (`holographic:` in the crate). FancyHolograms needs a server on Java 21+ (2.12 needs Java 25) and its holograms are text-only, so item lines show the item's name. |
| Vault plus an economy plugin | `/cr buy` and the `buy:` section of a crate; money in `open-cost`; `{money}` |
| PlaceholderAPI | PlaceholderAPI placeholders in messages, reward commands, reward items and preview items |
| Citizens | [[NPC Crates]]: click an NPC to open or preview its crates (built in, no add-on needed) |

Set `hologram-plugin` in `config.yml` to the one you use ([[Configuration]]). If it names a plugin that isn't
installed, the first installed one of DecentHolograms, HolographicDisplays, FancyHolograms and CMI is used and a
warning is logged. From 2.4.4-alpha.2, if none is installed, Minecraft 1.19.4 and newer use built-in holograms
(text displays, no plugin needed); set `hologram-plugin: none` to turn holograms off.

Claims are kept in YAML files by default. To keep them in SQLite (one `claims.db` file, nothing to install) or in a
MySQL database that several servers share, set `claim.storage` ([[Claims]]).

## 4. First crate

See the Quick start on [[Home]], then [[Crates]].
