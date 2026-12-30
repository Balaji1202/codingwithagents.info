importance: 4

---

# Triage a bot's review

A pull request changes `BookmarkStore.list` to accept an optional `before` id for pagination:

```java
public List<Bookmark> list(int limit, Long before) throws SQLException {
    String sql = before == null
            ? "SELECT id, url, title, created_at FROM bookmarks ORDER BY created_at DESC, id DESC LIMIT ?"
            : "SELECT id, url, title, created_at FROM bookmarks WHERE id < ? ORDER BY created_at DESC, id DESC LIMIT ?";
    ...
}
```

The review bot comments:

1. "`before` is a `Long` and can be null; prefer `OptionalLong`."
2. "`WHERE id < ?` assumes ids increase with `created_at`. Rows ordered by `created_at` aren't guaranteed to have increasing ids, so pages can skip or repeat bookmarks."
3. "Missing test for the `before` parameter."
4. "Possible SQL injection: the SQL string is chosen at runtime."

Classify each as a real problem, a matter of taste, or wrong, and say what a human reviewer should still check that the bot didn't mention.
