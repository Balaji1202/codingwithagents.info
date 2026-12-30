Results on the repo from [Setup](info:setup):

1. **Killed.** Two checks fail ("default https port removed" and "other ports kept"):

```
  expected: https://example.com:8443/
  actual:   https://example.com/
UrlsTest: 12 passed, 2 failed
```

2. **Killed.** The "user info" check fails: `expected IllegalArgumentException, nothing was thrown`.

3. **Survives.**

```
UrlsTest: 14 passed, 0 failed
```

The "too long" test uses a URL far longer than the limit, so it can't tell `>` from `>=`. Nothing checks the boundary. The missing tests pin both sides of it:

```java
String prefix = "https://example.com/";
String atLimit = prefix + "a".repeat(Urls.MAX_LENGTH - prefix.length());
Check.equal(atLimit, normalize(atLimit), "exactly MAX_LENGTH is allowed");
Check.rejects(() -> normalize(atLimit + "a"), "one over MAX_LENGTH");
```

With these, mutant 3 is killed: `normalize(atLimit)` throws, and the test run stops with an `IllegalArgumentException` saying the URL is longer than 2048 characters.

Boundaries are the classic surviving mutant: tests tend to use values far from the edge, because they're easy to write. When you review an agent's tests (or your own), look for each limit in the code and check that something tests the value exactly at it and one past it.
