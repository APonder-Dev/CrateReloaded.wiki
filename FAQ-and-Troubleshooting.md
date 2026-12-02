# FAQ and Troubleshooting

### Players can't open key crates (or must shift-click)
Something is blocking block interaction, and protection plugins win over crate plugins on purpose.
- Vanilla spawn protection: set `spawn-protection=0` in `server.properties`, or place crates outside it.
- WorldGuard: put the crates in a region with the `use` and `chest-access` flags set to `allow`.
- Other protection or claim plugins: allow interaction at the crate blocks.

### Can I split crates over several files?
Yes. Every `.yml` file in `plugins/CrateReloaded/crates/` is loaded, e.g. `crate.yml` and `examples.yml`. Crate
names must be unique across files. A `crate.yml` directly in `plugins/CrateReloaded/` is **not** read.

### How do I change the number of decimals in `{chance}`?
Set `decimal-format` in `config.yml`, e.g. `'#.##'` for two decimals.

### Is anything locked behind a premium version?
No. Item NBT (`{...}`), custom model data, `/cr util export` and every other feature are included.

### The plugin disables itself at startup with "This CrateReloaded jar is the ... build"
The server runs a Minecraft version CrateReloaded doesn't support (older than 1.8.8), or a 2.4.0 per-version jar
is installed on another Minecraft line. Install `CrateReloaded-<version>.jar` from 2.4.1 or newer, which runs on
1.8.8 - 26.x ([[Installation]]).

### `Invalid input provided: HOLOGRAPHICDISPLAYS`
CrateReloaded 2.4.0 didn't support HolographicDisplays. 2.4.1 supports it again (2.x and 3.x): update the plugin.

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
That was a bug in 2.3.x: `always:()` rewards were never given on any crate (#494, #397). 2.4.0 gives them on
every opening, animated or not. If they're still missing, check the reward's `permission:` and the log.

### "Claim … has N reward(s) that could not be parsed; kept on disk"
A stored claim refers to something this server can't read (for example a material from another version). It is
kept in `claim/<uuid>.yml`. Fix or remove the entry by hand.

### Players hear other players opening crates
Set `crate.private-sounds: true` ([[Effects]]).

### Lots of "Configuration key … is not set" warnings on the first start
Fixed in 2.4.0: the default `config.yml` is now written before settings are read. If you still see them, your
`config.yml` lacks those keys. Defaults are used, and you can copy the keys from a fresh `config.yml`.

### Checking which rewards were paid
Start the server with `-Dcratereloaded.debugRewards=true` to log every reward paid out, including its commands.

### Where are the logs?
Server console, plus a file log if `logger.enable: true`. Include the full stack trace when reporting a problem.

### Still stuck?
Ask in [Discussions Q&A](https://github.com/APonder-Dev/CrateReloaded/discussions/categories/q-a), or, if it's a bug, fill in the
[bug report form](https://github.com/APonder-Dev/CrateReloaded/issues/new?template=bug_report.yml). Include your jar name, `/version`, the crate config and
the full error from the log.
