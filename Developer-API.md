# Developer API

CrateReloadedAPI (`api/` module, MIT) lets other plugins read crates, give crates, manage claims and listen to
crate events.

## Dependency

The API is published through [JitPack](https://jitpack.io/#APonder-Dev/CrateReloaded). It only needs the server
API at compile time and brings in no other dependencies. Sources and javadoc are published too, so IDEs show the
documentation.

**Maven**

```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
  <groupId>com.github.APonder-Dev</groupId>
  <artifactId>CrateReloaded</artifactId>
  <version>main-SNAPSHOT</version>
  <scope>provided</scope>
</dependency>
```

**Gradle (Kotlin)**

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.APonder-Dev:CrateReloaded:main-SNAPSHOT")
}
```

`main-SNAPSHOT` is the latest `main`. To pin a version, use a release tag from `v2.4.1` on (for example `v2.4.1`), or a
commit hash. The `v2.4.0` tag predates JitPack support. Use `provided` / `compileOnly`: CrateReloaded
already contains the API on the server, so don't shade it into your plugin.

To build it yourself instead, run `mvn -f api/pom.xml install` in the source tree and use
`com.hazebyte:CrateReloadedAPI:2.4.1`.

In `plugin.yml`, add `depend: [CrateReloaded]` (or `softdepend`).

## Entry points

```java
CrateRegistrar crates = CrateAPI.getCrateRegistrar();
Crate crate = crates.getCrate("FoodKey");          // by internal name
Crate held = crates.getCrate(player.getInventory().getItemInMainHand()); // by key / crate item
boolean isKey = crates.isCrate(someItem);

ClaimRegistrar claims = CrateAPI.getClaimRegistrar();
claims.addClaim(offlinePlayer, crate, 1);           // give a crate into the player's claims
claims.getClaims(offlinePlayer).thenAccept(list -> { /* ... */ });

NpcCrateRegistrar npcs = CrateAPI.getNpcCrateRegistrar(); // NPC crates, by NPC unique id (Citizens: npc.getUniqueId())
npcs.setCrate(npc.getUniqueId(), crate);            // key crates only; saved to npcs.yml
List<Crate> onNpc = npcs.getCrates(npc.getUniqueId());
boolean clickable = npcs.isAvailable();             // false while Citizens isn't installed
```

Claim methods return `CompletableFuture`s; storage runs on its own thread. Don't block the main thread on them.

## Custom reward tags

Add your own reward tag, for example `points:(25)`:

```java
@Override
public void onEnable() {
    RewardTags.register(this, "points", (player, reward, values) -> {
        int points = Integer.parseInt(values.get(0));   // values are split on commas
        myPoints.add(player, points);
    });
}
```

The handler runs on the main thread when a player receives a reward with the tag, on opening or when claiming it
later. Crates may load before your plugin: unknown tags are kept on the reward, so registering in `onEnable` is
enough. Tag names are letters, digits, `_` and `-`, and can't be a built-in tag. Your tags are removed when your
plugin is disabled. `Reward#getCustomTags()` returns the custom tags of a reward.

## Events

| Event | Fired when | Cancellable |
|---|---|---|
| `CrateGiveEvent` | A crate is given (once per player for `give all`) | yes |
| `CrateInteractEvent` | A player interacts with a crate item or block | yes |
| `CrateRewardEvent` | Rewards are about to be given | yes |
| `ClaimEvent` | A claim is about to be redeemed | yes |
| `ClaimGiveEvent` | A reward is turned into a claim (e.g. after an interrupted animation) | yes, cancelling suppresses the notification message |
| `CrateSetEvent` / `CrateRemoveEvent` | A crate is bound to / unbound from a block | yes |
| `CratePlaceEvent` | A supply crate is placed | yes |
| `CrateNpcInteractEvent` | A player clicks an NPC that has crates, before it opens or previews | yes |
| `CratePushbackEvent` | A player is pushed back from a crate block | yes |
| `PluginReadyEvent` | CrateReloaded has finished loading crates | — |

Javadoc for the original API: [hazebyte.github.io/CrateReloadedAPI](https://hazebyte.github.io/CrateReloadedAPI/).
