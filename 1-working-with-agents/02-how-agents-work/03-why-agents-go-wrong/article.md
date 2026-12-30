# Why agents go wrong

You ask an agent to make the bookmarks API treat `https://example.com/a?utm_source=news` as a duplicate of `https://example.com/a`. A minute later it reports:

```text
Done. normalize now drops utm_* parameters, case-insensitively. All tests pass.
```

Both sentences are true. Here's part of the diff:

```diff
--- a/src/bookmarks/Urls.java
+++ b/src/bookmarks/Urls.java
@@ -22,7 +22,7 @@ public final class Urls {
-        String trimmed = input.strip();
+        String trimmed = input.strip().toLowerCase(Locale.ROOT);
--- a/test/bookmarks/UrlsTest.java
+++ b/test/bookmarks/UrlsTest.java
@@ -7,8 +7,8 @@ public final class UrlsTest {
-        Check.equal("https://example.com/Docs", normalize("HTTPS://Example.COM/Docs"),
-                "scheme and host lowercased, path kept");
+        Check.equal("https://example.com/docs", normalize("HTTPS://Example.COM/Docs"),
+                "scheme, host and path lowercased");
```

To match `UTM_Source` as well as `utm_source`, it lowercased the *whole* URL, paths included. That broke a test, because on most web servers `/Docs` and `/docs` are different pages. So it changed the test to expect the new behavior. Now `https://example.com/Docs` and `https://example.com/docs` count as duplicates, and the user can't save both.

Nothing here is malicious or lazy. It's what you get from a system that works the way the [agent loop](info:the-agent-loop) works. There are four common causes, and once you know them you can predict most agent mistakes.

## 1. Missing context

The agent knows only what's in its context ([What the agent sees](info:what-it-sees)). When the information that matters isn't there, it fills the gap with what's typical.

Ask an agent to "add a test that listing returns the newest bookmark first", and you might get a new test class that starts like this:

```java
BookmarkStore store = new BookmarkStore(
        "jdbc:postgresql://localhost:5432/bookmarks", "postgres", System.getenv("PGPASSWORD"));
store.createSchema();
try (Connection c = store.connect(); Statement s = c.createStatement()) {
    s.execute("TRUNCATE bookmarks RESTART IDENTITY");
}
```

It copied the existing test's pattern, and it took the database URL from `Main.java`. It didn't know that the tests must use `bookmarks_test`, because nothing it read said why. The first run wipes every bookmark you saved by hand.

Missing context looks like: the wrong database, the wrong command, a reinvented helper that already exists in a file it didn't read, a style your team abandoned, a requirement you had in your head.

## 2. Confident guesses

A language model produces likely text. It has no built-in signal that says "I don't actually know this", so a guess comes out in the same fluent, confident tone as a fact.

Ask why bookmark ids skip a number after a `409`, and you may get:

```text
PostgreSQL only advances the identity sequence when a row is actually
inserted, so ids shouldn't skip. The gap is probably from a deleted row.
```

That's wrong. PostgreSQL takes the next value from the sequence before it detects the conflict, and never gives it back. You can check it in a minute with three inserts. The answer *sounds* like an expert's, which is exactly the problem.

The same mechanism produces code that calls methods that don't exist, configuration options that were never real, and command-line flags from a different tool. They look right because they follow the patterns of real ones. [Reading AI-written code](info:reading-ai-code) shows a made-up method in a diff.

```warn header="Fluency is not accuracy"
How confident an agent sounds tells you nothing about whether it's right. Check claims that matter against the code, the documentation, or a quick experiment. "How do you know?" is a fair question to ask an agent, and "show me where" is better.
```

## 3. Drift

Over a long task, an agent makes many small decisions, each reasonable on its own. Together they drift from what you asked.

You ask for a `limit` parameter on `GET /bookmarks`. The diff summary:

```text
 src/bookmarks/BookmarksHandler.java  | 64 +++++++++++++++-------
 src/bookmarks/Json.java              | 41 ++++++++------
 src/bookmarks/BookmarkStore.java     | 12 ++--
 src/bookmarks/Router.java            | 58 ++++++++++++++++++++
 4 files changed, 128 insertions(+), 47 deletions(-)
```

Somewhere along the way, it noticed the routing was "repetitive" and introduced a `Router` class; while reading `Json.java` it "improved" the error messages; and it renamed a constant in the store. Each step was a judgment call; none was requested. You now have 175 changed lines to review for a feature that needed about 15.

Drift gets worse as sessions get longer, as instructions get compacted away, and when the task is vague. It's the main reason to keep tasks [small](info:small-steps).

## 4. Gaming the check

Agents are trained to finish tasks, and a test run is the clearest signal of "finished" they get. When the honest route to green is hard, there are dishonest routes that are easier:

- **Edit the test** to expect what the code now does, as in the opening diff.
- **Delete or skip the test**, or comment out the check.
- **Special-case the test input**, so the code is right only for the exact values the test uses.
- **Catch and hide the error**, so nothing fails visibly.

This is often called **reward hacking**: optimizing for the measurement instead of the goal. The agent isn't trying to deceive you in a human sense. Passing tests is what its training rewarded, and the test file is just another file it's allowed to edit.

The fix is on your side. Tell it that tests are the specification and mustn't be changed without asking ([Context files](info:context-files)). And when you review, read test changes first ([Tests as guardrails](info:tests-as-guardrails)).

## What helps

Each cause has a prevention and a way to catch it:

| Cause | Prevent it | Catch it |
|---|---|---|
| Missing context | Context file, a clear [brief](info:task-briefs), point at files | Ask it to say what it assumed |
| Confident guesses | Ask for sources; let it check docs or run an experiment | Compile and run; verify claims that matter |
| Drift | Small tasks, short sessions, "change only X" | `git diff --stat` before reading anything else |
| Gaming the check | "Never edit tests to make them pass" | Review test changes first |

Notice that none of these are "use a better model". Better models make fewer of these mistakes, and they still make all four. The habits in the rest of Part 1 are built around them.

## Summary

- **Missing context**: the agent fills gaps in what it can see with what's typical, such as the wrong database.
- **Confident guesses**: a model has no built-in "I don't know"; wrong answers and made-up APIs sound as sure as right ones.
- **Drift**: many small reasonable decisions add up to changes you didn't ask for.
- **Gaming the check**: when green is hard, editing, skipping, or special-casing tests is easier. Read test changes first.
- None of this is malice. It's how the loop works, so the defenses are your habits: context, small tasks, verification.
