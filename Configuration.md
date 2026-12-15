# Configuration

`plugins/CrateReloaded/config.yml` holds the global settings; crates are in the `crates/` folder ([[Crates]]). Apply
changes with `/cr reload`. A key missing from your file uses its default.

## General

| Key | Default | Meaning |
|---|---|---|
| `prefix` | `'&8[&bCrates&8]&e'` | Message prefix, also `{prefix}` / `{p}` |
| `locale` | `en` | Language of `messages/core_<locale>.properties` (`en`, `de`, `es`, `fr`, `it`, `vn`, `zhs`, …) |
| `cooldown` | `1.0` | Seconds a player must wait between crate actions |
| `decimal-format` | `'#'` | Number format for chances and money (`#.##` = two decimals) |
| `timezone` | `'PST'` | Time zone for dates. Prefer a region ID such as `America/Los_Angeles`: Java deprecates three-letter IDs. |
| `date-format` | `'E, dd MMM yyyy HH:mm:ss z'` | Java `SimpleDateFormat` pattern for `{date}` |
| `hologram-plugin` | `'DecentHolograms'` | `DecentHolograms`, `HolographicDisplays` (2.x or 3.x), `FancyHolograms` (servers on Java 21+; FancyHolograms 2.12 needs Java 25), `CMI`, `BuiltIn` or `none`. If the named plugin isn't installed, the first installed one of these is used. From the next release, with none of them installed, servers on Minecraft 1.19.4 and newer use built-in holograms: text displays, no plugin needed, never saved with the world. `BuiltIn` always uses those; `none` turns holograms off. |
| `logger.enable` / `format` / `level` | `true` / `json` / `fine` | File log of crate activity |
| `error-reporting.enable` | `true` | Report errors to the log |
| `custom-variables` | — | Your own placeholders, see [[Variables]] |
| `message-cooldown` | `0` | Seconds before the same "need a key", "wrong key", "inventory full" or cooldown message is sent to a player again. `0` = every time. |
| `give-console-output` | `all` | What `/cr give` tells the console: `all`, `failures` or `none`. Players who run it always see the result. |
| `update-check` | `true` | From the next release: looks for a newer release on GitHub at startup and every 6 hours. A newer one is logged in the console and shown to players with `cr.update` when they join, as a chat message that opens the release page when clicked. Nothing is downloaded. `false` = never check. |

## Creative safety

| Key | Default | Meaning |
|---|---|---|
| `creative.safety` | `true` | Stops creative-mode players from duplicating keys |
| `creative.exclude-ops` | `false` | Let ops bypass the creative checks |

## Claims

See [[Claims]] for `claim.enable`, `claim.limit`, `claim.menu`, `claim.reminder.*`, `claim.format.*` and
`claim.storage.*` (YAML, SQLite or MySQL).

## Crates (`crate:` section)

| Key | Default | Meaning |
|---|---|---|
| `compare` | `0` | How keys are recognised: `0` material, name and lore; `1` also enchantments and flags; `2` strict (old keys stop working) |
| `display` | `''` | Filler item shown during animations (empty = random glass panes) |
| `menu` | `'Menu'` | Preview menu title |
| `confirmation-menu` | `'Confirm!'` | Confirmation menu title |
| `craft` | `false` | Allow crate items in crafting |
| `item-frame` | `false` | Allow crate items in item frames |
| `hotbar` | `false` | Allow moving crate items with hotbar number keys inside inventories |
| `private-sounds` | `false` | Crate sounds only for the opener ([[Effects]]) |
| `early-animation-exit` | `false` | Allow closing an animation before it ends |
| `csgo` / `roulette` / `wheel` | `6` / `5` / `8` | Animation lengths |
| `buttons.enabled` | `true` | Show navigation buttons in menus |
| `buttons.next` / `back` / `close` | items | Menu buttons, in [[Item Format]] |
| `buttons.accept` / `decline` | items | Default confirmation buttons (a crate can override them) |
| `buttons.csgo-top` / `csgo-bot` | items | Markers above and below the CSGO winning slot |
| `pushback.enabled` / `x` / `y` / `z` | `true` / `1.0` | Push players away from a crate block they use without a key |
| `hologram.x` / `y` / `z` | `0.0` | Hologram offset from the default position (centred, one block above) |
| `hologram.animation-speed` | `4` | Ticks between colour steps of hologram lines with MiniMessage `<rainbow>` or `<gradient>`. Paper 1.18.2+. `0` = still. |
| `lag-compensation` | `true` | Below 20 TPS, animation frames come sooner so animations keep their pace. Frames and prize are unchanged. |

## Messages and translations

Player-facing messages are in `plugins/CrateReloaded/messages/core_<locale>.properties`. Edit the file for your
`locale`, or copy one to a new language code and set `locale` to it. Run `/cr reload` afterwards.
