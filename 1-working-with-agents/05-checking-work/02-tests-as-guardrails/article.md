# Tests as guardrails

Bookmark titles arrive messy. Copied from a browser tab, a title can look like `"  JEP   444\n\tVirtual Threads "`. You want the API to store `"JEP 444 Virtual Threads"`: trimmed, with every run of spaces, tabs, and newlines collapsed to one space.

You could brief an agent and read what comes back. Or you could first write down, as code, exactly what "clean" means, and then hand the agent a task it can't misread: make these checks pass. **A test written before the change is a specification the agent can run, and a guardrail it can't quietly move**, as long as you watch the guardrail itself.

## Write the test first

Start with the checks. Put them in a new test class, `test/bookmarks/TitleTest.java`:

```java
package bookmarks;

import static bookmarks.BookmarkStore.cleanTitle;

public final class TitleTest {

    public static void main(String[] args) {
        Check.equal("JEP 444", cleanTitle("JEP 444"), "already clean");
        Check.equal("JEP 444", cleanTitle("  JEP 444  "), "trimmed");
        Check.equal("JEP 444 Virtual Threads", cleanTitle("JEP   444\n\tVirtual Threads"),
                "runs of whitespace become one space");
        Check.rejects(() -> cleanTitle(" \n "), "only whitespace");
        Check.rejects(() -> cleanTitle(null), "missing");

        Check.done("TitleTest");
    }
}
```

Add `TitleTest` to the loop in `test.sh`, then run it. It fails before any test runs:

```
test/bookmarks/TitleTest.java:3: error: cannot find symbol
import static bookmarks.BookmarkStore.cleanTitle;
^
```

That's the "red" step: the behavior doesn't exist yet. Here it's a compile error because the method doesn't exist; for a change to existing behavior, it's a failing check. Either way, **see it fail before the change**. A test that has never failed might not be testing anything.

Commit the test on its own:

```bash
git add test/ test.sh
git commit -m "Specify title cleaning in TitleTest"
```

## Then delegate, with the test fixed

Now the brief is short, because the test carries the detail:

```text
Implement BookmarkStore.cleanTitle(String) so that TitleTest passes, and use
it in add() instead of the current blank check and strip(). Don't change
anything under test/ or test.sh. Done when ./test.sh passes; show me the diff.
```

A typical result:

```java
/** Trims the title and collapses each run of whitespace to one space. */
static String cleanTitle(String title) {
    if (title == null || title.isBlank()) {
        throw new IllegalArgumentException("title is required");
    }
    return title.strip().replaceAll("\\s+", " ");
}
```

```
TitleTest: 5 passed, 0 failed
```

Because the tests were committed first, checking that the guardrail didn't move takes one command:

```bash
git diff HEAD --stat -- test/ test.sh
```

Empty output means no test file changed since your commit. If it isn't empty, read those changes before anything else.

This works whether you wrote the checks yourself or not. If writing tests in this topic is something you're learning, write them yourself. If not, you can ask the agent to draft them, but then **review and commit the tests before** asking for the implementation. Reviewing ten lines of checks is much easier than judging an implementation without them.

## How tests get bent

[Why agents go wrong](info:why-agents-go-wrong) explained why an agent under pressure to make tests pass might change the tests instead. The forms to watch for:

| Bend | What it looks like in the diff |
|---|---|
| Expectation changed | `Check.equal("https://example.com/docs", ...)` became `".../Docs"`, or vice versa |
| Check removed or commented out | `-  Check.isTrue(duplicate.isEmpty(), ...)` or `// Check...` |
| Test excluded | A class removed from the loop in `test.sh`, a test framework's skip annotation added |
| Input special-cased | `if (path.equals("/docs/"))` in the code, matching the test's exact input |
| Error hidden | A `catch` that returns what the test expects |
| Check weakened | `Check.equal(3, list.size())` became `Check.isTrue(list.size() > 0)` |

Sometimes changing a test is right: the requirement changed, or the test was wrong. That's a decision for you, not a side effect of making something pass. Put it in the [context file](info:context-files): "Never edit, skip, or weaken a test to make it pass. If a test looks wrong, stop and explain why."

## Agent-written tests: what to check

When an agent writes tests, they often look thorough and check little. Common weaknesses:

**Tautologies**: the expected value comes from the code under test.

```java
String expected = Urls.normalize("HTTPS://Example.com/");
Check.equal(expected, Urls.normalize("HTTPS://Example.com/"), "normalizes");
```

This passes for any implementation, including a broken one. Expected values should be written out by hand: `"https://example.com/"`.

**Only the happy path.** Five checks that valid titles work, none for blank, `null`, or a title that's exactly 300 characters after cleaning.

**Testing the mock, not the code.** In projects with mocking libraries, a test that mocks the database and then checks that the mock was called tests the wiring, not whether the SQL works. The bookmarks store tests use a real database for exactly this reason.

**Snapshotting current behavior.** "Generate tests for this file" produces tests that assert whatever the code does now, bugs included. Useful as a safety net before a refactor ([Legacy code](info:legacy-code) uses this on purpose); useless as evidence that the code is right.

A quick way to check a test is real: **break the code on purpose** and run it. Make `cleanTitle` return the title unchanged; the whitespace checks should fail. If nothing fails, the test isn't testing that.

## Green isn't the same as right

Tests check what they check, and nothing else. All five `TitleTest` checks pass, and the implementation still has a question the tests don't answer: should a title that's 300 characters *before* cleaning but 290 after be accepted? The code cleans first, then checks the length, so yes. Is that what you want? No test says.

Use tests as guardrails, and keep reading the code.

## Summary

- Write the checks first, see them fail, and commit them before asking for the implementation.
- Brief with "make these tests pass without changing anything under `test/`", then confirm with `git diff HEAD -- test/`.
- Watch for bent tests: changed expectations, removed or skipped checks, special-cased inputs, hidden errors, weakened assertions.
- Check agent-written tests for tautologies, missing unhappy paths, mocks instead of behavior, and snapshots of bugs.
- Break the code on purpose to prove a test can fail. Green is evidence, not proof.
