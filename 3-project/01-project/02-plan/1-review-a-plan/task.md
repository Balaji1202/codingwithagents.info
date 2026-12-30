importance: 4

---

# Review a plan

For the "edit tags" spec, an agent returns this plan. What would you change before approving it?

```markdown
1. Add BookmarkStore.setTags(id, tags): DELETE FROM bookmark_tags WHERE
   bookmark_id = ?; then insert each tag. Return the bookmark.
2. Add PUT /bookmarks/{id}/tags to the handler. Also add PATCH for adding a
   single tag, since it's a small extra.
3. Tests: add to BookmarkStoreTest. I'll update the existing tests that check
   tags if the new behavior changes them.
4. Refactor BookmarksHandler into one class per route while I'm in there,
   since it's getting long.
```
