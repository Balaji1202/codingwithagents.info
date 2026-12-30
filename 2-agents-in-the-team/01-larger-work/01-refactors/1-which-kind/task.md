importance: 4

---

# Mechanical or design?

For each change to the bookmarks repo, decide whether it's a mechanical refactor or a design change, and say in one sentence how you'd brief it.

1. Rename `BookmarkStore.list(int)` to `BookmarkStore.newest(int)` everywhere.
2. Move JSON writing out of `Bookmark.toJson()` into the `Json` class.
3. Replace the per-call `DriverManager` connections with a connection pool.
4. Replace the three `try (Connection c = connect(); PreparedStatement ps = ...)` blocks with a helper method that takes the SQL and a lambda.
5. Split `BookmarksHandler` into one handler class per route.
