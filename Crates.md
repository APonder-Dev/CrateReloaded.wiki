# Crates

Crates are defined in YAML files in `plugins/CrateReloaded/crates/` (every `.yml` there is loaded). Each top-level key is the crate's **internal name**,
which you use in commands (`/cr give to Steve FoodKey`). The bundled file contains a working example of each
type. After editing, run `/cr reload`.

## Crate types

| `type` | How players use it | Animations |
|---|---|---|
| `KEY` | Bind the crate to a block with `/cr set <crate>`. Players hold the **key** item: **right-click** the block to open, **left-click** to preview. | yes |
| `MYSTERY` | Players hold the crate item and **right- or left-click in the air**. The item is used up. | yes |
| `SUPPLY` | A placeable chest. Placing it fills a chest with the rewards. | no |

## Example

```yaml
FoodKey:
  type: KEY
  item: 'NETHER_STAR 1 name:&c[&6Foodie_Key&c] lore:&7Right_click_a_crate_block glow:true'
  display-name: '&c[&6Foodie Key&c]'
  animation: 'ROULETTE'
  end-animation: 'BLANK'
  holographic:
    - '{crate-name}'
    - '{lore:1}'
  confirmation:
    enabled: true
    accept-button: 'GREEN_STAINED_GLASS_PANE 1 name:&aYes lore:&fClick_here_to_open_{crate}!'
    decline-button: 'RED_STAINED_GLASS_PANE 1 name:&4No'
  preview:
    enabled: true
    rows: 2
  buy:
    enabled: false
    cost: 0
  message:
    open: '{p}You have opened a {crate}'
    broadcast: ''
  effect:
    1:
      class: Sound
      category: OPEN
      sound: ENTITY_BAT_TAKEOFF
  reward:
    minimum-rewards: 1
    maximum-rewards: 1
    rewards:
      - 'chance:(10), item:(golden_apple 1)'
      - 'chance:(1),  item:(diamond 3), broadcast:({player}_won_diamonds!)'
```

## Keys

| Key | Meaning |
|---|---|
| `type` | `KEY`, `MYSTERY` or `SUPPLY` |
| `item` | The physical key or crate item, in [[Item Format]]. Must be unique: this is how the plugin recognises it. |
| `display-name` | Used for `{crate-name}` (see [[Variables]]) |
| `animation` | Opening animation (below). `none` = instant |
| `end-animation` | What happens after the animation: `BLANK` or `RANDOM` |
| `holographic` | Hologram lines above bound blocks (needs DecentHolograms, HolographicDisplays, FancyHolograms or CMI; from the next release, built-in holograms on 1.19.4+ when none is installed). `{lore:N}` inserts lore line N of the item. |
| `confirmation` | Optional "Are you sure?" menu with its own buttons. Defaults come from `config.yml` (`crate.buttons.accept` / `decline`). |
| `preview` | `enabled` and `rows` of the preview menu. Pages are added automatically. Also `hide-unavailable`, `lore` and `buttons`, see [Preview](#preview). |
| `open-permission` / `open-cost` | Who can open the crate and what an opening takes, see [Open requirements](#open-requirements) |
| `buy` | `enabled` and `cost` for `/cr buy` (needs Vault) |
| `message.open` / `message.broadcast` | Sent to the opener / the whole server on opening |
| `effect` | Particles and sounds, see [[Effects]] |
| `reward` | `minimum-rewards`, `maximum-rewards` and the `rewards` list, see [[Rewards]] |

## Open requirements

```yaml
ExampleKey:
    open-permission: crates.open.example   # only players with this permission can open it
    open-cost:                             # what one opening takes, besides the key itself
        keys: 3                            # keys of this crate per opening (default 1)
        xp-levels: 5                       # experience levels
        money: 100                         # needs Vault and an economy plugin
```

A player who lacks something is told what is missing, and nothing is taken. `/cr open` skips these checks.

## Preview

```yaml
    preview:
        hide-unavailable: true             # leave out rewards the viewer can't win (permission:() / require-permission:())
        lore:                              # added to every reward, in the preview only
            - '&7Get keys with /vote'
        buttons:                           # bottom row, slots 0-2 and 6-8
            vote:
                slot: 0
                item: 'BOOK 1 name:&eHow_to_get_keys'
                commands:                  # 'player: ...', 'console: ...' or 'message: ...'
                    - 'player: vote'
                close: true                # close the preview after the click
```

The commented `ExampleKey` at the end of the bundled `crate.yml` shows these settings together.

## Animations

| `animation` | Description |
|---|---|
| `NONE` | No GUI, rewards are given instantly |
| `CSGO` | Horizontal row scrolling right |
| `CSGO_REVERSE` | Horizontal row scrolling left |
| `ROULETTE` | Single slot cycling through rewards |
| `RECTANGLE` / `RECTANGLE_REVERSE` | Rewards travel around the menu border |
| `HEART` | Heart-shaped pattern |

Animated crates pay **one** random reward (the one the animation lands on), plus any `always:()` rewards. For
several random rewards per opening, use
`animation: none` with `minimum-rewards` and `maximum-rewards`. Animation lengths are set in `config.yml`
(`crate.csgo`, `crate.roulette`, `crate.wheel`).

During an animation the menu can't be closed (unless `crate.early-animation-exit: true`), and nothing can be
taken out or put in. If the player disconnects, or the server stops or crashes mid-animation, the prize is saved
to their claims and announced when they join ([[Claims]]).

## Binding key crates to blocks

```
/cr set FoodKey                   # the block you are looking at
/cr set FoodKey world:100,64,-20  # explicit location
/cr remove FoodKey                # unbind one crate
/cr remove all                    # unbind every crate from the block
```

`/cr set` must be run by a player. A block can hold several crates, and the key in the player's hand decides
which one opens.
