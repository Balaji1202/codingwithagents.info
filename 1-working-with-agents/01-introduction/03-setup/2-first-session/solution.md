A typical log of a read-only session looks like this (yours will differ):

```text
read   README.md
list   src/bookmarks, test/bookmarks
read   src/bookmarks/Main.java
read   src/bookmarks/BookmarksHandler.java
read   src/bookmarks/BookmarkStore.java
read   src/bookmarks/Urls.java
search "normalize"
```

It probably didn't run anything: explaining code doesn't need it. If it asked to run `./test.sh`, that's reasonable too; with the allow list, it ran without a prompt.

A claim worth checking: "GET /bookmarks returns the newest 50." In `BookmarksHandler`, `LIST_LIMIT = 50`, and the SQL orders by `created_at DESC, id DESC`: true.

On the id question, a correct answer says that PostgreSQL takes the next value from the identity sequence *before* it detects the conflict, and sequence values are never given back, even when the row isn't inserted. If the agent instead said "ids don't skip" or "the 409 rolled back the sequence", it gave you a confident wrong answer. That's normal, and it's why [Why agents go wrong](info:why-agents-go-wrong) exists. You can settle it yourself: insert, insert a duplicate, insert again, and look at the ids.
