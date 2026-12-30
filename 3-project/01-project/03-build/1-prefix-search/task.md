importance: 3

---

# Make "postgres" find "PostgreSQL"

The known limitation: searching "postgres" doesn't find titles or URLs with "PostgreSQL", because the two words stem differently.

Change `BookmarkStore.search` so each word the user types matches as a prefix (`postgres` should match `postgresql`). Add a test for it. What do you give up compared with `websearch_to_tsquery`?

Hint: in `to_tsquery`, `postgres:*` matches any lexeme starting with `postgres` (after stemming, `postgr`).
