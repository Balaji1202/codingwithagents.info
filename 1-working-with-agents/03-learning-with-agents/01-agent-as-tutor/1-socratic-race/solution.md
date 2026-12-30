A correct answer:

> Both inserts try to add a row with the same `normalized_url`. The unique index allows only one: the first to insert gets its row, and the second waits until the first commits, then sees the conflict, inserts nothing, and `RETURNING` gives no row. So one request gets `201` and the other `409`; both can't succeed because the database, not the Java code, enforces uniqueness.

The key idea is that the check and the insert are **one statement**, so there's no gap between "is it there?" and "insert it" for another request to slip into. Compare a version that first runs `SELECT ... WHERE normalized_url = ?` and then `INSERT`s if nothing was found: two requests can both see "nothing", and the second insert then fails with a unique-violation error, which the handler would turn into a `500`.

If your Socratic session got you to that comparison, it went well. A good question to have been asked along the way: "What would happen without the `UNIQUE` constraint?" (Without it, `ON CONFLICT (normalized_url)` doesn't even run: PostgreSQL rejects it because there's no unique index to define the conflict.)

If you want to see the waiting for yourself, open two `psql` sessions, run `BEGIN;` and the same `INSERT` in both, and then `COMMIT;` the first.
