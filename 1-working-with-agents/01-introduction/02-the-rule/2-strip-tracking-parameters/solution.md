One good implementation adds a helper to `Urls.java` (and `import java.util.StringJoiner;`):

```java
/** Drops utm_* parameters; returns "" or "?" plus the parameters that are left. */
static String withoutTracking(String rawQuery) {
    if (rawQuery == null || rawQuery.isEmpty()) {
        return "";
    }
    StringJoiner kept = new StringJoiner("&");
    for (String param : rawQuery.split("&")) {
        String name = param.split("=", 2)[0];
        if (!name.toLowerCase(Locale.ROOT).startsWith("utm_")) {
            kept.add(param);
        }
    }
    return kept.length() == 0 ? "" : "?" + kept;
}
```

and uses it in `normalize`:

```java
String query = withoutTracking(uri.getRawQuery());
```

The checks added to `UrlsTest`:

```java
Check.equal("https://example.com/a", normalize("https://example.com/a?utm_source=news"),
        "only parameter is tracking");
Check.equal("https://example.com/a?id=7&page=2",
        normalize("https://example.com/a?utm_source=x&id=7&UTM_Medium=y&page=2"),
        "tracking removed, others kept in order");
Check.equal("https://example.com/a?utmost=1", normalize("https://example.com/a?utmost=1"),
        "utm without underscore is kept");
Check.equal("https://example.com/a", normalize("https://example.com/a?"), "empty query dropped");
```

```
UrlsTest: 18 passed, 0 failed
```

Why it's built this way:

- It works on the **raw** query (`getRawQuery`), so an encoded `&` inside a value (`%26`) isn't mistaken for a separator, and the output keeps the original encoding.
- `split("=", 2)` takes the name even when a value contains `=`.
- The `utmost=1` check guards against a prefix test without the underscore, a bug an agent review is likely to point out.
- Lowercasing only the *name* for the comparison keeps the URL itself unchanged.

A useful agent review of a first draft might have said: "What happens with `?utm_source=x` and nothing else? You return `?`." Finding that bug from a hint, rather than from a rewrite, is where the learning happens.
