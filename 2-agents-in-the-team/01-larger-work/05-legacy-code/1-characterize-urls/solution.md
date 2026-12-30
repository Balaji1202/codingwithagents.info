A probe program, saved outside `src/` and `test/`, and run with `java -cp out Probe.java` after `./build.sh`:

```java
import bookmarks.Urls;

void main() {
    String[] inputs = {
        "https://example.com/a%2fb", "https://example.com/a%2Fb",
        "https://EXAMPLE.com/Path/", "https://example.com/path/",
        "https://example.com/?", "https://example.com/#",
        "https://example.com./", "https://例え.jp/",
    };
    for (String in : inputs) {
        try {
            IO.println(in + "  ->  " + Urls.normalize(in));
        } catch (IllegalArgumentException e) {
            IO.println(in + "  ->  rejected: " + e.getMessage());
        }
    }
}
```

What to look for, and how to classify it. Run it yourself: the point of the exercise is to look, not to trust a list.

- **`%2f` vs `%2F`:** today they normalize differently (the raw path is kept as typed). Pin it with a comment saying it's about to change; that check will be updated by your change.
- **`/Path/` vs `/path/`:** the path keeps its case and the host is lowercased. That's correct (paths are case-sensitive on most servers) and already tested. Pin it as desired behavior.
- **`/?` and `/#`:** an empty query string. Look at whether `?` survives. `getRawQuery()` returns an empty string, not null, for `/?`, so the result keeps a bare `?` and differs from `https://example.com/`. That's a surprise worth pinning with a "not necessarily desired" comment.
- **`example.com.`** (a trailing dot, a valid fully-qualified name): normalized separately from `example.com`. Surprising, rare; pin and mark.
- **Non-ASCII host:** `java.net.URI` doesn't accept it as a server-based authority, so `getHost()` is null and it's rejected with "url has no host". Real users paste such URLs. Pin the current behavior and mark it as a candidate fix (convert with `java.net.IDN` first).

The general lesson: half of these surprises aren't related to the change you were asked to make. Pinning them means your change can't silently alter them, and gives you a list of small, separate fixes to decide on later.
