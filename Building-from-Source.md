# Building from Source

```bash
git clone https://github.com/APonder-Dev/CrateReloaded.git
cd CrateReloaded
```

## Requirements

- Maven 3.9+
- JDK 25 (the jar is Java 8 bytecode; its FancyHolograms support is compiled for Java 21)
- Python 3 for the checks below (optional)

## Build the jar

```bash
mvn -Puniversal package
```

Output: `bukkit/target/CrateReloaded-<version>.jar`, for Minecraft 1.8.8 - 26.x. It is compiled against the Paper
1.20.1 API with Java 8 bytecode; code for APIs that changed between versions lives in
`bukkit/src/main/java/com/hazebyte/crate/cratereloaded/compat` and is chosen at runtime.

Check that the jar, bundled libraries included, loads on Java 8 (the FancyHolograms classes are only loaded on
Java 21+):

```bash
python3 scripts/check-bytecode.py bukkit/target/CrateReloaded-2.4.3.jar 8 --allow com/hazebyte/crate/cratereloaded/provider/holographic/fancy/
```

## Tests

The plugin's tests need MockBukkit, which exists for 1.21+ only. After `mvn -Puniversal install`, run them with the
universal jar's classes on the 1.21.11 and 26.3 APIs:

```bash
scripts/cross-version-test.sh mc121 1.21.11-R0.1-SNAPSHOT -Deffectlib.paper.api.version=1.21.11-R0.1-SNAPSHOT  # JDK 21
scripts/cross-version-test.sh mc26 26.3.build.249-stable                                                       # JDK 25
```

Older versions are covered by the API scan: every server-API reference in the jar is checked against one
version's API, and one it lacks fails unless it is listed in `scripts/api-scan-allow.txt` with the reason it is
safe (it only runs after a version check):

```bash
scripts/api-classpath.sh org.spigotmc:spigot-api:1.8.8-R0.1-SNAPSHOT target/api-scan/cp-1.8.8.txt
python3 scripts/api-scan.py bukkit/target/CrateReloaded-2.4.3.jar target/api-scan/cp-1.8.8.txt 1.8.8 scripts/api-scan-allow.txt
```

The `mc26`, `mc121` and `mc120` profiles (JDK 25, 21, 17) still build the older per-version jars and run their own
test suites.

## Formatting

```bash
mvn -pl bukkit,common,nms spotless:check   # the same check CI runs
mvn -pl bukkit,common,nms spotless:apply   # fix
```

## Continuous integration

Every push and pull request runs the lint, the `mc26`, `mc121` and `mc120` test suites, and the universal jar job
(build, Java 8 bytecode check, tests on the 1.21.11 and 26.3 APIs, and the API scan against Spigot and Paper from
1.8.8 to 26.3). Releases are only made from commits where all of them pass. To send a change, see [[Contributing]].

Each job keeps its own Maven cache, saved only when the job passes, so a normal run downloads almost nothing. A
change to any `pom.xml` starts the caches over: the next run downloads everything once (a few minutes per job).
With the caches, every job finishes in under 2.5 minutes. Dependabot keeps the GitHub Actions used by the
workflows up to date with a monthly pull request.

### Downloads and rate limits

Maven Central sometimes answers busy CI machines with **429 Too Many Requests**. Two settings in the repository
keep builds going:

- `pom.xml` lists Maven Central before the Minecraft plugin repositories, so most files are found on the first try.
  This halves a build without a cache.
- `.mvn/maven.config` makes Maven retry a failed download up to 6 times, waiting 10 seconds and more between tries
  (or as long as the server asks), on `429` and `503` answers. It applies to every build, local or in CI.
- CI runs the formatter check by its full plugin name (`com.diffplug.spotless:spotless-maven-plugin:check`), which
  skips Maven's daily plugin-list lookups on Maven Central. `spotless:check` runs the same check locally.

If a CI job still fails with `Could not transfer artifact ... 429` or `Could not resolve` for a Maven plugin, nothing
is wrong with the change: re-run the failed job. The same applies to a local build on a slow connection.

## Where version-specific code goes

The jar is compiled against the Paper 1.20.1 API and runs on 1.8.8 - 26.x. Differences live in
`bukkit/src/main/java/com/hazebyte/crate/cratereloaded/compat`. Look things up by `minecraft:` key or by
capability detection rather than by Bukkit constant names, which change between versions.
