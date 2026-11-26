# Translating

Player-facing messages live in `plugins/CrateReloaded/messages/core_<code>.properties`. Choose the language with
`locale` in `config.yml` (default `en`), then `/cr reload`.

| Language | `locale` |
|---|---|
| English | `en` |
| German | `de` |
| Spanish | `es` |
| French | `fr` |
| Italian | `it` |
| Russian | `rf` |
| Vietnamese | `vn` |
| Chinese (Simplified) | `zhs` |

## Changing messages

Edit the file for your `locale`. Messages support `&` colour codes, `{#rrggbb}` hex colours and the
[[Variables]]. A key missing from the file is shown as its key name, so keep every key when editing.

## Adding a language

1. Copy `core_en.properties` to `core_<code>.properties`.
2. Translate the values, not the keys.
3. Set `locale: <code>` and run `/cr reload`.

Translations are welcome as pull requests to
[APonder-Dev/CrateReloaded](https://github.com/APonder-Dev/CrateReloaded) (`bukkit/src/main/resources/messages/`).
