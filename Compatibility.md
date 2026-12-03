# Compatibility

CrateReloaded 2.4.1 is one jar, `CrateReloaded-2.4.1.jar`, for Paper and Spigot from Minecraft 1.8.8 to 26.3.

| Minecraft | Status |
|---|---|
| Paper 1.8.8, 1.12.2, 1.16.5, 1.20.4, 1.21.11, 26.3 | Tested on a real server with the 2.4.1 jar: starts, loads crates, binds a crate block, runs commands, reloads and stops cleanly |
| Spigot 1.8.8, 1.12.2, 1.16.5, 1.20.4, 1.21.11 | Same as above |
| Paper 1.20.4, 1.21.11, 26.1.2 | Also passed in-game tests on the 2.4.0 per-version jars (list below) |
| Other versions from 1.8.8 to 26.x | Not yet tested on a real server; API use checked in CI (below) |
| Newer than 26.3 | Starts with a warning that the version is untested |
| Older than 1.8.8 | Unsupported: the plugin disables itself |

Hologram plugins tested with the 2.4.1 jar: HolographicDisplays 2.4.9 (1.8.8, 1.12.2), HolographicDisplays 3.0.5
(1.12.2, 1.16.5, 1.20.4) and DecentHolograms (1.8.8 - 26.3), including falling back to an installed one when the
configured plugin is missing. FancyHolograms (Java 21+ only) and CMI were not tested with this jar.

**Folia:** supported from the release after 2.4.1. Every scheduled task runs on Folia's global, region or entity
scheduler. Crate particle effects (EffectLib) are off on Folia, with one log line; everything else works. Tested on
Folia 26.3 and 1.21.11: starting with crates bound to blocks in different regions, commands, reloads, simulations
and 10,000 claims in SQLite, with no tick over 51 ms outside reloads. Not yet played in game on Folia.

**Minecraft 1.8:** there is no particle API, so particle effects are skipped; sound, firework, jump, turn, sky
rocket and bleed effects still play.

**Every commit is checked in CI:** the jar must load on Java 8, the plugin's tests run with its classes on the
1.21.11 and 26.3 APIs, and every server-API call in it is checked against the Spigot and Paper APIs of 1.8.8,
1.12.2, 1.16.5, 1.20.4, 1.21.11 and 26.3. A call an older version lacks must be behind a version check.

**Not tested in game with the 2.4.1 jar yet:** opening crates, menus and animations, hologram visuals and sounds.

**What the earlier in-game tests covered** (2.4.0 jars, Paper 1.20.4, 1.21.11 and 26.1.2): binding crate blocks,
opening a key crate without animation, a Roulette crate and a CSGO crate, an attempt to take items out of the
running CSGO menu, quitting and rejoining mid-animation (exactly one claim, no double payout), opening a mystery
crate, `/cr give all ... offline`, `always:()` rewards on instant and animated openings, and every other animation
(CSGO_REVERSE, RECTANGLE, RECTANGLE_REVERSE, HEART, CSGO with the RANDOM ending).

See the [changelog](https://github.com/APonder-Dev/CrateReloaded/blob/main/CHANGELOG.md) for what changed.
