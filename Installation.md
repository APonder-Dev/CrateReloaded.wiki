# Installation

## 1. Pick the jar for your server

CrateReloaded 2.4.0 is built as three jars from the same source. Install **exactly one**:

| Your server | Jar | Java the server must run |
|---|---|---|
| Minecraft 26.1 – 26.3 | `CrateReloaded-2.4.0-mc26.jar` | 25 |
| Minecraft 1.21 – 1.21.11 | `CrateReloaded-2.4.0-mc121.jar` | 21 |
| Minecraft 1.20.1 – 1.20.6 | `CrateReloaded-2.4.0-mc120.jar` | 17 (1.20.5+ servers need 21) |

Minecraft 1.19.4 and older are not supported.

If you pick the wrong jar, startup logs a clear error naming the jar you need, and the plugin disables itself:

```
This CrateReloaded jar is the mc120 build (Minecraft 1.20.1 - 1.20.6), but the server runs 1.21.11.
Install the mc121 build (CrateReloaded-<version>-mc121.jar). Disabling CrateReloaded.
```

To start anyway (not recommended), add `-Dcratereloaded.allowUnsupportedVersion=true` to the server's Java
arguments.

Download the jars from [Releases](https://github.com/APonder-Dev/CrateReloaded/releases), or build them yourself
([[Building from Source]]).

## 2. Install

1. Stop the server.
2. Remove any older `CrateReloaded*.jar` from `plugins/`.
3. Copy the new jar into `plugins/`.
4. Start the server. On first start `plugins/CrateReloaded/` is created with `config.yml`, `crates/crate.yml` and
   `messages/`.

## 3. Optional plugins

CrateReloaded works on its own. These add features when installed:

| Plugin | Adds |
|---|---|
| [DecentHolograms](https://www.spigotmc.org/resources/96927/), [FancyHolograms](https://modrinth.com/plugin/fancyholograms) or CMI | Holograms above crate blocks (`holographic:` in the crate). FancyHolograms works with the mc121 and mc26 jars. FancyHolograms 2.12 itself needs a server running Java 25 (on 1.21.x, start the server with Java 25). Its holograms are text-only, so item lines show the item's name. |
| Vault plus an economy plugin | `/cr buy` and the `buy:` section of a crate; `{money}` |
| PlaceholderAPI | PlaceholderAPI placeholders in messages |
| Citizens | [[NPC Crates]]: click an NPC to open or preview its crates (built in, no add-on needed) |

HolographicDisplays is **no longer supported**. If `config.yml` still says `hologram-plugin: 'HolographicDisplays'`,
the log shows `Invalid input provided: HOLOGRAPHICDISPLAYS` and holograms are off. Switch to
`DecentHolograms`, `FancyHolograms` or `CMI` ([[Configuration]]).

## 4. First crate

See the Quick start on [[Home]], then [[Crates]].
