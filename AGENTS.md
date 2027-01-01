# Enforcer Checkfile Rules - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/enforcer-checkfile-rules
**License:** Apache License 2.0
**Java Version:** 21
**Build System:** Maven 3.9.4 with Maven Wrapper (`./mvnw`)

1. Provides custom rules for the Maven Enforcer Plugin that validate file contents and file existence via glob patterns.
2. Ships two rules: `RequireFilesContent` (checks files contain a specific string) and `RequireGlobMatches` (checks glob patterns match files).
3. Rules are auto-discovered by Maven through the `org.apache.maven.plugins.enforcer` package convention — no explicit `implementation` attribute needed in user configuration.
4. Tested exclusively through Maven Invoker integration tests (no unit tests).

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
enforcer-checkfile-rules/
├── pom.xml                          # Single-module Maven build (CI-friendly ${revision} versioning)
├── mvnw / mvnw.cmd                  # Maven Wrapper scripts
├── src/
│   ├── main/java/org/apache/maven/plugins/enforcer/
│   │   ├── RequireFilesContent.java # Rule: file content checking
│   │   ├── RequireGlobMatches.java  # Rule: glob pattern matching
│   │   └── package-info.java        # Package docs (explains naming convention)
│   └── it/                          # Integration test scenarios (maven-invoker-plugin)
│       ├── settings.xml             # Shared invoker settings
│       ├── RequireFilesContent/     # 4 test scenarios
│       └── RequireGlobMatches/      # 2 test scenarios
├── .github/                         # Issue templates, CI flow docs
├── .vscode/                         # VS Code settings
├── .zed/                            # Zed editor settings
└── logback-test.xml                 # Test logging config
```

## Core Modules

This is a single-module project (no Maven submodules).

| Component | Type | Purpose |
|-----------|------|---------|
| `RequireFilesContent` | Enforcer Rule | Reads files line-by-line and checks each line with `String.contains(content)`. Supports `allowNulls` to skip null file entries. |
| `RequireGlobMatches` | Enforcer Rule | Walks a directory tree using `Files.walkFileTree` and matches relative paths against `java.nio.file.PathMatcher` glob patterns. |
| `Result` (inner class) | Value Object | Shared pattern in both rules — encapsulates success/failure with error message. Duplicated in each rule class (not extracted). |

## Technology Stack

### Core Technologies
- **Maven Enforcer API** 3.3.0 (`enforcer-api`, `enforcer-rules`) — base classes and plugin integration
- **Maven Core** 3.8.3 (`maven-core`, `maven-artifact`, `maven-plugin-api`) — Maven project model access
- **Guava** 14.0.1 — utility library
- **commons-lang** 2.3 — string utilities
- **Java NIO** (`PathMatcher`, `Files.walkFileTree`) — glob matching in `RequireGlobMatches`

### Build & Quality
- **Maven 3.9.4** with Maven Wrapper
- **JaCoCo** 0.8.16 — code coverage
- **maven-invoker-plugin** 3.6.0 — integration testing
- **flatten-maven-plugin** 1.3.0 — CI-friendly `${revision}` versioning
- **SLF4J** 2.0.16 + **Logback** 1.5.12 — logging (provided scope)

## Build Commands

```bash
# Full build with integration tests
./mvnw clean install

# Compile only
./mvnw compile

# Run integration tests only
./mvnw invoker:install invoker:run

# Skip tests
./mvnw clean install -DskipTests

# Set custom version
./mvnw clean install -Drevision=1.2.3
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `sign-artifacts` | Signs artifacts using `sign-maven-plugin` for release publishing |
| `release-dummy` | Deploys to local `/tmp/` directory for testing release flow |
| `release-judong` | Deploys to Judong Nexus snapshot repository |
| `release-central` | Deploys to Maven Central via Sonatype OSSRH with auto-release |
| `generate-github-asciidoc-diagrams` | Generates PNG diagrams from AsciiDoc using PlantUML |
| `update-source-code-license` | Updates EPL v2 license headers on source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Build configuration; uses `${revision}` for CI-friendly versioning |
| `logback-test.xml` | Logging configuration for test execution |
| `src/it/settings.xml` | Maven settings used by invoker integration tests |
| `src/it/*/invoker.properties` | Per-scenario config declaring expected build result (`invoker.buildResult`) |

## Development Environment

**Required:**
- Java 21 JDK
- Maven 3.9.4+ (or use included `./mvnw`)

**Package naming convention:** Rules must be in the `org.apache.maven.plugins.enforcer` package so Maven Enforcer discovers them by simple class name without requiring an `implementation` attribute in user configuration.

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** CI-friendly `${revision}` property (default `1.0.0-SNAPSHOT`), resolved by `flatten-maven-plugin`
- **Branch naming:** `feature/JNG-NUMBER_short_summary` for features, `bugfix/` for fixes
- **Rule:** Every commit must reference a JIRA ticket (e.g., `JNG-xxx`)

## Important Notes

1. There are no unit tests — all testing is done through `maven-invoker-plugin` integration tests in `src/it/`.
2. Both rule classes contain a duplicated inner `Result` class. This is intentional (keeps each rule self-contained).
3. The `org.apache.maven.plugins.enforcer` package name is required for Maven Enforcer auto-discovery. Do not change it.
4. `RequireFilesContent` uses classic `BufferedReader`/`FileReader` (not NIO), while `RequireGlobMatches` uses `java.nio.file` APIs.
5. Always use `./mvnw` instead of a system-installed `mvn` to ensure consistent Maven version.

## Related Documentation

- [README.md](README.md) — Usage examples and rule reference
- [CONTRIBUTING.md](CONTRIBUTING.md) — Contribution guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — CI/CD pipeline and branching strategy

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
