importance: 4

---

# Characterize Urls.normalize

You're about to change `Urls.normalize` so it also lowercases percent-escapes in the path (`%2f` and `%2F` should count as the same URL).

Before changing anything, run a probe on the current code with at least these inputs, record what happens, and decide which results you'd pin as characterization tests and which you'd mark as "current behavior, not necessarily desired":

```text
https://example.com/a%2fb
https://example.com/a%2Fb
https://EXAMPLE.com/Path/
https://example.com/path/
https://example.com/?
https://example.com/#
https://example.com./
https://例え.jp/
```

You can do this with an agent ("write a throwaway program that prints input -> result") or by hand with a small program like `Repro.java` in [Debugging](info:debugging).
