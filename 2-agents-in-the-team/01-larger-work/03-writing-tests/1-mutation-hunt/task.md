importance: 5

---

# Hunt for surviving mutants

In your bookmarks repo, make each of these changes to `src/bookmarks/Urls.java` one at a time, run `UrlsTest`, and revert:

1. In the default-port check, change `port == 443` to `port == 8443`.
2. Change `if (uri.getRawUserInfo() != null)` to `if (false)`.
3. Change `trimmed.length() > MAX_LENGTH` to `trimmed.length() >= MAX_LENGTH`.

Which mutants survive? For each survivor, write the missing test.

To run one test class after a change: `./build.sh && java -cp "out:lib/*" bookmarks.UrlsTest`.
