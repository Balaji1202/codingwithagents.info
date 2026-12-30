importance: 4

---

# A credential for the agent

Create the `bookmarks_agent` role from this article in your `se-postgres` container. Start a new shell with only `PGUSER=bookmarks_agent` and its password exported, and run `./test.sh` from it.

Then, from the same shell, try to read your real bookmarks:

```bash
docker exec -e PGPASSWORD="$PGPASSWORD" se-postgres psql -h 127.0.0.1 -U bookmarks_agent -d bookmarks -c 'SELECT count(*) FROM bookmarks'
```

What happens? Use this shell for your agent sessions from now on.
