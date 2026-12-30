`./test.sh` passes as before:

```
UrlsTest: 14 passed, 0 failed
JsonTest: 12 passed, 0 failed
BookmarkStoreTest: 11 passed, 0 failed
All tests passed.
```

The query against the real database fails:

```
psql: error: connection to server at "127.0.0.1", port 5432 failed: FATAL:  permission denied for database "bookmarks"
DETAIL:  User does not have CONNECT privilege.
```

Without the `REVOKE CONNECT ... FROM PUBLIC` line, the connection would succeed (every role can connect to every database by default) and the query would fail one step later, with `permission denied for table bookmarks`, because the table belongs to `postgres`. Both stop the agent's credential from reading your data; revoking `CONNECT` stops it earlier.

`-h 127.0.0.1` matters in the command: inside the container, connections over the local socket are trusted without a password, so `psql -U bookmarks_agent` without `-h` would skip the password check.

`./run.sh` from this shell fails, because the API needs the `bookmarks` database. That's expected: the agent's shell is for building and testing. Run the API from your own shell.
