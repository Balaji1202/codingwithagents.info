A final plan you could sign might look like this:

```text
Decisions
1. archived_at timestamptz NULL; NULL = active.
2. DELETE sets archived_at = now(); 204 if an active row was archived, else 404.
3. GET /bookmarks and GET /bookmarks/{id} show active rows only.
4. Saving a URL whose bookmark is archived restores it: archived_at = NULL,
   title updated; 201 with the bookmark. Saving an active duplicate: 409.

SQL for add():
  INSERT INTO bookmarks (url, normalized_url, title) VALUES (?, ?, ?)
  ON CONFLICT (normalized_url) DO UPDATE
      SET archived_at = NULL, title = EXCLUDED.title, url = EXCLUDED.url
      WHERE bookmarks.archived_at IS NOT NULL
  RETURNING id, url, title, created_at

Steps (each ends with ./test.sh and a commit)
1. schema.sql: column in CREATE TABLE, plus ALTER TABLE ... ADD COLUMN IF NOT EXISTS.
2. delete(), find(), list() in BookmarkStore, with checks in BookmarkStoreTest.
3. add() with the new SQL; checks: archive then save restores; active duplicate still empty.
```

The `WHERE` on `DO UPDATE` is the key detail: for an active duplicate the update doesn't happen, so `RETURNING` gives no row and the API still answers `409`. For an archived one, the row is restored and returned.

Most people find more problems in the plan than in the diffs, and the plan problems are the bigger ones (the duplicate rule, the schema on existing databases). The diff problems tend to be small: a missing `archived_at IS NULL` in one query, a test that still expects the row to be gone. That's the point of planning: the expensive mistakes move to where they're cheap.
