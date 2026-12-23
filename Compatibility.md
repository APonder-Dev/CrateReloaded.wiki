# Compatibility

CrateReloaded 2.4.3 is one jar, `CrateReloaded-2.4.3.jar`, for Paper, Spigot and Folia from Minecraft 1.8.8 to 26.3, on Java 8 or newer.
2.4.3 only fixes crate loading and the confirmation menu, so the results of the earlier releases below still apply.

| Minecraft | Status |
|---|---|
| Paper 26.3 | Tested on a real server with the 2.4.3 jar: starts, loads all 14 test crates (one with 105 rewards), lists crates, reloads and stops cleanly |
| Folia 26.3, 1.21.11 | Tested on a real server with the 2.4.2 code: starts with crates bound to blocks in different regions, runs commands, simulations and reloads, and stops cleanly (details below) |
| Paper 26.3 | Load-tested with the 2.4.2 code (details below) |
| Paper 1.8.8, 1.12.2, 1.16.5, 1.20.4, 1.21.11, 26.3 | Tested on a real server with the 2.4.1 jar: starts, loads crates, binds a crate block, runs commands, reloads and stops cleanly |
| Spigot 1.8.8, 1.12.2, 1.16.5, 1.20.4, 1.21.11 | Same as above |
| Paper 1.20.4, 1.21.11, 26.1.2 | Also passed in-game tests on the 2.4.0 per-version jars (list below) |
| Other Paper and Spigot versions from 1.8.8 to 26.x | Not yet tested on a real server; API use checked in CI (below) |
| Other Folia versions | Not yet tested; the plugin detects Folia at startup, whatever the version |
| Paper 26.4 and 26.4.1 (alpha), Spigot 26.4 and 26.4.1 | Works, with the untested-version warning: the 2.4.2 jar starts on Paper 26.4 build 57 and Spigot 26.4, loads all crates, simulates and reloads. The pre-release [2.4.4-alpha.4](https://github.com/APonder-Dev/CrateReloaded/releases/tag/v2.4.4-alpha.4) supports 26.4 and 26.4.1 without the warning. Official support waits for a stable Paper 26.4 (see below) |
| Newer than 26.3 | Starts with a warning that the version is untested |
| Older than 1.8.8 | Unsupported: the plugin disables itself |

Hologram plugins tested with the 2.4.1 jar: HolographicDisplays 2.4.9 (1.8.8, 1.12.2), HolographicDisplays 3.0.5
(1.12.2, 1.16.5, 1.20.4) and DecentHolograms (1.8.8 - 26.3), including falling back to an installed one when the
configured plugin is missing. FancyHolograms (Java 21+ only) and CMI were not tested with that jar. 2.4.2 changed
how hologram lines are updated (animated lines, Folia scheduling); the hologram plugins have not been tested again
with the 2.4.2 jar.

**Built-in holograms** (from 2.4.4-alpha.2, Minecraft 1.19.4+): used when no supported hologram plugin is
installed. Tested on Paper 26.4 build 67 and 26.4.1 build 84, Spigot 26.4 build 4677 and 26.4.1 build 4680, and Folia 26.3 build 31: one text display per
crate with the crate's colours, moving `<rainbow>` and `<gradient>` colours (Paper and Folia), no duplicates after
`cr reload`, gone when the chunk unloads and back when it loads, nothing left in the world after a restart, and no
errors on Folia's region threads. On Folia, 2.4.4-alpha.2 and alpha.3 log an error when the server stops with these
holograms loaded (nothing is lost); 2.4.4-alpha.4 fixes it.

**Folia:** supported from 2.4.2. Every scheduled task runs on Folia's global, region or entity
scheduler. Crate particle effects (EffectLib) are off on Folia, with one log line; everything else works. Tested on
Folia 26.3 and 1.21.11: starting with crates bound to blocks in different regions, commands, reloads, simulations
and 10,000 claims in SQLite, with no tick over 51 ms outside reloads. Not yet played in game on Folia.

**Load test (Paper 26.3, YAML claims):** 5,000 claims written in 10 seconds with no tick over 51 ms; 20 reloads in a
row with memory and listener counts stable (the longest reload tick was 300 ms).

**Minecraft 26.4:** the pre-release [2.4.4-alpha.4](https://github.com/APonder-Dev/CrateReloaded/releases/tag/v2.4.4-alpha.4) supports 26.4 and 26.4.1: it starts without the
untested-version warning. (The earlier alphas show it on 26.4.1.) It is a pre-release because Paper and Spigot 26.4 are still alpha builds and change often;
use 2.4.3 on servers that are not on 26.4. On 2026-12-23 the 2.4.4-alpha.4 jar started on Paper 26.4.1 build 84 and
Spigot 26.4.1 build 4680, loaded all 12 test crates (one with 105 rewards), showed built-in holograms, simulated
openings, reloaded, restarted and stopped cleanly. On 2026-12-14 the 2.4.4-alpha.1 jar started on Paper 26.4 build 67 and
Spigot 26.4 build 4677, loaded all 14 test crates (one with 105 rewards), simulated openings, reloaded and stopped
cleanly. Earlier results with the 2.4.2 jar, which shows the warning:

- Paper 26.4 build 57 (alpha) and Spigot 26.4 start the plugin, load every test crate, list, simulate and reload, and
  stop cleanly. A build prepared for 26.4 also starts without the warning and loads all 13 test crates.
- The code compiles against the 26.4 API with no new warnings, and the CI API scan passes for Paper and Spigot 26.4 and 26.4.1.
- DecentHolograms 2.10.2 refuses to start on 26.4, so crate holograms there need another hologram plugin until it
  is updated. From 2.4.4-alpha.2, built-in holograms are used there instead.

The full 2.4.4 release follows once Paper 26.4 is stable.

## Features that need a newer server

| Feature | Needs | On older servers |
|---|---|---|
| MiniMessage text (`<gradient:red:gold>`, `<#ff8800>`) | Paper 1.18.2+ | The text is shown as written, tags included; use `&` colour codes there |
| Animated hologram lines (`<rainbow>`, `<gradient>`) | Paper 1.18.2+ | The line is shown as written, tags included |
| In-game reward editor keeps comments when saving | 1.18.1+ | Saving works, but drops the comments in that crate file |
| Crate particle effects (EffectLib) | Not Folia, not 1.8 | Off, with one log line on Folia; skipped on 1.8 |
| FancyHolograms | Java 21+ | Another installed hologram plugin is used |
| Built-in holograms (2.4.4-alpha.2+) | 1.19.4+ | Use a hologram plugin; without one there are no holograms |
| Open costs in money | Vault and an economy plugin | A crate with a money cost can't be opened; key and experience costs work everywhere |

**Large crates:** a crate can have any number of rewards. The preview shows 45 a page with *Next* and *Back*
buttons; `preview.rows` can be at most 6.

**Minecraft 1.8:** there is no particle API, so particle effects are skipped; sound, firework, jump, turn, sky
rocket and bleed effects still play.

**Every commit is checked in CI:** the jar must load on Java 8, the plugin's tests run with its classes on the
1.21.11 and 26.3 APIs, and every server-API call in it is checked against the Spigot and Paper APIs of 1.8.8,
1.12.2, 1.16.5, 1.20.4, 1.21.11 and 26.3. A call an older version lacks must be behind a version check.

**Played in game with the 2.4.3 fixes** (Paper 26.3): the confirmation menu, *Yes* and *No*, including creative mode
with the key in the inventory, and opening a crate through it.

**Not tested in game with the 2.4.3 jar yet:** other ways of opening crates, the reward editor, other menus and
animations, hologram visuals and sounds, MiniMessage text, and open costs. MySQL claim storage has not been tried
against a real MySQL server.

**What the earlier in-game tests covered** (2.4.0 jars, Paper 1.20.4, 1.21.11 and 26.1.2): binding crate blocks,
opening a key crate without animation, a Roulette crate and a CSGO crate, an attempt to take items out of the
running CSGO menu, quitting and rejoining mid-animation (exactly one claim, no double payout), opening a mystery
crate, `/cr give all ... offline`, `always:()` rewards on instant and animated openings, and every other animation
(CSGO_REVERSE, RECTANGLE, RECTANGLE_REVERSE, HEART, CSGO with the RANDOM ending).

See the [changelog](https://github.com/APonder-Dev/CrateReloaded/blob/main/CHANGELOG.md) for what changed.
