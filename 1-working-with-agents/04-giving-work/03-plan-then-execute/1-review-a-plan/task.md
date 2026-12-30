importance: 5

---

# Review a plan

You asked for a plan to count how often each bookmark is opened: a new `POST /bookmarks/{id}/visit` endpoint, called by the client each time the user opens the link. Here is the agent's plan:

```text
Decisions
1. Add visit_count integer NOT NULL DEFAULT 0 to the bookmarks table.
2. POST /bookmarks/{id}/visit increments it and returns 204; 404 if missing.
3. Include visitCount in every bookmark's JSON.
4. GET /bookmarks orders by visit_count DESC so popular bookmarks come first.

Steps
1. schema.sql: add the column to CREATE TABLE.
2. BookmarkStore.visit(id): read the bookmark, add 1 to its count in Java,
   then UPDATE bookmarks SET visit_count = ? WHERE id = ?.
3. Route in BookmarksHandler; update Bookmark and toJson.
4. Run ./test.sh.
```

Write your review comments. There are at least four problems.
