# Screenshots

Recorded on CrateReloaded 2.4.2 with Paper 26.3 and DecentHolograms, using the bundled example crates. Older
screenshots from the original plugin are [further down](#from-the-original-plugin).

## Animations

Set with `animation:` on a key crate. All animations are listed under
[Animations](https://github.com/APonder-Dev/CrateReloaded/wiki/Crates#animations).

### CSGO

`animation: CSGO`

![CSGO animation](images/anim-csgo.gif)

### CSGO reverse

`animation: CSGO_REVERSE`

![CSGO reverse animation](images/anim-csgo-reverse.gif)

### Roulette

`animation: ROULETTE`

![Roulette animation](images/anim-roulette.gif)

### Rectangle

`animation: RECTANGLE`

![Rectangle animation](images/anim-rectangle.gif)

### Rectangle reverse

`animation: RECTANGLE_REVERSE`

![Rectangle reverse animation](images/anim-rectangle-reverse.gif)

### Heart

`animation: HEART`

![Heart animation](images/anim-heart.gif)

### Random ending

`animation: CSGO` with `end-animation: 'RANDOM'`: once the row stops, random glass panes keep changing around the
prize for a few seconds before the menu closes. The default, `BLANK`, holds the prize briefly and closes.

![CSGO animation with the random ending](images/anim-random-ending.gif)

### Instant

`animation: 'none'`: the reward is given as soon as the crate opens. This crate also asks for confirmation first.

![Instant opening after the confirmation menu](images/anim-instant.gif)

## Menus

### Preview

Left-click a key crate to see its rewards. This crate adds a line to every reward with `preview.lore` and a "How to
get keys" book button with `preview.buttons`. See [Preview](https://github.com/APonder-Dev/CrateReloaded/wiki/Crates#preview).

![Preview menu](images/menu-preview.png)

### Confirmation

With `confirmation.enabled: true`, right-clicking the crate opens this menu first. *Yes* opens the crate and *No*
closes the menu; `accept-button` and `decline-button` set the two items. See
[Crates](https://github.com/APonder-Dev/CrateReloaded/wiki/Crates).

> [!NOTE]
> In 2.4.2 this setting is ignored and the crate opens straight away. It works from the next release.

![Confirmation menu](images/menu-confirmation.png)

### Claims

Rewards that don't fit in the inventory wait in `/crate claim`. See [[Claims]].

![Claim menu](images/claim-menu.png)

### Reward editor

`/crate edit <crate>`: click a reward to change its chance, click an item in your inventory to add it, then *Save*.
See [In-game editor](https://github.com/APonder-Dev/CrateReloaded/wiki/Rewards#in-game-editor).

![In-game reward editor](images/editor.gif)

## Effects

### Particles

Each crate can have its own particle effect around its block. These three use `Sphere`, `Tornado` and `Helix`. See
[[Effects]] and [[Effect Classes]].

![Particle effects on three crates](images/effect-particles.gif)

### Jackpot

An effect with `category: PRIZE` plays only when a reward with `win-effect:(key)` is won. Here a firework goes off
when the jackpot is won. See [[Effects]].

![Jackpot firework](images/effect-jackpot.gif)

### Animated hologram

Hologram lines with `<rainbow>` or `<gradient>` animate on Paper 1.18.2+.

![Rainbow and gradient hologram](images/hologram-animated.gif)

## Other crate types

### Mystery crate

`type: MYSTERY`: click with the item in hand to open it. See
[Crate types](https://github.com/APonder-Dev/CrateReloaded/wiki/Crates#crate-types).

![Opening a mystery crate](images/mystery-crate.gif)

### Supply crate

`type: SUPPLY`: place the chest and it fills with rewards.

![Placing a supply crate](images/supply-crate.gif)

## Commands and requirements

### Open cost

`open-cost` makes one opening take several keys, experience levels or money. See
[Open requirements](https://github.com/APonder-Dev/CrateReloaded/wiki/Crates#open-requirements).

![Open cost not met](images/open-cost.png)

### Simulate

`/crate simulate <crate> [openings]` opens a crate many times without giving anything and shows how often each
reward was won.

![Simulate output](images/simulate.png)

## From the original plugin

These screenshots and GIFs are from the original CrateReloaded documentation by Hazebyte
([crate.hazebyte.com](https://crate.hazebyte.com/docs/reference/screenshots)) and are shown here from where they are
hosted on imgur. They were recorded on an older version, so colours and menu details can differ from 2.4.2.

### CSGO

![CSGO animation](https://i.imgur.com/4uohJ6j.gif)

### Roulette

![Roulette animation](https://i.imgur.com/2zRXrYy.gif)

### Instant

No animation: the reward is given when the crate is opened.

![Instant opening](https://i.imgur.com/pGKM4JL.gif)

### Preview

![Preview menu](https://i.imgur.com/1DFMezx.png)

### Confirmation

Shown before a crate is opened when confirmation is on.

![Confirmation menu](https://i.imgur.com/aEBwo1V.png)

### Particles

![Particle effect](https://i.imgur.com/kpLXuaq.png)
