# NPC Crates

NPC crates let players use a key crate by clicking a [Citizens](https://www.spigotmc.org/resources/citizens.13811/)
NPC instead of a block. They are built into CrateReloaded: install Citizens and they work. No add-on is needed.

An NPC crate behaves like a key crate set on a block:

| Player does | Result |
|---|---|
| Right-clicks the NPC holding the crate's key | The crate opens (or its confirmation menu, if the crate has one). The key is used up. |
| Right-clicks it with no key | They're told which key they need, and pushed back (if pushback is on in `config.yml`) |
| Right-clicks it with another crate's key | They're told that key can't be used here |
| Left-clicks the NPC | Preview of the NPC's crates |

In creative mode with creative control on, a matching key anywhere in the inventory is used, as with crate blocks.
One NPC can have several crates; each key opens its own crate. Only **key** crates can be set on an NPC.

## Create the NPC

```
/npc create <name>
```

## Hook the NPC to crates

First, find the ID of the NPC:

```
/npc list
```

And finally, hook the NPC to crates:

```
/cnpc set <id> <crate>
# Set multiple crates and/or npcs
/cnpc set <id>,<id>,<id>... <crate>,<crate>,...
```

Every crate in the list is set on every NPC in the list. For example, `/cnpc set 3,4 FoodKey,FoodKeyT2` sets both
crates on NPC 3 and on NPC 4.

## Unhook the NPC from crates

```
/cnpc remove <id> <crate>
# Remove multiple crates and/or npcs
/cnpc remove <id>,<id>,<id>... <crate>,<crate>,...
```

## See which NPCs have crates

```
/cnpc list
/cnpc list <id>,<id>...
```

Each NPC is listed with only the crates set on it. The first 2.4.1 download showed every crate on the server for each
NPC instead (which crates the NPC opens was not affected); download 2.4.1 again from
[Releases](https://github.com/APonder-Dev/CrateReloaded/releases) to fix it.

## Using /crate instead

The same can be done with `/crate`. Leave out the NPC id to use the NPC you selected with Citizens' `/npc select`:

```
/crate set npc <crate>[,<crate>...] [<id>[,<id>...]]
/crate remove npc <crate>[,<crate>...] [<id>[,<id>...]]
```

## Permissions

| Permission | Commands |
|---|---|
| `cr.npc.set` | `/cnpc set`, `/crate set npc` |
| `cr.npc.remove` | `/cnpc remove`, `/crate remove npc` |
| `cr.npc.list` | `/cnpc list` |

Like every CrateReloaded permission, these are op only until you grant them. Clicking an NPC crate needs no
permission.

## Where they are saved

`plugins/CrateReloaded/npcs.yml`, by each NPC's unique id, so renaming, moving or respawning an NPC keeps its crates.
Crates are saved by name: if you rename a crate, set it on the NPC again. If Citizens is removed, the file is kept and
the NPC crates come back when Citizens is installed again. If you delete an NPC in Citizens, `/cnpc list` still
shows its crates, by unique id; they do nothing.

## Coming from the CrateReloadedNPC add-on

The separate CrateReloadedNPC add-on is no longer needed, and its `/cnpc` commands work the same way in
CrateReloaded.

1. Stop the server.
2. Remove `CrateReloadedNPC.jar` from `plugins/` (keep its `plugins/CrateReloadedNPC/` folder).
3. Start the server. CrateReloaded imports the add-on's NPC crates from `plugins/CrateReloadedNPC/store.yml` into
   `npcs.yml` once, and logs how many it imported.

While the add-on is still installed, CrateReloaded's NPC crates and `/cnpc` stay off (so clicks aren't handled twice),
and the log asks you to remove it. Warnings such as `Plugin 'CrateReloadedNPC' is creating timing 'Command: cnpc'`
also mean the add-on is still installed: the `/cnpc` you run is then the add-on's, not CrateReloaded's.

## For developers

NPC crates are in the API: `CrateAPI.getNpcCrateRegistrar()` and the cancellable `CrateNpcInteractEvent`. See
[[Developer API]].
