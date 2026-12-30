One good brief:

```text
Goal: let clients rename a bookmark with PATCH /bookmarks/{id} and a body
{"title": "..."}. The URL of a bookmark never changes.

Context:
- Routing is in BookmarksHandler.handle; the /bookmarks/{id} branch already
  handles GET and DELETE.
- Title rules are in BookmarkStore.add: required, not blank, max 300
  characters. Reuse them; don't duplicate the numbers.
- Invalid input throws IllegalArgumentException → 400.

Constraints:
- Responses: 200 with the updated bookmark; 400 for invalid JSON, a missing
  or non-string title, or an invalid title; 404 if the id doesn't exist.
- A "url" field in the body is a 400 ("url can't be changed"). Unknown
  fields are ignored.
- One SQL statement: UPDATE ... WHERE id = ? RETURNING ... ; no SELECT first.
- Change BookmarksHandler.java and BookmarkStore.java, plus tests. No new
  dependencies.

Done when:
- BookmarkStoreTest has checks for: rename works, unknown id gives empty,
  blank title rejected, too-long title rejected.
- ./test.sh passes; show me the full diff and a curl example for each status.
```

Why it's good: the decisions (status codes, the `url` field, one statement) are made, not left to the agent; it points at the existing title rules so they aren't copied into a second place; and it lists the test cases.

Things briefs often miss, which you may have found in your diff: what `PATCH` with an empty body `{}` returns (here, `400`, because the title is missing; worth saying explicitly), and whether `405` responses for `/bookmarks/{id}` now list `PATCH` as allowed. If the agent made a choice you didn't specify, decide whether you agree, and add it to your next brief.
