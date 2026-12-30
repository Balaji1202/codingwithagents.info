Problems:

1. **Not repeatable.** `schema.sql` runs at every startup. The second start fails with `column "open_count" of relation "bookmarks" already exists`, and so does `CREATE INDEX` without `IF NOT EXISTS`. A fresh test database hides this, because the tests run the file once.
2. **A wrong default for existing rows.** `last_opened_at ... DEFAULT now()` fills every existing bookmark with the time of the migration, as if each had just been opened. Bookmarks that were never opened should be `NULL`. That's a data-meaning problem no test catches, and once the column is filled you can't tell real values from fake ones.
3. **Locking on a big table.** In Postgres 11 and later, adding a column with a non-volatile default (a constant like `0`, or `now()`, which is evaluated once) doesn't rewrite the table. A volatile default such as `clock_timestamp()` or `random()` would rewrite every row under a lock, and an agent can swap one for the other without noticing. And `CREATE INDEX` without `CONCURRENTLY` blocks writes to the table while it builds. On a large table, both deserve a look before they run on every instance at startup. (`CREATE INDEX CONCURRENTLY` can't run inside a transaction, which matters if your migration tool wraps each file in one.)

A version to accept for this repo:

```sql
ALTER TABLE bookmarks ADD COLUMN IF NOT EXISTS open_count integer NOT NULL DEFAULT 0;
ALTER TABLE bookmarks ADD COLUMN IF NOT EXISTS last_opened_at timestamptz;   -- NULL = never opened
CREATE INDEX IF NOT EXISTS bookmarks_open_count_idx ON bookmarks (open_count DESC);
```

And two things for the brief or the review, not the SQL:

- "Done when: ./test.sh passes twice in a row against the existing `bookmarks_test` database."
- For a production table of any size: say how many rows it has, and ask what each statement locks and for how long. If nobody knows, measure it on a copy first.
