# Effect Classes

Parameters for the effect classes most used in crates, read from the bundled EffectLib source (2.4.0).
Write them in the same `effect:` entry as `class` and `category` (see [[Effects]]). Every class also accepts the
common keys listed on [[Effects]]. Particle and sound names are the Bukkit names for your server version.

## Sound

| Key | Type | Default | Meaning |
|---|---|---|---|
| `sound` | CustomSound | | Sound effect to play Format: <soundName>,<volume>,<pitch>,<range> |
| `soundVolume` | float | `100` |  |
| `soundPitch` | float | `1` |  |

## Firework

| Key | Type | Default | Meaning |
|---|---|---|---|
| `color` | Color | `Color.RED` |  |
| `color2` | Color | `Color.ORANGE` |  |
| `color3` | Color | `Color.BLACK` |  |
| `fadeColor` | Color | `Color.BLACK` |  |
| `trail` | boolean | `true` |  |
| `explosions` | int | `1` |  |
| `radius` | double | `0.5` |  |
| `power` | int | `1` |  |

## Circle

| Key | Type | Default | Meaning |
|---|---|---|---|
| `orient` | boolean | `false` | Whether or not to orient to the direction of the source location |
| `angularVelocityX` | double | `Math.PI / 200` | Rotation of the torus |
| `angularVelocityY` | double | `Math.PI / 170` | Turns the circle by this angle each iteration around the y-axis |
| `angularVelocityZ` | double | `Math.PI / 155` | Turns the circle by this angle each iteration around the z-axis |
| `radius` | float | `0.4F` | Radius of circle above head |
| `maxAngle` | double | `Math.PI * 2` | Used to make a partial circle |
| `resetCircle` | boolean | `false` | Start at the same location each step, use this along with maxAngle and wholeCircle to form persistent semicircles |
| `enableRotation` | boolean | `true` | Current step |
| `particles` | int | `20` | Amount of particles per circle |
| `wholeCircle` | boolean | `false` | To make a whole circle each iteration |

## Cloud

| Key | Type | Default | Meaning |
|---|---|---|---|
| `cloudParticle` | Particle | `Particle.CLOUD` | Particle of the cloud |
| `cloudColor` | Color | `null` |  |
| `cloudSpeed` | float | `0` |  |
| `cloudParticles` | int | `50` |  |
| `mainParticle` | Particle | `ParticleUtil.getParticle("DRIP_WATER")` | Particle of the rain/snow |
| `mainParticles` | int | `15` |  |
| `cloudSize` | float | `0.7F` | Size of the cloud |
| `particleRadius` | float | `cloudSize - 0.1F` | Radius of the rain/snow |
| `yOffset` | double | `0.8` | Y-Offset from location |
| `increaseHeight` | boolean | `true` |  |

## DiscoBall

| Key | Type | Default | Meaning |
|---|---|---|---|
| `sphereRadius` | float | `0.6F` | Idea by coco5843 /

import org.bukkit.Color;
import org.bukkit.Location;
import org.bukkit.Particle;
import org.bukkit.util.Vector;

import de.slikey.effectlib.Effect;
import de.slikey.effectlib.EffectType;
import de.slikey.effectlib.EffectManager;
import de.slikey.effectlib.util.ParticleUtil;
import de.slikey.effectlib.util.RandomUtils;

public class DiscoBallEffect extends Effect {

    /   Radius of the sphere |
| `max` | int | `15` | Min and max sizes of the lines |
| `sphereParticle` | Particle | `Particle.FLAME` | Particle of the sphere and of the lines |
| `lineParticle` | Particle | `ParticleUtil.getParticle("REDSTONE")` |  |
| `sphereColor` | Color | `null` |  |
| `lineColor` | Color | `null` |  |
| `maxLines` | int | `7` | Max number of lines |
| `lineParticles` | int | `100` | Max number of particles per line |
| `sphereParticles` | int | `50` |  |
| `direction` | Direction | `Direction.DOWN` | Direction of the lines |

## Donut

| Key | Type | Default | Meaning |
|---|---|---|---|
| `particlesCircle` | int | `10` | Amount of particles inside of a single vertical circle |
| `circles` | int | `36` | Amount of circles to build the torus |
| `radiusDonut` | float | `2` | Radius of the torus |
| `radiusTube` | float | `0.5F` | Radius of the tube (the circles on the outside) |

## Sphere

| Key | Type | Default | Meaning |
|---|---|---|---|
| `radius` | double | `0.6` | Radius of the sphere |
| `yOffset` | double | `0` | Y-Offset of the sphere |
| `particles` | int | `50` | Particles to display |
| `radiusIncrease` | double | `0` | Amount to increase the radius per tick |
| `particleIncrease` | int | `0` |  |

## Text

| Key | Type | Default | Meaning |
|---|---|---|---|
| `text` | String | `"Text"` | Text to display |
| `invert` | boolean | `false` | Invert the text |
| `stepX` | int | `1` | Each stepX pixel will be shown |
| `stepY` | int | `1` | Each stepY pixel will be shown |
| `size` | float | `(float) 1 / 5` | Scale the font down |
| `realtime` | boolean | `false` | Set this only to true if you are working with changing text |
| `font` | Font | | Font to create the Text |

## Helix

| Key | Type | Default | Meaning |
|---|---|---|---|
| `strands` | int | `8` | Amount of strands |
| `particles` | int | `80` | Particles per strand |
| `radius` | float | `10` | Radius of helix |
| `curve` | float | `10` | Factor for the curves |
| `rotation` | double | `Math.PI / 4` | Rotation of the helix (Fraction of PI) |
| `orient` | boolean | `false` | Whether to orient to the direction of the source location |
| `enableRotation` | boolean | `false` | Should it rotate? |
| `angularVelocityX` | double | `Math.PI / 200` | Rotation of the torus |
| `angularVelocityY` | double | `Math.PI / 170` | Turns the helix by this angle each iteration around the y-axis |
| `angularVelocityZ` | double | `Math.PI / 155` | Turns the helix by this angle each iteration around the z-axis |

## Heart

| Key | Type | Default | Meaning |
|---|---|---|---|
| `particles` | int | `50` | Creates a 2D Heart in 3D space |
| `yFactor` | double | `1, xFactor = 1` | Rotation of the heart |
| `factorInnerSpike` | double | `0.8` | Defines the size of the that inner sting (0.8) \/ |
| `compressYFactorTotal` | double | `2` | Compresses the heart along the y axis |
| `compilation` | float | `2F` | Compilation of the heart |

## Line

| Key | Type | Default | Meaning |
|---|---|---|---|
| `isZigZag` | boolean | `false` | Should it do a zig zag? |
| `zigZags` | int | `10` | Number of zig zags in the line |
| `zigZagOffset` | Vector | `new Vector(0, 0.1, 0)` | Direction of zig-zags |
| `zigZagRelativeOffset` | Vector | `new Vector(0, 0, 0)` | Relative direction of zig-zags |
| `particles` | int | `100` | Particles per arc |
| `length` | double | `0` | Length of arc A non-zero value here will use a length instead of the target endpoint |
| `maxLength` | double | `0` | Max length of arc A non-zero value here will use this as the upper bound for the computed length |
| `subEffectAtEnd` | ConfigurationSection | `null` |  |
| `subEffectAtEndCached` | ConfigurationSection | `null` |  |

## Star

| Key | Type | Default | Meaning |
|---|---|---|---|
| `particles` | int | `50` | Particles per spike |
| `spikeHeight` | float | `3.5F` | Height of the spikes in blocks |
| `spikesHalf` | int | `3` | Half amount of spikes |
| `innerRadius` | float | `0.5F` | Inner radius of the star |

## Tornado

| Key | Type | Default | Meaning |
|---|---|---|---|
| `tornadoParticle` | Particle | `Particle.FLAME` | Tornado particle |
| `tornadoColor` | Color | `null` |  |
| `cloudParticle` | Particle | `Particle.CLOUD` | Particle of the cloud |
| `cloudColor` | Color | `null` |  |
| `cloudSpeed` | float | `0` |  |
| `cloudSize` | float | `2.5F` | Size of the cloud |
| `yOffset` | double | `0.8` | Y-Offset from location |
| `tornadoHeight` | float | `5F` | Height of the Tornado |
| `maxTornadoRadius` | float | `5F` | Max radius of the Tornado |
| `showCloud` | boolean | `true` | Should the cloud appear? |
| `showTornado` | boolean | `true` | Should the tornado appear? |
| `distance` | double | `.375d` | Distance between each row |
| `circleParticles` | int | `64` | Number of particles per circle |
| `cloudParticles` | int | `100` | Number of particles in the cloud |
| `circleHeight` | double | `0` | Amount of y-jitter between circle particles |

## Vortex

| Key | Type | Default | Meaning |
|---|---|---|---|
| `radius` | float | `2` | Radius of vortex (2) |
| `radiusGrow` | float | `0.00F` | Radius grow per iteration (0.00) |
| `initRange` | float | `0.0F` | Initial range of the vortex (0.0) |
| `grow` | float | `0.05F` | Growing per iteration (0.05) |
| `radials` | double | `Math.PI / 16` | Radials per iteration (PI / 16) |
| `circles` | int | `3` | Helix-circles per iteration (3) |
| `helixes` | int | `4` | Amount of helices (4) Yay for the typo |

## Wave

| Key | Type | Default | Meaning |
|---|---|---|---|
| `mainParticle` | Particle | |  |
| `cloudParticle` | Particle | `Particle.CLOUD` |  |
| `cloudColor` | Color | `null` |  |
| `velocity` | Vector | `new Vector()` | Velocity of the wave Call velocity.zero() if the wave should be stationary |
| `particlesFront` | int | `10` | Caches the Vectors used to build the wave /
    protected final Collection<Vector> waterCache, cloudCache;

    /   Amount of particles forming the tube |
| `particlesBack` | int | `10` | Amount of particles forming the back |
| `rows` | int | `20` | Rows to build the wave in the width |
| `lengthFront` | float | `1.5F` | The distance from the origin location to the first point of the wave |
| `lengthBack` | float | `3` | The distance from the origin location to the last point of the wave |
| `depthFront` | float | `1` | Depth of the parabola tube |
| `heightBack` | float | `0.5F` | Height of the parabola arc forming the back |
| `height` | float | `2` | Height of the wave in blocks |
| `width` | float | `5` | Width of the wave in blocks |

## Original

CrateReloaded's own swirl around the crate block. It takes only the common keys.
