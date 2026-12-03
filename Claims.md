# Claims

A **claim** is a reward or crate held for a player until they collect it with `/cr claim`. Claims are stored
per player in `plugins/CrateReloaded/claim/<player-uuid>.yml` and survive restarts.

## When rewards go to claims

| Situation | Result |
|---|---|
| Inventory full when a reward is given | Leftover items become a claim (if `claim.enable: true`; otherwise they drop on the ground) |
| `/cr give to <player> <crate> [n] offline` | The crate goes to that player's claims, online or not |
| `/cr give all <crate> [n] offline` | The crate goes to the claims of every online player |
| Player disconnects or is kicked during an animation | The prize becomes a claim |
| Plugin is reloaded or disabled during an animation | Online players get the prize directly when claims are off; otherwise it becomes a claim |
| Server crashes during an animation | The prize was saved as a claim before the animation started, so it's still there after the restart |
| Player disconnects in the moment between opening an instant crate and its delivery | The rewards become a claim |

A prize is paid **exactly once**, and it is the reward the animation lands on: leaving after seeing the result
gives the same reward as a claim, never a different one. If a player quits mid-animation and rejoins before it
would have ended, they keep the single claim and get no second reward. A claim can't be redeemed while its own animation is still
running.

## Collecting

- `/cr claim`: opens the claim menu. Click an entry to collect it.
- `/cr claim all`: collects everything that fits, up to `claim.limit`. Each claim is removed only after it was
  paid; one that can't be paid right now (inventory full, or refused by another plugin) stays in `/cr claim`.
- A claim is never paid twice, even if it is open in two menus at once.
- Players with claims are reminded on join (`claim.reminder.join`) and every `claim.reminder.period` seconds
  (`claim.reminder.timer`).

## Settings (`config.yml`)

```yaml
claim:
  enable: true
  limit: 15
  menu: 'Claim Rewards!'
  reminder:
    join: true
    timer: true
    period: 900
  format:
    item:
      - '{lore}'
      - '&7Number of Rewards: &6{number}'
      - '&7Received on {date}'
    item-success: '&a&lClaimed!'
```

`{lore}` inserts the reward's own lore. `{date}` uses `date-format` and `timezone`.

### Storage

```yaml
claim:
  storage:
    type: yaml        # yaml, sqlite or mysql
    table: cratereloaded_claims
    mysql:
      host: localhost
      port: 3306
      database: minecraft
      username: root
      password: ''
      properties: 'useSSL=false&characterEncoding=utf8'
```

- `yaml` (default): one file per player in `plugins/CrateReloaded/claims/`.
- `sqlite`: one file, `claims.db`.
- `mysql`: a database several servers can share, so a claim made on one server can be collected on another.

A change takes effect on restart. Existing YAML claims are not moved to the database. If the database can't be
reached, the plugin logs a warning and keeps claims in YAML.

## Reliability notes

- All claim reads and writes run in order on one dedicated thread, and are flushed to disk when the plugin
  stops.
- A claim whose rewards can't be read (for example an item name from a newer or older version) is **kept on disk**
  and a warning names it. It is never deleted automatically.
- Claims written by 2.3.8, which contain extra item data, are read correctly again.
- A player's claim file is held in memory only while it's in use: it's dropped when they leave, and files read
  for offline players (offline gives, plugins viewing someone's claims) are dropped within five minutes.
- Claims of offline players can be read, for example by a plugin that shows another player's claims. They used
  to fail with "Unable to parse claim data" until the owner came online.
