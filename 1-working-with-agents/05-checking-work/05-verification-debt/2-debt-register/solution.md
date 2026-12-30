For a bookmarks repo set up by copying the code from Setup, an honest register might be:

| File | State | Why |
|---|---|---|
| `Urls.java` | Understood | Read it closely in the tutor and explain-back tasks |
| `BookmarkStore.java` | Partly | The SQL is clear; transaction and connection behavior isn't |
| `BookmarksHandler.java` | Partly | Routing is clear; what happens on an uncaught exception isn't |
| `Json.java` | Unknown | Copied, never studied |
| `build.sh`, `test.sh` | Understood | Short, and you've run them many times |

Questions for the two riskiest:

`BookmarkStore.java`: What happens if the database restarts between two requests? Is each `add` its own transaction? What happens if two `delete`s of the same id run at once?

`BookmarksHandler.java`: What does a client receive if a `RuntimeException` escapes `handle`? What happens with a body larger than 16 KiB but sent slowly? What does `GET /bookmarks/` (with a trailing slash) return?

Ranking by risk matters more than completeness: `Json.java` is "unknown" but small, and the handler faces every request, so the handler's questions may be worth answering first.
