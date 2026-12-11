# Commands and Permissions

The base command is `/crate`, alias `/cr`. `<>` = required, `[]` = optional.

| Command | Permission | What it does |
|---|---|---|
| `/cr help` | `cr.base` | List commands |
| `/cr version` | — | Plugin version |
| `/cr reload` | `cr.reload` | Reload `config.yml`, the crate files in `crates/` and messages |
| `/cr list` | `cr.list` | List all crates |
| `/cr info <crate>` | `cr.info` | Show a crate's details |
| `/cr preview <crate>` | `cr.preview` | Open the reward preview |
| `/cr give to <player> <crate> [amount] [online\|offline]` | `cr.give.to` | Give crates or keys. `offline` puts them in the player's claims (works for offline players). |
| `/cr give all <crate> [amount] [online\|offline]` | `cr.give.all` | Give to every online player. `offline` puts them in each player's claims. |
| `/cr open <player> <crate>` | `cr.open` | Open a crate for a player, without a key or the crate's requirements. An offline player gets the rewards as a claim. |
| `/cr simulate <crate> [openings]` | `cr.simulate` | Open a crate many times (default 1000) without giving anything; shows how often each reward was won and saves a CSV in `simulations/` |
| `/cr toggle [on\|off]` | `cr.toggle` | Hide or show crate broadcasts for yourself |
| `/cr edit <crate>` | `cr.edit` | Edit the crate's rewards and chances in a menu, see [[Rewards#in-game-editor]] |
| `/cr buy <crate> [amount]` | `cr.buy` | Buy a crate with money (needs Vault and `buy.enabled` on the crate) |
| `/cr set <crate> [world:x,y,z]` | `cr.block.set` | Bind a key crate to the block you look at (or the given location). Players only. If the block already has that crate, you're told so. |
| `/cr remove [crate] [world:x,y,z]` | `cr.remove.block` | Unbind a crate from a block. Without a name, the block's only crate is removed; with several, the chat lists them to click. Alias `/cr unset`. |
| `/cr remove all [world:x,y,z]` | `cr.remove.block.all` | Unbind every crate from a block |
| `/cr set npc <crate>[,<crate>...] [<id>[,<id>...]]` | `cr.npc.set` | Set key crates on Citizens NPCs (without an id: the NPC selected with `/npc select`). See [[NPC Crates]]. |
| `/cr remove npc <crate>[,<crate>...] [<id>[,<id>...]]` | `cr.npc.remove` | Remove crates from NPCs |
| `/cr claim` or `/cr claim menu` | `cr.claim` | Open your claim menu |
| `/cr claim all` | `cr.claim.all` | Claim everything that fits in your inventory |
| `/cr util item` | `cr.util.item` | Print the item string of the item in your hand |
| `/cr util export` | `cr.util.export` | Export the item strings of a container's contents to a file |
| `/cr admin menu` | `cr.admin.menu` | Open the admin menu |

## NPC crate commands

`/cnpc` (alias `/cratenpc`) manages [[NPC Crates]]. It needs Citizens. Find NPC ids with Citizens' `/npc list`.
Comma-separated lists set or remove every crate on every NPC listed.

| Command | Permission | What it does |
|---|---|---|
| `/cnpc set <id>[,<id>...] <crate>[,<crate>...]` | `cr.npc.set` | Set key crates on NPCs |
| `/cnpc remove <id>[,<id>...] <crate>[,<crate>...]` | `cr.npc.remove` | Remove crates from NPCs |
| `/cnpc list [<id>[,<id>...]]` | `cr.npc.list` | List the NPCs that have crates, and their crates |

`cr.update` (op only, from the next release) tells a player, when they join, that a newer CrateReloaded release is
out; clicking the message opens the release page. See `update-check` in [[Configuration]].

## Defaults

Every permission above is **op only** until you grant it with a permissions plugin (for example LuckPerms),
except `cr.toggle`, which every player has. Typical player setup:

```
cr.claim
cr.claim.all
cr.preview
cr.list
```

**Opening a crate needs no permission** unless the crate sets `open-permission` ([[Crates#open-requirements]]).
Anyone holding a key (key crates) or the crate item (mystery and supply crates) can use it.

## Reward permissions

Rewards can depend on the opener's permissions. See [[Rewards#permissions]].
