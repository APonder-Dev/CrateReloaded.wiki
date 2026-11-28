# Compatibility

| Minecraft | Jar | Status |
|---|---|---|
| Paper 26.1.2 | `mc26` | **Supported with limitations**: in-game tests 17/17 on the current 2.4.0 jars |
| Paper 26.3 | `mc26` | Experimental: starts, loads crates and reloads cleanly; not yet played in game |
| Paper 26.1, 26.1.1, 26.2 | `mc26` | Not yet tested |
| Paper 1.21.11 | `mc121` | **Supported with limitations**: in-game tests 15/15 on the first 2.4.0 jars |
| Paper 1.21 – 1.21.10 | `mc121` | Not yet tested (jar compiled against 1.21.1) |
| Paper 1.20.4 | `mc120` | **Supported with limitations**: in-game tests 15/15 on the first 2.4.0 jars (Java 17) |
| Paper 1.20.1, 1.20.2, 1.20.5, 1.20.6 | `mc120` | Not yet tested (jar compiled against 1.20.1) |
| Spigot (any version) | — | Not yet tested |
| 1.19.4 and older | — | Unsupported |

**What the in-game tests cover** on each supported version: binding crate blocks, opening a key crate without
animation, a Roulette crate and a CSGO crate, an attempt to take items out of the running CSGO menu, quitting and
rejoining mid-animation (exactly one claim, no double payout), opening a mystery crate, and
`/cr give all … offline`, `always:()` rewards on instant and animated openings, and every other animation
(CSGO_REVERSE, RECTANGLE, RECTANGLE_REVERSE, HEART, CSGO with the RANDOM ending).
On 26.1.2 the current jars also cover holograms above bound crates (FancyHolograms) and running `/cr set` again
on a block that already has the crate.

**Not covered yet:** Vault, PlaceholderAPI, DecentHolograms and CMI holograms, and Citizens; supply crates; redeeming through the claim
menu; Spigot.

The current 2.4.0 jars (rebuilt 2026-11-27) also pass 253 automated tests on 1.21 and 26.x, and every release commit
passes CI: lint, three test suites and three builds. If you downloaded 2.4.0 before 2026-11-27, download it again
for the latest fixes; see the [changelog](https://github.com/APonder-Dev/CrateReloaded/blob/main/CHANGELOG.md).
