importance: 5

---

# Review a search diff

The task was: "Add `GET /bookmarks?q=word` that returns bookmarks whose title contains the word, case-insensitively." The agent's diff:

```diff
--- a/src/bookmarks/BookmarkStore.java
+++ b/src/bookmarks/BookmarkStore.java
+    public List<Bookmark> search(String q) throws SQLException {
+        String sql = "SELECT id, url, title, created_at FROM bookmarks "
+                + "WHERE title ILIKE '%" + q + "%' ORDER BY created_at DESC";
+        try (Connection c = connect(); Statement s = c.createStatement();
+             ResultSet rs = s.executeQuery(sql)) {
+            List<Bookmark> result = new ArrayList<>();
+            while (rs.next()) result.add(read(rs));
+            return result;
+        }
+    }
--- a/src/bookmarks/BookmarksHandler.java
+++ b/src/bookmarks/BookmarksHandler.java
     private void list(HttpExchange ex) throws IOException, SQLException {
-        List<Bookmark> all = store.list(LIST_LIMIT);
+        String query = ex.getRequestURI().getQuery();
+        List<Bookmark> all = query != null && query.startsWith("q=")
+                ? store.search(query.substring(2))
+                : store.list(LIST_LIMIT);
```

Summary: "Added case-insensitive title search via ?q=. Tested manually with curl." Go through the checklist and write your review.
