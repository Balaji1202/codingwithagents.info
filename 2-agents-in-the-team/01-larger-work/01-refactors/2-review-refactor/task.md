importance: 5

---

# Review a refactor

You asked an agent: "Extract the SQL strings in `BookmarkStore` into private static final constants. Pure refactor: no behavior change, don't touch tests." `./test.sh` passes. Here is part of the diff:

```diff
 public final class BookmarkStore {

     static final int MAX_TITLE_LENGTH = 300;
+    private static final String FIND_SQL =
+            "SELECT id, url, title, created_at FROM bookmarks WHERE id = ?";
+    private static final String LIST_SQL = """
+            SELECT id, url, title, created_at FROM bookmarks
+            ORDER BY created_at DESC
+            LIMIT ?
+            """;
+    private static final String DELETE_SQL = "DELETE FROM bookmarks WHERE id = ?";
 
@@
     public List<Bookmark> list(int limit) throws SQLException {
-        String sql = """
-                SELECT id, url, title, created_at FROM bookmarks
-                ORDER BY created_at DESC, id DESC
-                LIMIT ?
-                """;
-        try (Connection c = connect(); PreparedStatement ps = c.prepareStatement(sql)) {
-            ps.setInt(1, limit);
+        try (Connection c = connect(); PreparedStatement ps = c.prepareStatement(LIST_SQL)) {
+            ps.setInt(1, Math.min(limit, 100));
```

Would you accept it? What exactly would you send back to the agent?
