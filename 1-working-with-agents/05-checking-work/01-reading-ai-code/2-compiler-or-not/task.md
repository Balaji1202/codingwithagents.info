importance: 3

---

# Will the compiler catch it?

An agent made each of these mistakes in the bookmarks repo. For each, say whether `./build.sh` would fail, `./test.sh` would fail, or neither, and how you would catch it.

1. Called `uri.getNormalizedHost()`, a method `java.net.URI` doesn't have.
2. Wrote `ORDER BY created DESC` in `BookmarkStore.list` (the column is `created_at`).
3. Added `-Xlint:all-strict` to the `javac` line in `build.sh` (no such option).
4. Changed the duplicate response from `409` to `400`.
