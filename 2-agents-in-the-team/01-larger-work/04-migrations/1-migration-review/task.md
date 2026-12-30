importance: 5

---

# Review a schema change

An agent proposes this change so bookmarks can be sorted by how often they're opened. It appended it to `schema.sql`, which runs at every startup. Its tests pass on a fresh database.

```sql
ALTER TABLE bookmarks ADD COLUMN open_count integer NOT NULL DEFAULT 0;
ALTER TABLE bookmarks ADD COLUMN last_opened_at timestamptz DEFAULT now();
CREATE INDEX bookmarks_open_count_idx ON bookmarks (open_count DESC);
```

List the problems, and write the version you'd accept.
