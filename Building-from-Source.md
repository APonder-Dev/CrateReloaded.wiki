# Building from Source

```bash
git clone https://github.com/APonder-Dev/CrateReloaded.git
cd CrateReloaded
```

## Requirements

- Maven 3.9+
- The JDK for the jar you build: 25 (`mc26`), 21 (`mc121`) or 17 (`mc120`)
- Python 3 for the bytecode check (optional)

## Build a jar

```bash
mvn verify              # mc26, JDK 25, with tests
mvn package -Pmc121     # 1.21 jar, JDK 21
mvn package -Pmc120     # 1.20 jar, JDK 17
```

Output: `bukkit/target/CrateReloaded-<version>-<family>.jar`. Each family (and Paper API version) compiles into its own folders under `target/`, so switching `-P` without
`clean` never reuses classes built for another family.

| Family | Compiled against | Tests |
|---|---|---|
| `mc26` | Paper 26.3 build 249 (the newest MockBukkit supports; also compiles against build 261) | full suite |
| `mc121` | Paper 1.21.1 | full suite, run against the 1.21.11 API (command below) |
| `mc120` | Paper 1.20.1 | unit tests only (no MockBukkit exists for 1.20) |

Run the 1.21 test suite with:

```bash
mvn -Pmc121 verify -Dpaper.api.version=1.21.11-R0.1-SNAPSHOT -Deffectlib.paper.api.version=1.21.11-R0.1-SNAPSHOT
```

Check that a jar, bundled libraries included, loads on its Java version:

```bash
python3 scripts/check-bytecode.py bukkit/target/CrateReloaded-2.4.0-mc121.jar 21
```

## Formatting

```bash
mvn -pl bukkit,common,nms spotless:check   # what CI runs
mvn -pl bukkit,common,nms spotless:apply   # fix
```

## Continuous integration

Every push and pull request runs the lint, the three test suites and the three builds (with the bytecode check).
Releases are only made from commits where all of them pass.

## Where version-specific code goes

Shared code targets the lowest API of each family. Differences live in
`bukkit/src/main/java/com/hazebyte/crate/cratereloaded/compat`. Look things up by `minecraft:` key or by
capability detection rather than by Bukkit constant names, which change between versions.
