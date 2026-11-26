# Building from Source

```bash
git clone https://github.com/APonder-Dev/CrateReloaded.git
cd CrateReloaded
git checkout modernization
```

## Requirements

- Maven 3.9+
- JDK 25, 21 and 17 to build all three jars (JDK 25 alone builds `mc26`)
- Python 3, for the bytecode check

## All jars

```bash
./build.sh            # Linux / macOS / Git Bash  -> dist/
build.bat             # Windows (needs Git for Windows)
./build.sh mc121      # one family only
```

The script finds JDKs in the usual install folders. Override with `JAVA25_HOME`, `JAVA21_HOME` and `JAVA17_HOME`.
For each family it:

| Family | Steps |
|---|---|
| `mc26` | Compile check against Paper 26.3 build 261, then build and test against build 249 (the newest MockBukkit supports) |
| `mc121` | Run the tests against the 1.21.11 API, then build the shipped jar against 1.21.1 |
| `mc120` | Build against 1.20.1 on JDK 17 (unit tests only; no MockBukkit exists for 1.20) |

It then runs `scripts/check-bytecode.py`, which fails if any class in the jar, bundled libraries included, needs a
newer Java than the family targets.

## One family with Maven

```bash
mvn clean verify              # mc26
mvn clean package -Pmc121
mvn clean package -Pmc120     # run with JDK 17
```

Output: `bukkit/target/CrateReloaded-<version>-<family>.jar`.

## Formatting

```bash
make lint      # check (Spotless + Palantir Java Format)
make lint-fix  # apply
```

## Where version-specific code goes

Shared code targets the lowest API of each family. Differences live in
`bukkit/src/main/java/com/hazebyte/crate/cratereloaded/compat`. Look things up by `minecraft:` key or by
capability detection rather than by Bukkit constant names, which change between versions.
