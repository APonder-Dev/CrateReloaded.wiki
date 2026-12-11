# Contributing and reporting issues

How to get help, report a problem, and what happens after you do. The full guide for code changes is
[CONTRIBUTING.md](https://github.com/APonder-Dev/CrateReloaded/blob/main/CONTRIBUTING.md) in the repository.

## Where things go

| You want to... | Go to |
|---|---|
| Get help with setup, config or permissions | [Discussions Q&A](https://github.com/APonder-Dev/CrateReloaded/discussions/categories/q-a) |
| Suggest an early idea | [Discussions Ideas](https://github.com/APonder-Dev/CrateReloaded/discussions/categories/ideas) |
| Report a bug | [Bug report](https://github.com/APonder-Dev/CrateReloaded/issues/new?template=bug_report.yml) |
| Report that the plugin won't start, or clashes with a server version or another plugin | [Compatibility report](https://github.com/APonder-Dev/CrateReloaded/issues/new?template=compatibility.yml) |
| Request a feature you can describe in detail | [Feature request](https://github.com/APonder-Dev/CrateReloaded/issues/new?template=feature_request.yml) |
| Fix a message in one of the bundled languages | [Translation](https://github.com/APonder-Dev/CrateReloaded/issues/new?template=translation.yml), or a pull request (see [[Translating]]) |
| Report a security problem, such as a way to duplicate rewards or skip a permission | [Private security report](https://github.com/APonder-Dev/CrateReloaded/security/advisories/new). Never post these in a public issue. |

Before opening an issue, check [[FAQ and Troubleshooting]] and [[Compatibility]], and search the
[existing issues](https://github.com/APonder-Dev/CrateReloaded/issues?q=is%3Aissue).

A good report includes the jar name (or `/cr version`), the output of `/version`, the crate config involved and the
full error from `logs/latest.log`. For a long log, upload it to [mclo.gs](https://mclo.gs) and paste the link.

## What happens to an issue

1. **New:** it gets `needs triage`, plus `area:` and `platform:` labels from your answers in the form.
2. **Questions back:** if more information is needed, the issue gets `needs info`. Replying puts it back in triage.
   Without a reply it gets a reminder after 10 days and is closed after 14. Reply any time and it reopens.
3. **Confirmed:** `confirmed` means the bug was reproduced or the feature accepted. `in progress` means someone is
   working on it, and `blocked` means it waits on something outside the project, such as a server release.
4. **Fixed:** the issue gets `awaiting feedback` and **stays open**. Try the fix (usually in the next
   [release](https://github.com/APonder-Dev/CrateReloaded/releases)) and reply whether it works. The issue is closed
   once you confirm it, not before.

Issues marked `good first issue` or `help wanted` are open for pull requests from anyone.

## Sending a pull request

1. Fork the repository and branch off `main`. Comment on the issue first for anything large.
2. Keep each pull request to one fix or feature, with tests for what you changed.
3. Format with `mvn -pl bukkit,common,nms spotless:apply` and make sure `mvn verify` passes.
   [[Building from Source]] covers the build in detail.
4. Add a line under `## [Unreleased]` in `CHANGELOG.md` for anything a server owner would notice.
5. Link the issue with `Refs #123`. Don't use `Fixes #123` or `Closes #123`: the issue stays open until the reporter
   confirms the fix.

Pull requests are labelled automatically by the files they change, and CI must pass before one is merged. A job that
fails while downloading (`429 Too Many Requests` or `Could not resolve`) is a network hiccup, not your change: re-run
it. See [Building from Source](https://github.com/APonder-Dev/CrateReloaded/wiki/Building-from-Source#downloads-and-rate-limits).
Contributions are published under the [GNU GPL v3](https://github.com/APonder-Dev/CrateReloaded/blob/main/LICENSE).

## Other ways to help

- Answer questions in [Discussions](https://github.com/APonder-Dev/CrateReloaded/discussions).
- Test new releases on your server version and report what works in a
  [compatibility report](https://github.com/APonder-Dev/CrateReloaded/issues/new?template=compatibility.yml).
- Translate or fix messages: see [[Translating]].
- Support development through [GitHub Sponsors](https://github.com/sponsors/APonder-Dev).

Everyone taking part follows the
[code of conduct](https://github.com/APonder-Dev/CrateReloaded/blob/main/CODE_OF_CONDUCT.md).
