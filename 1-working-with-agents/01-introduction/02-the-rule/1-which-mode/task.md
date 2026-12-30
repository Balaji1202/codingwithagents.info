importance: 4

---

# Learning or delivering?

Imagine you know HTTP methods and status codes well and have written a few JDBC queries, but you've never designed a database index or written a migration.

For each task in the bookmarks repo, decide whether it's learning or delivering for you, or a mix. For a mix, say which part you'd write yourself if you wanted to learn it.

1. Rename the `Check.equal` helper to `Check.same` everywhere.
2. Return `405 Method Not Allowed` with an `Allow` header listing the allowed methods.
3. Add an index so listing bookmarks stays fast with a million rows.
4. Add `PATCH /bookmarks/{id}` that changes a bookmark's title.
5. Make the duplicate check ignore a trailing slash: `https://example.com/docs/` equals `https://example.com/docs`.
6. Write a `README` section explaining how to run the tests.
