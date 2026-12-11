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
[[Variables]]. Your copy of the file is never overwritten by updates. A key missing from it uses the plugin's built-in text for
your `locale` (then English), so messages added by an update still show up. To change one of those, copy its line
from `core_en.properties` in the jar (or from the repository) into your file.

## Adding a language

1. Copy `core_en.properties` to `core_<code>.properties`.
2. Translate the values, not the keys.
3. Set `locale: <code>` and run `/cr reload`.

Translations are welcome as pull requests to
[APonder-Dev/CrateReloaded](https://github.com/APonder-Dev/CrateReloaded) (`bukkit/src/main/resources/messages/`).
Keep keys and placeholders such as `{p}` and `{crate}` unchanged, and add a new key to every language file.
If you'd rather not make a pull request, report a wrong or missing message with the
[translation form](https://github.com/APonder-Dev/CrateReloaded/issues/new?template=translation.yml).
