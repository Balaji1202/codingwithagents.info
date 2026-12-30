# Reviewing a diff

Here's a diff from an agent for the task "let clients ask for fewer bookmarks with `GET /bookmarks?limit=N`." The summary says: "Added an optional limit parameter. All tests pass."

```diff
--- a/src/bookmarks/BookmarksHandler.java
+++ b/src/bookmarks/BookmarksHandler.java
@@ -58,7 +58,12 @@ final class BookmarksHandler implements HttpHandler {
     }
 
     private void list(HttpExchange ex) throws IOException, SQLException {
-        List<Bookmark> all = store.list(LIST_LIMIT);
+        String query = ex.getRequestURI().getQuery();
+        int limit = LIST_LIMIT;
+        if (query != null && query.startsWith("limit=")) {
+            limit = Integer.parseInt(query.substring(6));
+        }
+        List<Bookmark> all = store.list(limit);
         StringBuilder body = new StringBuilder("[");
```

Six lines. It compiles, the tests pass, and `?limit=2` returns two bookmarks. Would you approve it?

Reviewing a diff is a skill, and an agent makes you do a lot of it. The previous articles covered what goes wrong ([Reading AI-written code](info:reading-ai-code)) and what machines can check ([Tests as guardrails](info:tests-as-guardrails), [Types, linters and formatters](info:types-and-linters)). This one puts it together into a checklist you can run on every diff, and applies it to this one.

## The checklist

Run through these in order. Early items are quick and often end the review on their own.

1. **Brief.** Reread what you asked for, and what you decided. You're checking the diff against that, not against "does it look reasonable".
2. **Scope.** `git diff --stat`: are the changed files and sizes what the task needs? Anything outside the scope needs a reason.
3. **Tests.** Were tests added for the new behavior? Were any existing tests changed, removed, or skipped? Read those first.
4. **Run it.** Run the check command yourself. Then try the new behavior by hand, including the inputs you'd expect to break it.
5. **Inputs.** For each new input: valid, missing, empty, wrong type, negative, zero, huge, repeated, combined with other inputs.
6. **Errors.** Every new `catch`, status code, and message. Does each failure produce the right response? Do messages leak internals?
7. **Security.** User input reaching SQL, shell commands, file paths, or logs; secrets; new dependencies.
8. **Data.** Schema changes on existing databases, data that's rewritten or deleted, whether it can be undone.
9. **Fit.** Does it reuse what exists (helpers, error handling, conventions)? Does it match how the rest of the code does things?
10. **Summary.** Does every claim in the agent's summary match the diff?
11. **Understanding.** Can you explain every line, and what it does with a bad input? If not, you're not done reviewing; ask, or look it up.

## Applying it

**Brief and scope.** One file, six lines: in scope.

**Tests.** None added. The summary's "all tests pass" is true and means little: no test exercises the new code.

**Run it.** With the server running, try a few values:

```bash
curl -s -w ' [%{http_code}]\n' 'localhost:8080/bookmarks?limit=2'
curl -s -w ' [%{http_code}]\n' 'localhost:8080/bookmarks?limit=-1'
curl -s -w ' [%{http_code}]\n' 'localhost:8080/bookmarks?limit=abc'
curl -s -w ' [%{http_code}]\n' 'localhost:8080/bookmarks?limit=0'
curl -s -w ' [%{http_code}]\n' 'localhost:8080/bookmarks?q=x&limit=1'
```

On an empty table:

```
[] [200]
{"error":"internal error"} [500]
{"error":"For input string: \"abc\""} [400]
[] [200]
[] [200]
```

and the server log shows:

```
database error: org.postgresql.util.PSQLException: ERROR: LIMIT must not be negative
```

**Inputs.** Now the problems are concrete:

- `-1` goes straight to PostgreSQL, which rejects it, and the client gets a `500` for its own mistake.
- `0` returns an empty list with `200`: probably not what a client meant.
- There's no maximum: `?limit=10000000` makes the server load the whole table into memory.
- `startsWith("limit=")` only works if `limit` is the *first* parameter: `?q=x&limit=1` silently ignores it and returns 50. (On an empty table you can't see that; with data, you would.)

**Errors.** `abc` happens to give a `400`, but only by accident: `NumberFormatException` is a subclass of `IllegalArgumentException`, which `handle` maps to `400`. The message, `For input string: "abc"`, is a Java internal leaking to clients.

**Security.** The number is parsed to an `int` before it reaches SQL, and the store uses a `PreparedStatement`, so there's no injection. The unbounded limit is a resource problem, though: one request can make the server do a lot of work.

**Fit.** It uses `getQuery()`, which decodes percent-escapes before splitting, where `getRawQuery()` would be safer; it doesn't matter for a number, but it's a habit worth correcting.

**Summary.** "Added an optional limit parameter" is true for the happy path.

**Verdict:** not approved. Every problem traces back to decisions nobody made: range, errors, other parameters. That's a sign to fix the *brief*, not just the code.

## Responding to a diff

You have three options:

- **Accept**, when the checklist passes.
- **Request specific changes**, when the direction is right and a few things are wrong. Be specific, as you would with a colleague: "`?limit=-1` returns 500; it should be a 400 with the message 'limit must be between 1 and 100'."
- **Throw it away and re-brief**, when the direction is wrong or the problems come from missing decisions. That's this diff. The strong brief in [Writing a task brief](info:task-briefs) produced a version with none of these problems, because the decisions were in it.

```warn header="Don't approve what you can't explain"
Item 11 is the one to never skip. If you can't say what a line does with bad input, you haven't reviewed it; you've looked at it. Code you can't explain becomes [verification debt](info:verification-debt) the moment you merge it.
```

## Make the agent do some of the work

Before you review, you can ask the agent to help, as long as you don't take its word as the review:

```text
Before I review: list every input this change handles differently than before,
and what the response is for each. Then show me curl commands that test each
case, including invalid ones.
```

Its list is a starting point to check, not a conclusion. A separate session reviewing the diff with the checklist above, ideally with no memory of writing it, can also catch things. You still read the diff.

## Summary

- Review against the brief, not against "looks reasonable".
- Check scope and tests first; they're quick and often decide the review.
- Run the code and try bad inputs by hand; problems become concrete.
- Go through inputs, errors, security, data, and fit; compare the summary with the diff.
- Never approve a line you can't explain.
- Respond with specific requests, or throw the diff away and fix the brief when decisions were missing.
