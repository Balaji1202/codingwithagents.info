importance: 3

---

# The fourth attempt

An agent is adding a `PATCH /bookmarks/{id}` endpoint. `BookmarkStoreTest` fails with:

```
FAIL list is newest first
  expected: [Bookmark[id=4, ...], Bookmark[id=1, ...]]
  actual:   [Bookmark[id=4, ...], Bookmark[id=3, ...], Bookmark[id=1, ...]]
```

It has tried three fixes: changing the `ORDER BY`, adding a `Thread.sleep` between inserts in the test, and changing how `list` builds its result. The test still fails. It proposes a fourth: "rewrite the test to look up bookmarks by URL instead of id."

What do you do?
