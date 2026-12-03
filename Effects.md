# Effects

Particles and sounds are configured per crate under `effect:`, using the bundled
[EffectLib](https://github.com/elBukkit/EffectLib). Each numbered entry is one effect:

```yaml
effect:
  1:
    class: Original      # what it looks like
    category: PERSISTENT # when it runs
  2:
    class: Sound
    category: OPEN
    sound: ENTITY_BAT_TAKEOFF
  3:
    class: Firework
    category: END
```

## Category: when it runs

| `category` | Runs |
|---|---|
| `PERSISTENT` | Continuously at every block the crate is bound to |
| `OPEN` | When the crate is opened |
| `ANIMATION` | On every step of an animation |
| `END` | When an animation finishes |
| `REWARD` | When the player receives rewards |
| `PUSHBACK` | When a player is pushed back from a crate block without a key |
| `INSPECT` | When a player previews or inspects a crate |
| `PRIZE` | Only when a reward with `win-effect:(key)` naming this effect is won ([[Rewards]]) |

## Class: what it looks like

`Original` is CrateReloaded's own swirl. Every other class is an EffectLib effect: `Sound`, `Firework`, `Circle`,
`Cloud`, `DiscoBall`, `Donut`, `Sphere`, `Text`, `Helix`, `Heart`, `Line`, `Star`, `Tornado`, `Vortex`, `Wave`,
and others. Each class accepts EffectLib's own parameters, written in the same section as `class`:

```yaml
  4:
    class: Circle
    category: PERSISTENT
    particle: FLAME
    radius: 1.2
    particles: 30
```

Per-class parameters and defaults: [[Effect Classes]]. Common keys: `particle`, `particleCount`, `particleSize`, `visibleRange`, `relativeOffset: "x,y,z"`, `yawOffset`,
`pitchOffset`. See EffectLib's effect classes for the full parameter list of each.

Particle and sound names are the Bukkit enum names for **your server version** (e.g. `FLAME`,
`ENTITY_PLAYER_LEVELUP`). Names occasionally change between Minecraft versions. If an effect stops working after
an update, check the log for an unknown name.

## Sounds only for the opener

By default everyone nearby hears crate sounds. To play them only to the player opening the crate, set this in
`config.yml`:

```yaml
crate:
  private-sounds: true
```

Particles are not affected.
