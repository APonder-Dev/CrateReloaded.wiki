# Installation

## 1. Download the jar

From 2.4.1 there is **one jar for every version**: `CrateReloaded-2.4.1.jar`. It runs on Paper and Spigot from
Minecraft 1.8.8 to 26.3, on whatever Java the server already uses (8 or newer). If you used a 2.4.0 jar ending in
`-mc26`, `-mc121` or `-mc120`, replace it with this one.

Minecraft older than 1.8.8 is not supported: the plugin logs why and disables itself. Servers newer than 26.3 start
with a warning that the version is untested.

On Minecraft 1.8 there is no particle API, so particle effects are skipped (logged once at startup); crate sounds
and the other particle-free effects still play.

Download it from [Releases](https://github.com/APonder-Dev/CrateReloaded/releases), or build it yourself
([[Building from Source]]).

## 2. Install

1. Stop the server.
2. Remove any older `CrateReloaded*.jar` from `plugins/` (including a 2.4.0 `-mc26`, `-mc121` or `-mc120` jar).
3. Copy the new jar into `plugins/`.
4. Start the server. On first start `plugins/CrateReloaded/` is created with `config.yml`, `crates/crate.yml` and
   `messages/`.

## 3. Optional plugins

CrateReloaded works on its own. These add features when installed:

| Plugin | Adds |
|---|---|
| [DecentHolograms](https://www.spigotmc.org/resources/96927/), [HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays) (2.x or 3.x), [FancyHolograms](https://modrinth.com/plugin/fancyholograms) or CMI | Holograms above crate blocks (`holographic:` in the crate). FancyHolograms needs a server on Java 21+ (2.12 needs Java 25) and its holograms are text-only, so item lines show the item's name. |
| Vault plus an economy plugin | `/cr buy` and the `buy:` section of a crate; `{money}` |
| PlaceholderAPI | PlaceholderAPI placeholders in messages |
| Citizens | [[NPC Crates]]: click an NPC to open or preview its crates (built in, no add-on needed) |

Set `hologram-plugin` in `config.yml` to the one you use ([[Configuration]]). If it names a plugin that isn't
installed, the first installed one of DecentHolograms, HolographicDisplays, FancyHolograms and CMI is used and a
warning is logged.

## 4. First crate

See the Quick start on [[Home]], then [[Crates]].
