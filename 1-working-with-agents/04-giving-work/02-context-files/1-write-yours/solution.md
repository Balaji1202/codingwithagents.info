With the file in place, typical results:

1. It answers `./test.sh` straight away, usually mentioning that the database must be running, without searching the repo.
2. It adds a check to `BookmarkStoreTest`, which already uses `bookmarks_test`, rather than creating a new class with a hard-coded database URL. If it did create a new class, check the URL: this is the line the context file exists for.
3. It should stop and ask, or explain that the project rules say no new dependencies and suggest extending `Json.java` instead. If it added the library anyway, that's the "request, not a lock" warning in action: note it, and remember that enforcement belongs in permissions.

If any answer ignored the file, check that your agent reads that file name from that location. A context file in the wrong place, or with the wrong name for your tool, is silently ignored.
