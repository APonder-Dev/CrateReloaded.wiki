# Developer API

CrateReloadedAPI (`api/` module, MIT) lets other plugins read crates, give crates, manage claims and listen to
crate events.

## Dependency

There is no public Maven repository for this fork yet, and the old `m2.hazebyte.com` is offline. Install the API
locally from the source tree:

```bash
mvn -pl api install
```

```xml
<dependency>
  <groupId>com.hazebyte</groupId>
  <artifactId>CrateReloadedAPI</artifactId>
  <version>2.2.1</version>
  <scope>provided</scope>
</dependency>
```

In `plugin.yml`, add `softdepend: [CrateReloaded]` (or `depend`).

## Entry points

```java
CrateRegistrar crates = CrateAPI.getCrateRegistrar();
Crate crate = crates.getCrate("FoodKey");          // by internal name
Crate held = crates.getCrate(player.getInventory().getItemInMainHand()); // by key / crate item
boolean isKey = crates.isCrate(someItem);

ClaimRegistrar claims = CrateAPI.getClaimRegistrar();
claims.addClaim(offlinePlayer, crate, 1);           // give a crate into the player's claims
claims.getClaims(offlinePlayer).thenAccept(list -> { /* ... */ });
```

Claim methods return `CompletableFuture`s; storage runs on its own thread. Don't block the main thread on them.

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
| `CratePushbackEvent` | A player is pushed back from a crate block | yes |
| `PluginReadyEvent` | CrateReloaded has finished loading crates | — |

Javadoc for the original API: [hazebyte.github.io/CrateReloadedAPI](https://hazebyte.github.io/CrateReloadedAPI/).
