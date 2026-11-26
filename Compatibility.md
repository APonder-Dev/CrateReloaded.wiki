# Compatibility

| Minecraft | Jar | Status |
|---|---|---|
| Paper 26.1.2 | `mc26` | **Supported with limitations**: in-game tests 15/15 |
| Paper 26.3 | `mc26` | Experimental: starts, loads crates and reloads cleanly; not yet played in game |
| Paper 26.1, 26.1.1, 26.2 | `mc26` | Not yet tested |
| Paper 1.21.11 | `mc121` | **Supported with limitations**: in-game tests 15/15 |
| Paper 1.21 – 1.21.10 | `mc121` | Not yet tested (jar compiled against 1.21.1) |
| Paper 1.20.4 | `mc120` | **Supported with limitations**: in-game tests 15/15 (Java 17) |
| Paper 1.20.1, 1.20.2, 1.20.5, 1.20.6 | `mc120` | Not yet tested (jar compiled against 1.20.1) |
| Spigot (any version) | — | Not yet tested |
| 1.19.4 and older | — | Unsupported |

**What the in-game tests cover** on each supported version: binding crate blocks, opening a key crate without
animation, a Roulette crate and a CSGO crate, an attempt to take items out of the running CSGO menu, quitting and
rejoining mid-animation (exactly one claim, no double payout), opening a mystery crate, and
`/cr give all … offline`, `always:()` rewards on instant and animated openings, and every other animation
(CSGO_REVERSE, RECTANGLE, RECTANGLE_REVERSE, HEART, CSGO with the RANDOM ending).

**Not covered yet:** Vault, PlaceholderAPI, holograms and Citizens; supply crates; redeeming through the claim
menu; Spigot.

Full evidence and build details:
[COMPATIBILITY-MATRIX.md](https://github.com/APonder-Dev/CrateReloaded/blob/modernization/COMPATIBILITY-MATRIX.md).
