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
| `always:()` | no | Given on every opening **of non-animated and supply crates**, in addition to the random rewards. Animated crates currently don't give `always` rewards; this is a known gap, tracked for a fix. |
| `permission:(node)` | yes | See [Permissions](#permissions) |

Spaces inside a value are written as `_` in item names and lore (see [[Item Format]]).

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

> **Known inconsistency.** Rewards defined through the newer V2 reward API (`exclusive-permissions`) work the
> other way: the reward is only available to players who **have** the permissions. The V2 animations are not
> selectable from `crate.yml`, so this only affects plugins using the API. It is tracked for a fix.

## Where rewards go

1. Into the player's inventory, one legal stack per slot. Unstackable items (totems, armour, shulker boxes) take
   one slot each.
2. If the inventory is full: into the player's **claims** when `claim.enable: true` ([[Claims]]), otherwise
   dropped at the player's feet, split into legal stacks.
