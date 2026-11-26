# Getting Started

A walkthrough of the bundled example crates, one per crate type. You need op, or the permissions from
[[Commands and Permissions]].

`/cr list` shows every crate. The bundled `crates/crate.yml` contains:

| Crate | Type | Animation |
|---|---|---|
| `FoodChest` | SUPPLY | — |
| `FoodPack` | MYSTERY | none (instant) |
| `FoodBox` | MYSTERY | ROULETTE |
| `FoodKey` | KEY | none (instant) |
| `FoodKeyT2` | KEY | ROULETTE |
| `FoodKeyT3` | KEY | CSGO |
| `FoodKeyT4` | KEY | CSGO_REVERSE |
| `FoodKeyT5` | KEY | RECTANGLE |
| `FoodKeyT6` | KEY | RECTANGLE_REVERSE |
| `FoodKeyT7` | KEY | HEART |
| `FoodKeyT8` | KEY | CSGO, with the RANDOM end animation |

## Supply crate: a chest full of loot

1. `/cr give to <you> FoodChest`
2. Place the chest you received. It fills with rewards.
3. Open it and take your loot.

## Mystery crate: open it from your hand

1. `/cr give to <you> FoodPack` (or `FoodBox` for the animated version)
2. Hold the item and right- or left-click in the air.
3. The rewards appear in your inventory (after the animation for `FoodBox`).

## Key crate: a crate block opened with a key

### Set up the block (once)

1. Place any block, such as a chest, where the crate should be.
2. Look at it and run `/cr set FoodKeyT3`. Repeat with other crates on other blocks.

### Open it

1. `/cr give to <you> FoodKeyT3`
2. **Left-click** the block with the key to preview the rewards.
3. **Right-click** it to open. These examples ask for confirmation first: click the green pane to start the
   animation, or the red pane to cancel.

If nothing happens on click, see "Players can't open key crates" in [[FAQ and Troubleshooting]].

## Next steps

- Make your own crates: [[Crates]] and [[Rewards]]
- Item strings: [[Item Format]]
- Particles and sounds: [[Effects]]
