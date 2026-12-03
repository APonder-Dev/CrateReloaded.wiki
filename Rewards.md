# Rewards

Rewards live under `reward.rewards` of a crate, one string per reward. Each string is a comma-separated list of
**tags**, each written as `tag:(value)`.

```yaml
reward:
  minimum-rewards: 1
  maximum-rewards: 2
  rewards:
    - 'chance:(70), item:(cooked_beef 16)'
    - 'chance:(25), item:(iron_ingot 8), item:(gold_ingot 4)'
    - 'chance:(5),  cmd:(eco give {player} 500), display:(emerald 1 name:&a$500), broadcast:(&e{player}_won_$500!)'
    - 'always:(),   cmd:(heal {player}), display:(golden_apple 1 name:&fFree_heal)'
```

## Tags

| Tag | Repeatable | Meaning |
|---|---|---|
| `chance:(n)` | no | Weight. Rewards are picked in proportion to their weight; the weights need not add up to 100. `0` = never picked randomly. |
| `item:(…)` | yes | An item to give, in [[Item Format]] |
| `cmd:(…)` | yes | A console command; a leading `/` is optional. Supports [[Variables]]. |
| `display:(…)` | no | Item shown in previews, animations and claims. Defaults to the first `item:`. |
| `msg:(…)` | yes | Message sent to the winner |
| `broadcast:(…)` | yes | Message broadcast to the server |
| `unique:()` | no | Can't be won twice in the same opening |
| `always:()` | no | Given on every opening, in addition to the random rewards. Animated crates give it together with the reward the animation lands on. |
| `permission:(node)` | yes | See [Permissions](#permissions) |
| `require-permission:(node)` | yes | Only players with every listed permission can win the reward |
| `win-effect:(key)` | yes | Plays the crate's effect with that key when the reward is won ([[Effects]], category `PRIZE`) |

Spaces inside a value are written as `_` in item names and lore (see [[Item Format]]).

Other plugins can add their own tags (for example `points:(25)`), see [[Developer API]]. An unknown tag is kept with
the reward, so it still works after the plugin that handles it is installed.

The tag names `append`, `onetime`, `onopen` and `noduplicate` are recognised but **not applied**: the log reports an invalid tag. Use `broadcast`, `permission`, `msg` and `unique` instead.

## Number of rewards

- `minimum-rewards` / `maximum-rewards`: a random count between the two is picked per opening (non-animated
  crates).
- Animated crates give one reward.
- Make sure enough rewards are available. With `unique:()` on every reward, you need at least
  `maximum-rewards` entries, or the log warns "Prize pool is empty".

## Permissions

`permission:(node)` makes a reward **unavailable to players who have that permission**. It is a one-time /
"already got it" filter: give the node to a player and the reward is never picked for them again.

```yaml
- 'chance:(1), permission:(crates.got.wings), item:(elytra 1), cmd:(lp user {player} permission set crates.got.wings)'
```

Rewards defined through the newer V2 reward model use the same rule: `exclusive-permissions` excludes a player
who has any of them. `inclusive-permissions` is the opposite: the reward is only available to players who have
all of them.

## Where rewards go

1. Into the player's inventory, one legal stack per slot. Unstackable items (totems, armour, shulker boxes) take
   one slot each.
2. If the inventory is full: into the player's **claims** when `claim.enable: true` ([[Claims]]), otherwise
   dropped at the player's feet, split into legal stacks.

## In-game editor

`/cr edit <crate>` (`cr.edit`), or *Edit rewards* in `/cr admin menu`, shows the crate's rewards with their chances:

- Left / right click: chance +1 / -1. With shift: +10 / -10.
- Drop key (Q): remove the reward.
- Click an item in your own inventory: add it as an item reward with `chance:(1)`. You keep the item.
- *Save* writes the `reward.rewards` list to the crate's file and reloads the plugin. *Discard*, or closing the menu,
  changes nothing.

Lines are saved exactly as written, except the `chance:()` of a reward whose chance you changed. Crates that use
the `rewards:` section format are edited in the file. On servers before 1.18.1 saving drops the comments in that
crate's file.

