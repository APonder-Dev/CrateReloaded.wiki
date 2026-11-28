# Upgrading to 2.4

2.4.0 reads the same `config.yml`, crate files (`crates/*.yml`), block locations and claim files as 2.3.x. **Nothing is
rewritten on upgrade.** Steps:

1. Back up `plugins/CrateReloaded/`.
2. Replace the old jar with the 2.4.0 jar for your Minecraft version ([[Installation]]).
3. Start the server and read the log for CrateReloaded warnings.

## Behaviour you may notice

| Change | What to do |
|---|---|
| The preview menu title now comes from `crate.menu` (documented, shipped in `config.yml`). 2.3.x read an undocumented `crate.name` key and ignored `crate.menu`. | Check the preview title. `crate.name` is still honoured if `crate.menu` is absent. |
| A player who leaves during an animation gets the prize as a **claim** (`/cr claim`) instead of losing it. | Nothing. Players are told about the claim when they join. |
| `/cr give all <crate> [n] offline` now delivers to each online player's claims. `offline` used to be ignored. | Use `online` (the default) for direct delivery. |
| Unstackable rewards (totems, armour, shulker boxes) are given one per slot. | Nothing. |
| `{month}` is 1–12. 2.3.x printed 0–11. | Adjust any message that worked around it. |
| HolographicDisplays support is gone. If `hologram-plugin` still names it (or any plugin that isn't installed), an installed DecentHolograms, FancyHolograms or CMI is used and a warning is logged. | Set `hologram-plugin` to the one you use, or `none`. |
| Item flag `HIDE_POTION_EFFECTS` is named `HIDE_ADDITIONAL_TOOLTIP` on 1.20.5+. Unknown flags are skipped. | Update `flag:` values, or use `hide:true`. |

## New optional settings

| Key | Default | Meaning |
|---|---|---|
| `crate.hotbar` | `false` | Allow moving crate items with hotbar number keys |
| `crate.private-sounds` | `false` | Crate sounds are heard only by the player opening the crate |

You don't need to add them; missing keys use the default without a warning.

## Old claims

Claims written by 2.3.8 contain extra item data the parser now ignores safely, so they can be claimed again
(#600). A claim that can't be read at all stays in `plugins/CrateReloaded/claim/<uuid>.yml` with a warning
in the log. It is never deleted.

## Full list

See [CHANGELOG.md](https://github.com/APonder-Dev/CrateReloaded/blob/main/CHANGELOG.md).
