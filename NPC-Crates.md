# NPC Crates

NPC crates let players open a crate by interacting with a [Citizens](https://www.spigotmc.org/resources/citizens.13811/)
NPC instead of a block.

> **Status in 2.4.0:** NPC support is still provided by the separate **CrateReloadedNPC** add-on
> ([source](https://github.com/Hazebyte/CrateReloadedNPC)), which needs Citizens. It has **not been tested with
> 2.4.0 yet**, and several bugs in its saving code are known. Bringing NPC support into the main plugin is planned.
> Until then, prefer key crates bound to blocks.

## Usage with the add-on

```
/npc create <name>       # Citizens: create the NPC
/npc list                # Citizens: find its id
/cnpc set <id> <crate>   # bind the crate to the NPC
/cnpc remove <id> <crate>
```

Players then interact with the NPC holding the crate's key, the same way as with a crate block.
