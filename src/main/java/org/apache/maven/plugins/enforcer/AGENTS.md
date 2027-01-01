# AGENTS.md — `src/main/java/org/apache/maven/plugins/enforcer`

Custom Maven Enforcer rules that check file content and glob matches. The package name lets Maven map plugin configuration to these rule classes.

| File | Purpose |
| --- | --- |
| `RequireFilesContent.java` | Rule class `RequireFilesContent`. For each `files` entry, passes if some line contains `content`. Null entries pass only with `allowNulls`; else `file.getAbsolutePath()` throws `NullPointerException`. Failures are joined as `<path> : <message>`. A multi-line `content` never matches: the check is per line. `Result.fail` javadoc says "Creates successful result object". |
| `RequireGlobMatches.java` | Rule class `RequireGlobMatches`. For each `globs` entry, walks `location` and passes if a relative path matches the `glob:` PathMatcher. `location` is not null-checked. `allowNulls` is declared but never read. `visitFileFailed` swallows errors. `getCacheId` returns `"0"`. |
| `package-info.java` | Package javadoc only. Explains that the package name lets Maven map rule configuration without an `implementation` attribute. |
