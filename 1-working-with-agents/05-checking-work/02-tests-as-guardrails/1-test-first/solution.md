Steps 1 to 4 should go as in the article: a compile error first, a short implementation, an empty `git diff HEAD -- test/ test.sh`, and:

```
UrlsTest: 14 passed, 0 failed
JsonTest: 12 passed, 0 failed
TitleTest: 5 passed, 0 failed
BookmarkStoreTest: 11 passed, 0 failed
All tests passed.
```

For step 5, removing `.replaceAll("\\s+", " ")` makes exactly one check fail: "runs of whitespace become one space". The trimming check still passes because `strip()` is still there. That's good: each check tests one thing, so a failure tells you what broke.

Checks the article's tests miss, with a decision for each:

- **Length after cleaning.** A title of 310 characters that's 295 after collapsing spaces: accept it (the stored title is what counts). That's what the implementation does; add a check so it stays that way.
- **Non-breaking spaces.** `"JEP\u00A0444"`: Java's `\s` doesn't match U+00A0 by default, so it's kept as is. Is that right? Titles copied from web pages often contain them. If you want them collapsed too, add a check for it first, see it fail, then change the pattern (for example, `(?U)\\s+`, which uses Unicode whitespace). That's a decision; make it on purpose.
