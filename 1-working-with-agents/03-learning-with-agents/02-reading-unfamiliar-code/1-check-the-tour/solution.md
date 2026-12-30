Typical claims and what you find:

- "`Main` binds to `127.0.0.1`": true, `new InetSocketAddress("127.0.0.1", port)`. Worth knowing: the API isn't reachable from other machines.
- "Errors map to 400 and 500 in `handle`": true. Line numbers in tours are often off by a few lines, which is fine; a claim pointing at a different method isn't.
- "Bookmarks are listed by id": a common error; the SQL orders by `created_at DESC, id DESC` and the handler passes a limit of 50.

The full list for `POST /bookmarks`:

| Status | Cause |
|---|---|
| 201 | Saved |
| 400 | Invalid JSON, `url` or `title` missing or not a string, invalid URL, blank or too-long title |
| 409 | The normalized URL already exists |
| 413 | Body larger than 16 KiB |
| 500 | A `SQLException`, for example the database is down |

`413` is the one most often missed: it's in `create()`, not in the `catch` blocks of `handle()`. A list that includes `401` or `415` invented them: the handler has no authentication and doesn't check `Content-Type`. Both kinds of mistakes are worth catching before you rely on the list, for example when writing API documentation.

A good follow-up question for the bug report in the article: what happens if the handler throws an exception it doesn't catch, such as a `NullPointerException`? There's no `catch` for it, so the client won't get a JSON error. Ask the agent what the JDK's server does in that case, then check it by temporarily adding a `throw` and calling the endpoint with `curl`.
