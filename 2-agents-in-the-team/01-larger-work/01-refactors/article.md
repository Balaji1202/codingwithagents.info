# Refactors

The bookmarks repo has a small annoyance. `BookmarksHandler.list` builds a JSON array by hand, and you're about to add a second endpoint that returns a list. You could copy the loop, or you could extract it into a helper first. A day later you notice something bigger: every method in `BookmarkStore` opens a fresh database connection, and you wonder whether the store should take a connection pool instead.

Both are refactors, and an agent will happily do either. But they're different kinds of work, and the difference decides how you brief the agent and how you check what comes back.

- A **mechanical refactor** changes the shape of the code and nothing else: rename, extract a method, move a class, inline a variable. There is one right answer, and the program behaves exactly as before.
- A **design change** changes how the code is organized for a reason: a new abstraction, a different ownership of resources, a new dependency. There are several reasonable answers, and picking one is a decision.

Agents are very good at the first kind and risky at the second, for the same reason: they're fast and confident. Speed is what you want for a rename across thirty files. Confidence is what you don't want when the question is "should we have a pool at all?"

## Mechanical refactors: delegate, then verify that nothing changed

A refactor's promise is that behavior stays the same. That gives you a precise way to check it: the tests that passed before still pass, and **no test changed**.

Here's a weak brief:

```text
Clean up BookmarksHandler.
```

"Clean up" invites the agent to do whatever it thinks is an improvement. You'll get a diff that renames things, reorders methods, changes an error message, and maybe "fixes" something that wasn't broken. Every one of those is a decision you didn't make.

A strong brief names the exact transformation, as in [Writing a task brief](info:task-briefs):

```text
Goal: extract the loop in BookmarksHandler.list that builds a JSON array
into a private static method toJsonArray(List<Bookmark>), and call it from list().

This is a pure refactor:
- Don't change any behavior, output, or error message.
- Don't touch any test file.
- Don't change anything else in the file, even if you'd do it differently.

Done when: ./test.sh passes and the diff touches only BookmarksHandler.java.
```

What changed: the goal is one named transformation, the constraints say what *not* to do (the part agents most often get wrong), and "done when" is something you can check in ten seconds.

The diff that comes back should look like this:

```diff
     private void list(HttpExchange ex) throws IOException, SQLException {
-        List<Bookmark> all = store.list(LIST_LIMIT);
-        StringBuilder body = new StringBuilder("[");
-        for (int i = 0; i < all.size(); i++) {
-            if (i > 0) body.append(',');
-            body.append(all.get(i).toJson());
-        }
-        send(ex, 200, body.append(']').toString());
+        send(ex, 200, toJsonArray(store.list(LIST_LIMIT)));
+    }
+
+    private static String toJsonArray(List<Bookmark> bookmarks) {
+        StringBuilder body = new StringBuilder("[");
+        for (int i = 0; i < bookmarks.size(); i++) {
+            if (i > 0) body.append(',');
+            body.append(bookmarks.get(i).toJson());
+        }
+        return body.append(']').toString();
     }
```

The lines that moved are identical apart from the variable name. That's what a mechanical refactor looks like, and it takes seconds to review.

### Three quick checks

For any refactor diff, run these before you read it line by line:

```bash
git diff --stat              # only the files you expected?
git diff --stat -- test/     # empty: no test changed
./test.sh                    # still green
```

If `test/` shows up in the stat, stop. Either the refactor changed behavior and a test noticed, or the agent edited a test to match its change. Both need your attention, and the second is a pattern you met in [Tests as guardrails](info:tests-as-guardrails).

```warn header="The drive-by change"
The most common problem in an agent's refactor is an extra change "while I was there": a tightened validation, a renamed JSON field, a reordered `ORDER BY`. Each looks like an improvement, and each is a behavior change hiding inside a diff that claims to have none. Ask for refactors and behavior changes in separate commits, and reject a refactor that contains both.
```

### Refactors that tests can't fully check

Tests only cover what they cover. In the bookmarks repo, nothing tests the exact error message for a malformed request body, or the order of fields in the JSON output. A refactor that changes either would pass `./test.sh` and still break a client that depended on it.

Two habits help:

- **Ask for a behavior-neutral summary.** End the brief with "List anything in your diff that could change behavior, even slightly." Agents are reasonably good at flagging their own risky edits when asked, and bad at volunteering them.
- **Know where your tests are thin.** If the refactor touches code without tests, write a few characterization tests first. [Legacy code](info:legacy-code) shows how.

## Design changes: decide first, then delegate

Now the bigger question: should `BookmarkStore` stop opening a connection per call?

Here's what happens with a weak brief like "make BookmarkStore use a connection pool". A typical agent adds HikariCP to the project, rewrites the constructor to take a `DataSource`, updates `Main`, and changes the tests to build a pool. The diff compiles and the tests pass. It also breaks a rule in the repo's context file (no new dependencies without asking), and it answers a question you never asked yourself: is this worth it for a service that handles a few requests a minute?

A design change has a decision inside it. Separate the decision from the typing:

1. **Ask for options, not code.**

```text
Each BookmarkStore method opens a new connection with DriverManager.
I'm considering changing that. Don't write code yet.

Give me 2 or 3 options (including "leave it as it is"), with:
- what changes in the code (which classes, roughly how many lines)
- what it costs (dependencies, complexity, testing)
- when each one is the right choice
Keep it under a page.
```

2. **Choose, and write the choice down.** For example: "Keep `DriverManager` for now; change the constructor to take a `Supplier<Connection>` so a pool can be added later without touching the queries." One line in the commit message or a short note in the repo is enough. If it's a bigger choice, use an [architecture decision record](https://balaji1202.github.io/systemsengineering.info/maintainability-adr.html).
3. **Brief the change as a set of mechanical steps.** Once the design is decided, the remaining work usually *is* mechanical: change the constructor, update the two call sites, keep the tests passing. That's the part to delegate.

This is the same move as [Plan, then execute](info:plan-then-execute), applied to structure: reviewing a one-page set of options takes five minutes; reviewing a 400-line diff that embodies a choice you'd have made differently takes an hour and ends in a revert.

```smart header="Which kind is it?"
A quick test: could two good engineers, given the same instruction, produce different code? If not (rename `list` to `newest` everywhere), it's mechanical. If yes (introduce a repository layer), it's a design change, and the decision is yours. If you're using a task to learn the design topic, you might also write the first step of the change yourself ([Learning vs. delivering](info:the-rule)).
```

## Large mechanical refactors

Some refactors are mechanical but big: renaming a concept across the codebase, moving every handler into its own package, replacing one logging call with another in two hundred places. Agents shine here, with two adjustments.

**Do it in slices.** Ask for one package, or one kind of change, per step, with the tests run between steps ([Small steps and checkpoints](info:small-steps)). A failure after a small step points straight at its cause. A failure after a 2,000-line change points at everything.

**Prefer a tool when one exists.** An IDE's rename refactoring or a code-rewriting tool such as OpenRewrite understands the language's structure and doesn't miss a call site or rename a string that happened to match. You can ask the agent to *drive* the tool (run the rewrite, then fix what's left), which is often more reliable than having it edit every file by hand.

## A refactoring session, start to finish

Putting it together, for the `toJsonArray` extraction:

1. Make sure the working tree is clean and `./test.sh` passes, so you have a known-good starting point.
2. Send the brief above.
3. When the agent finishes, run the three checks: diff stat, no test changes, tests pass.
4. Read the diff. For a mechanical refactor this is fast: you're confirming that code moved and nothing else did.
5. Commit with a message that says it's a refactor: `Extract toJsonArray from BookmarksHandler.list (no behavior change)`.

The commit message matters later. Someone running `git bisect` on a bug (see [Debugging](info:debugging)) can skip past a commit that claims no behavior change, but only if that claim is true.

## Summary

- A mechanical refactor changes shape, not behavior, and has one right answer. A design change has a decision inside it.
- Brief mechanical refactors as one named transformation with explicit "don't change" constraints and a checkable "done when".
- Check a refactor with the diff stat, an empty diff under `test/`, and a green test run, then read it.
- Watch for drive-by changes; keep refactors and behavior changes in separate commits.
- For design changes, ask for options first, decide and record the decision, then delegate the mechanical steps.
- Do large refactors in slices, and prefer structure-aware tools when they exist.
