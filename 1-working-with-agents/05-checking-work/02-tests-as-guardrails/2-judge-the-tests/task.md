importance: 4

---

# Judge the agent's tests

You asked an agent to "write tests for Urls.normalize". It added these checks. For each, say whether it's useful, weak, or worthless, and why.

```java
Check.equal("https://example.com/", normalize("https://example.com/"), "simple url");
Check.equal(normalize("HTTP://EXAMPLE.COM/"), normalize("http://example.com/"), "case");
Check.isTrue(normalize("https://example.com/a#b") != null, "fragment");
Check.equal("https://example.com/a", normalize("https://example.com/a#b"), "fragment removed");
Check.isTrue(normalize("https://example.com:443/").length() > 0, "port");
Check.rejects(() -> normalize("mailto:bob@example.com"), "mailto rejected");
```
