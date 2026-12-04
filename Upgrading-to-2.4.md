# Upgrading to 2.4

2.4.x (2.4.0, 2.4.1 and 2.4.2) reads the same `config.yml`, crate files (`crates/*.yml`), block locations and claim
files as 2.3.x. **Nothing is rewritten on upgrade.** This page covers upgrading from 2.3.x and between 2.4 releases.
Steps:

1. Back up `plugins/CrateReloaded/`.
2. Replace the old jar with `CrateReloaded-2.4.2.jar`, the one jar for every Minecraft version ([[Installation]]).
   Remove 2.4.0 jars ending in `-mc26`, `-mc121` or `-mc120`.
3. Start the server and read the log for CrateReloaded warnings.

## Behaviour you may notice

From 2.3.x to 2.4.0 and 2.4.1:

| Change | What to do |
|---|---|
| The preview menu title now comes from `crate.menu` (documented, shipped in `config.yml`). 2.3.x read an undocumented `crate.name` key and ignored `crate.menu`. | Check the preview title. `crate.name` is still honoured if `crate.menu` is absent. |
| A player who leaves during an animation gets the prize as a **claim** (`/cr claim`) instead of losing it. | Nothing. Players are told about the claim when they join. |
| `/cr give all <crate> [n] offline` now delivers to each online player's claims. `offline` used to be ignored. | Use `online` (the default) for direct delivery. |
| Unstackable rewards (totems, armour, shulker boxes) are given one per slot. | Nothing. |
| `{month}` is 1–12. 2.3.x printed 0–11. | Adjust any message that worked around it. |
| 2.4.0 dropped HolographicDisplays; 2.4.1 supports it again (2.x and 3.x). If `hologram-plugin` names a plugin that isn't installed, an installed supported one is used and a warning is logged. | Set `hologram-plugin` to the one you use, or `none`. |
| Item flag `HIDE_POTION_EFFECTS` is named `HIDE_ADDITIONAL_TOOLTIP` on 1.20.5+. Unknown flags are skipped. | Update `flag:` values, or use `hide:true`. |

New in 2.4.2:

| Change | What to do |
|---|---|
| Animations keep their pace when the server is below 20 TPS: frames come sooner. The frames and the prize are unchanged. | Nothing. To get the old timing, set `crate.lag-compensation: false`. |
| A key shared by several crates opens the crate set on the clicked block. Before, it opened the first matching crate. | Nothing. |
| `{item}` in `message.broadcast` names every reward of the opening, not only the first. | Check broadcasts for crates that give several rewards at once. |
| On Paper 1.18.2+, MiniMessage tags such as `<red>` or `<gradient:red:gold>` in crate text are now formatted. | Check text that contains `<...>` on purpose. |
| With PlaceholderAPI installed, `%placeholders%` in reward commands, reward items and preview items are now filled in. Before, only messages were. | Check commands that contain `%` on purpose. |
| Potions with custom effects are named after their first effect instead of "Water Bottle". | Nothing. |
| `/cr open <player> <crate>` works for an offline player, who gets the rewards as a claim. | Nothing. |
| `/cr remove` works without a crate name. | Nothing. |
| On Folia, crate particle effects (EffectLib) are off, with one log line. | Nothing; sounds still play. |
| New permissions: `cr.edit` and `cr.simulate` (ops by default), `cr.toggle` (everyone by default). | To stop players hiding broadcasts, negate `cr.toggle` in your permissions plugin. |

## New optional settings

| Key | Default | Meaning |
|---|---|---|
| `crate.hotbar` | `false` | Allow moving crate items with hotbar number keys |
| `crate.private-sounds` | `false` | Crate sounds are heard only by the player opening the crate |
| `crate.lag-compensation` | `true` | Animations keep their pace below 20 TPS (2.4.2) |
| `crate.hologram.animation-speed` | `4` | Ticks between colour steps of `<rainbow>` and `<gradient>` hologram lines; `0` = still (2.4.2) |
| `message-cooldown` | `0` | Seconds before the same "need a key" or "inventory full" message is sent again; `0` = every time (2.4.2) |
| `give-console-output` | `all` | What `/cr give` tells the console: `all`, `failures` or `none` (2.4.2) |
| `claim.storage.type` | `yaml` | Where claims are kept: `yaml`, `sqlite` or `mysql`. Existing YAML claims are not moved. See [[Claims]] (2.4.2) |

You don't need to add them; missing keys use the default without a warning. An existing `config.yml` is never
overwritten, so copy any you want from the bundled `config.yml` ([[Configuration]]).

2.4.2 also adds optional crate settings: `open-permission`, `open-cost`, `preview.lore`, `preview.buttons` and
`preview.hide-unavailable` ([[Crates]]), and the reward tags `require-permission:()` and `win-effect:()`
([[Rewards]]). Crates without them work as before.

## Old claims

Claims written by 2.3.8 contain extra item data the parser now ignores safely, so they can be claimed again
(#600). A claim that can't be read at all stays in `plugins/CrateReloaded/claim/<uuid>.yml` with a warning
in the log. It is never deleted.

## Full list

See [CHANGELOG.md](https://github.com/APonder-Dev/CrateReloaded/blob/main/CHANGELOG.md).
