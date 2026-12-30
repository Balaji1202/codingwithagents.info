importance: 5

---

# Test first, then delegate

Do the title-cleaning change from this article in your bookmarks repo:

1. Write `TitleTest` (yourself), add it to `test.sh`, run it, and see it fail.
2. Commit the test.
3. Brief the agent to implement `cleanTitle` without touching `test/` or `test.sh`.
4. Confirm with `git diff HEAD -- test/ test.sh` that the tests didn't change, and run `./test.sh`.
5. Break `cleanTitle` on purpose (for example, remove the `replaceAll`) and check which checks fail.

Then add one more check that the article's tests miss, and decide what the right behavior is.
