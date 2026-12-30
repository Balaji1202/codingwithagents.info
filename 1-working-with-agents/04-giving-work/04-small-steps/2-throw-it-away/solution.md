A vague brief usually produces a wide diff, for example:

```text
 src/bookmarks/BookmarksHandler.java | 48 ++++++++++------
 src/bookmarks/BookmarkStore.java    | 22 ++++---
 src/bookmarks/Json.java             | 15 +++--
 src/bookmarks/ApiException.java     | 31 ++++++++++
```

To discard it:

```bash
git restore .
git clean -n        # shows: Would remove src/bookmarks/ApiException.java
git clean -f
git status          # nothing to commit, working tree clean
```

`git restore` alone would have left `ApiException.java` behind, and the next build might have failed on it, or worse, compiled it in.

A specific brief for one real improvement:

```text
Uncaught RuntimeExceptions in BookmarksHandler.handle currently produce no
JSON response. Add a catch for RuntimeException that logs the exception and
returns 500 {"error":"internal error"}, like the SQLException case. Change
only BookmarksHandler.java. Done when ./test.sh passes and you've shown me
the diff.
```

Throwing away twenty minutes of agent work feels wasteful. It isn't: the cost was the agent's time, and the lesson (what you actually wanted) is now in the brief.
