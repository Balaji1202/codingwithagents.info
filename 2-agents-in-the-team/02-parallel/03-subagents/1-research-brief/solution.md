A brief:

```text
Research only; don't change any files.

Question: in this repo, how does each kind of error raised in
src/bookmarks/BookmarkStore.java (and in Urls and Json, which it calls)
become an HTTP status code in src/bookmarks/BookmarksHandler.java?

Report:
1. Every exception type that can reach BookmarksHandler.handle, with where
   it's thrown (file:line) and the status code it ends up as (file:line of
   the catch or the send call).
2. Any path where an exception would escape handle() or produce a status
   you think is wrong. Quote the code.
3. Anything you didn't check.

Keep it under 25 lines.
```

What makes it good: one precise question, a fixed report shape with file and line references, a request for problems as well as the happy mapping, and an explicit "what you didn't check". It's read-only.

What to check before acting on the report:

- **Spot-check two references.** Open the `catch (IllegalArgumentException e)` and `catch (SQLException e)` lines it cites and confirm they map to 400 and 500.
- **Look for missing types.** The repo has some non-obvious ones: `NumberFormatException` from a bad `\u` escape in `Json` is a subclass of `IllegalArgumentException`, so it becomes a 400 with an odd message ([Legacy code](info:legacy-code) found this). If the report doesn't mention it, it probably didn't read `Json.java` closely, and you should weigh its "complete" list accordingly.
- **Check the "wrong status" claims** by trying them: a malformed body with `curl` is a ten-second test.

Then use the confirmed mapping in your `PATCH` brief: "Invalid title: throw `IllegalArgumentException` (becomes 400). Unknown id: return empty (handler sends 404)."
