# Types, linters and formatters

An agent adds a small helper to the bookmarks repo that extracts the host from each URL in a list. The build passes, the tests pass. Somewhere in the build output there were two lines nobody read:

```
Note: src/bookmarks/Hosts.java uses or overrides a deprecated API.
Note: Recompile with -Xlint:deprecation for details.
```

The helper uses `new URL(String)`, a constructor the JDK deprecated in Java 20 because it accepts malformed URLs too easily. The agent learned it from years of older code. The compiler knew, said so politely, and was ignored by the agent and by you.

Before you spend your attention reviewing, let machines check everything they can. **Formatters, compilers, type checkers, and linters are fast, deterministic, and never tired, and every check they make is one you don't have to.** With an agent producing code quickly, that matters more, not less.

## A ladder of cheap checks

From cheapest to most expensive:

| Check | Catches | Cost |
|---|---|---|
| Formatter | Inconsistent layout, so diffs show only real changes | Milliseconds, no judgment |
| Compiler / type checker | Calls to methods that don't exist, wrong types, missing cases | Seconds |
| Linter / static analysis | Deprecated APIs, raw types, likely null errors, resource leaks, risky patterns | Seconds |
| Tests | Wrong behavior for the cases you wrote down | Seconds to minutes |
| Your review | Wrong decisions, missing cases, design problems | Your time and focus |

Each rung catches things the ones below can't, so your review is left for what only a person can judge. And each rung is feedback the [agent loop](info:the-agent-loop) can use on its own, if the command is in the [context file](info:context-files) and its failures are loud.

## Make warnings loud

The `Note:` lines above are the compiler being quiet on purpose: `javac` only summarizes some warnings unless you ask for details. Ask for all of them, and make them errors, by changing the `javac` line in `build.sh`:

```diff
-javac --release 25 -d out -cp "lib/*" $(find src test -name '*.java')
+javac --release 25 -Xlint:all -Werror -d out -cp "lib/*" $(find src test -name '*.java')
```

The bookmarks repo compiles cleanly with these flags. Now the agent's helper fails the build:

```
src/bookmarks/Hosts.java:10: warning: [deprecation] URL(String) in URL has been deprecated
        return new URL(input).getHost();
               ^
src/bookmarks/Hosts.java:14: warning: [rawtypes] found raw type: List
        List result = new ArrayList();
        ^
...
error: warnings found and -Werror specified
1 error
5 warnings
```

A failing build is something the agent can't miss: it sees the error, uses `URI` instead (as `Urls.java` already does), adds the type arguments, and tries again. You never review the deprecated version at all.

```warn header="Turn strictness on early"
Adding `-Werror` to a large old codebase can produce hundreds of errors at once, and the temptation is to have an agent "fix all warnings" in one enormous diff. Turn it on while the codebase is small, or fix warnings in small, reviewed batches.
```

## Formatters end style arguments

A **formatter** rewrites code into one standard layout: indentation, line breaks, spacing. Two benefits with agents:

- **Diffs show behavior, not whitespace.** Without a formatter, an agent that reformats a file while changing one line hands you a 200-line diff. With everyone, human and agent, running the same formatter, a one-line change is a one-line diff.
- **No style rules in prose.** You don't need a paragraph about brace placement in the context file. Put the format command there instead, and the agent runs it.

If you introduce a formatter into an existing repo, reformat everything in one commit with no other changes, so later diffs stay clean.

## Use types to make mistakes impossible

The compiler can only check what the types express. In the bookmarks repo, a normalized URL and a raw URL are both `String`, so nothing stops code from comparing a raw URL with a normalized one, or saving a raw URL in the `normalized_url` column. An agent working fast is exactly the kind of collaborator that would do that.

A small type closes the gap:

```java
/** A URL that has been through Urls.normalize. The only way to make one. */
public record NormalizedUrl(String value) {
    public static NormalizedUrl of(String input) {
        return new NormalizedUrl(Urls.normalize(input));
    }
}
```

If the store's methods take a `NormalizedUrl` instead of a `String` for that column, passing a raw string doesn't compile. (Strictly, the record's constructor is still public, so it's a convention backed by a type, not a guarantee; but a `new NormalizedUrl(raw)` in a diff stands out in review, where a plain string doesn't.)

You don't need to do this everywhere. Do it where a mix-up would be a real bug and the two values look alike.

## Static analysis goes further

Beyond the compiler's own warnings, **static analysis** tools look for patterns that are usually bugs: a value that might be `null` used without a check, a stream or connection never closed, an `equals` comparing unrelated types, SQL built by string concatenation. They have false alarms, so teams pick a set of rules and tune them, but the useful rules catch exactly the kinds of mistakes agents make when they write code that looks right.

## Watch for silenced checks

Every check can be switched off, and an agent stuck on a failing check may do exactly that, the same way it might [bend a test](info:tests-as-guardrails). In a diff, look for:

- `@SuppressWarnings("...")` on a method or class,
- a removed `-Werror` or `-Xlint` flag in the build script,
- casts that exist only to make a type error go away,
- lint-disable comments in other languages (`// eslint-disable-next-line`, `# noqa`, `@ts-ignore`, an `any` type).

Sometimes a suppression is right, with a comment saying why. It should never appear without one. Add to the context file: "Don't suppress warnings or change compiler flags without asking."

## One command for all of it

The agent, CI, and you should all run the same checks with one command. In the bookmarks repo, `./test.sh` runs `./build.sh`, so with `-Xlint:all -Werror` in the build, `./test.sh` covers the compiler, the linter warnings, and the tests. In bigger projects this is often a `check` target in the build tool. Whatever it is, it's the most important line in the context file.

```smart header="Today's tools"
For Java, common choices at the time of writing are google-java-format or Palantir's formatter, Error Prone (compiler plugin), SpotBugs, PMD, and Checkstyle. In TypeScript, `tsc` with `strict` on, ESLint, and Prettier or Biome; in Python, Ruff and mypy or Pyright. Many agents can also run a formatter automatically after each edit through hooks (see [Hooks, custom commands and skills](info:hooks-and-commands)).
```

## Summary

- Let machines check what they can: formatter, compiler, linter, tests. Save your review for decisions.
- Make warnings loud: `-Xlint:all -Werror` turns the compiler's quiet notes into failures the agent loop can't ignore.
- A formatter keeps diffs to real changes and removes style rules from your context file.
- Small types can make a class of agent mistakes fail to compile.
- Watch diffs for suppressed warnings and removed flags, just as you watch for bent tests.
- Put one command that runs every check in the context file.
