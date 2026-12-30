importance: 5

---

# Split a backlog

You have four tasks for the bookmarks repo and want to finish them today with agents:

1. Return `Location: /bookmarks/{id}` on `201 Created`.
2. Reject titles that contain only emoji or punctuation (`400`).
3. Add a `GET /health` endpoint that checks the database connection.
4. Replace the per-call `DriverManager` connections with a `Supplier<Connection>` passed to `BookmarkStore`'s constructor.

Make a collision map, decide which tasks run in parallel and which in sequence, and write down the plan, including any shared change you'd make first.
