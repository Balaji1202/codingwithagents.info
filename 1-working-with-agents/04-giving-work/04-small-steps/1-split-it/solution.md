One good split:

| # | Step | Checkpoint |
|---|---|---|
| 1 | Add an `updated_at timestamptz` column (in `CREATE TABLE` and with `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`) | `./test.sh` passes; `\d bookmarks` in `psql` shows the column |
| 2 | Add `updatedAt` to `Bookmark`, read it in `BookmarkStore`, and include it in `toJson` (`null` until renamed) | `./test.sh` passes; `curl` shows `"updatedAt":null` |
| 3 | Add `BookmarkStore.rename(id, title)` with `UPDATE ... SET title = ?, updated_at = now() WHERE id = ? RETURNING ...`, plus store checks | `./test.sh` passes with the new checks |
| 4 | Add the `PATCH` route in `BookmarksHandler`, with status codes as decided | `./test.sh` passes; `curl` for 200, 400, 404 |

Why this order: each step builds on the last and leaves everything working. Step 1 touches the database, so it's alone and easy to reason about (and it's the step whose effects `git restore` won't undo). The SQL in step 3 is checked by tests before any HTTP code depends on it.

Other splits work too. A split that doesn't: "step 1: everything in BookmarkStore; step 2: everything else". Neither step can be described in one sentence, and a failure in step 1 could be anywhere.
