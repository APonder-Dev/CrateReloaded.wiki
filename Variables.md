# Variables

Placeholders are replaced in messages, item names and lore, hologram lines and reward commands.

## Player

| Variable | Value |
|---|---|
| `{player}` | Player name |
| `{player-name}` | Player display name (nickname) |
| `{player-uuid}` | Player UUID |
| `{money}` | Player balance (needs Vault) |

`{player}` and `{player-name}` also work in `item:` rewards, so you can give items with the winner's name on
them.

## Crate

| Variable | Value |
|---|---|
| `{crate}` | The crate's **internal name** (its key in the crate file, e.g. `FoodKey`) |
| `{crate-name}` | The crate's `display-name` |
| `{type}` | `KEY`, `MYSTERY` or `SUPPLY` |
| `{cost}` | Buy price |
| `{crates}` | Comma-separated list of all crates |
| `{lore:N}` | (holograms) line N of the crate item's lore |

## Reward and item

| Variable | Value |
|---|---|
| `{chance}` | Chance of the reward, as a percentage of the crate's total weight |
| `{raw-chance}` | The reward's configured `chance:` weight |
| `{item}` | Names of the reward's items |
| `{amount}` | Item amount |
| `{number}` | A count, e.g. rewards in a claim |

## Date and time

Server time zone and format come from `timezone` and `date-format` in `config.yml`.

| Variable | Value |
|---|---|
| `{date}` | Formatted date, e.g. in the claim menu ("Received on {date}") |
| `{day}` | Day of month (1–31) |
| `{days}` | Day of year |
| `{month}` | Month (1–12) |
| `{year}` | Year |

## General

| Variable | Value |
|---|---|
| `{prefix}` / `{p}` | The `prefix` from `config.yml` |

## Custom variables

Define your own in `config.yml`:

```yaml
custom-variables:
  '{sword_enchant}': 'sharpness:1 knockback:1'
  server: '&6MyServer'
```

Use them anywhere a variable works: `item:(diamond_sword 1 name:{server}_Blade {sword_enchant})`. A name written
without braces (`server:`) can be used as `{server}` too. Values may contain spaces; they're inserted before the
item string is split.

## PlaceholderAPI

With PlaceholderAPI installed, its placeholders (`%vault_eco_balance%`) work in reward commands, items and messages,
broadcasts and preview items and buttons, filled in for the player who opens or views the crate.

## MiniMessage

On Paper 1.18.2 and newer, crate text may use [MiniMessage](https://docs.advntr.dev/minimessage/format.html)
formatting next to `&` colour codes: `<gradient:red:gold>Jackpot</gradient>`, `<#ff8800>`, `<bold>`. It works in
item names and lore, messages, broadcasts and holograms. On older servers the text is shown as written.

Hologram lines with `<rainbow>` or `<gradient:...>` move their colours, every `crate.hologram.animation-speed`
ticks (default 4, `0` = still).
