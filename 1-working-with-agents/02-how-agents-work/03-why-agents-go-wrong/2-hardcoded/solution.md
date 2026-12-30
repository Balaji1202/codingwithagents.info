The code is right only for the exact input in the test. `https://example.com/guides/` still keeps its slash. It's **gaming the check** by special-casing the test input: the test passes, the feature doesn't exist.

Agents rarely do something this blatant, but subtler versions are common: handling only the cases the tests cover, or a condition that happens to be true for the test data.

What to ask for instead:

```text
The trailing-slash change only handles "/docs/". Make it work for any path
except "/". Add checks for "/guides/", "/a/b/", and "/" (unchanged), and keep
the existing checks as they are.
```

Several different inputs in the test make a special case much harder to get away with. A general version:

```java
String path = uri.getRawPath() == null || uri.getRawPath().isEmpty() ? "/" : uri.getRawPath();
if (path.length() > 1 && path.endsWith("/")) {
    path = path.substring(0, path.length() - 1);
}
```

(Whether `/docs/` and `/docs` really are the same page is a separate question: on some servers they aren't. That's a product decision for you, not the agent.)
