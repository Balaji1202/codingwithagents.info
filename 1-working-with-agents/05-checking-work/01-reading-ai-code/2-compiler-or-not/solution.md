1. **`./build.sh` fails**: `cannot find symbol`. The cheapest kind of made-up API: Java's compiler checks every method call.
2. **`./test.sh` fails**, not the build. The SQL is just a string to the compiler. PostgreSQL rejects it when the query runs (`column "created" does not exist`), and `BookmarkStoreTest` calls `list`, so the test run catches it. Without that test, it would fail in production on the first list request.
3. **`./build.sh` fails**, because `javac` rejects an unknown option. In many other tools a made-up flag or config key is silently ignored, which is worse; check unfamiliar options against the tool's documentation.
4. **Neither.** The build compiles, and no test checks the HTTP status codes; the store tests don't go through the handler. You'd catch it only by reading the diff, or with a test or `curl` check of the API's responses. That's a gap worth noticing: behavior that matters to clients and has no test is where agent changes slip through.

The pattern: the further a mistake is from what the compiler checks, the more you depend on tests, and beyond the tests, on reading.
