# FAQ and Troubleshooting

### The plugin disables itself at startup with "This CrateReloaded jar is the … build"
You installed the jar for a different Minecraft line. Install the one named in the message ([[Installation]]).

### `Invalid input provided: HOLOGRAPHICDISPLAYS`
HolographicDisplays is no longer supported. Set `hologram-plugin: 'DecentHolograms'` (or `CMI`) and install that
plugin.

### `Use of the three-letter time zone ID "PST" is deprecated`
Set `timezone` to a region ID, e.g. `America/Los_Angeles` or `Europe/Oslo`.

### `/cr set` says "Was not able to set …"
The target block is air, or the chunk isn't loaded. Look at a solid block within reach, or pass
`world:x,y,z` for a block that exists. `/cr set` only works for players.

### A key does nothing when right-clicking the block
- Check the block is bound: `/cr set <crate>` reports success.
- The key must match the crate's `item:` (material, name and lore at `crate.compare: 0`). Renamed or edited keys
  don't match.
- `cooldown` limits how often a player can use crates.

### A player left during an animation. Did they lose the reward?
No. The prize is saved as a claim when the animation starts and kept if the animation can't finish. They're told
on join and collect it with `/cr claim` ([[Claims]]).

### "Prize pool is empty for player …"
Every reward was filtered out: all `chance:(0)`, all blocked by `permission:` for that player, or more
`unique:()` rewards needed than exist. Add rewards or lower `maximum-rewards`.

### `always:()` rewards aren't given on an animated crate
Known gap: animated crates currently give only the reward the animation lands on. Use a non-animated crate
(`animation: none`) for guaranteed extras, or put the extra in a `cmd:`.

### "Claim … has N reward(s) that could not be parsed; kept on disk"
A stored claim refers to something this server can't read (for example a material from another version). It is
kept in `claim/<uuid>.yml`. Fix or remove the entry by hand.

### Players hear other players opening crates
Set `crate.private-sounds: true` ([[Effects]]).

### Where are the logs?
Server console, plus a file log if `logger.enable: true`. Include the full stack trace when reporting a problem.
