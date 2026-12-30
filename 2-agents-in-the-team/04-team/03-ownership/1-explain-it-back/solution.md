An example for the tracking-parameter fix:

```markdown
### Keep non-tracking query parameters when ignoring utm_*

Saving a second YouTube video from a newsletter returned 409, because
`Urls.normalize` dropped the whole query string whenever any `utm_` parameter
was present, so `?v=a&utm_source=x` and `?v=b&utm_source=x` became the same URL.

Now only parameters whose name starts with `utm_` are removed; the others are
kept in their original order.

Verified: a new UrlsTest case for `?v=abc&utm_source=news`, the reproduction
from the bug report, and `git bisect` to confirm which commit introduced it.

Risk: existing rows keep their old normalized_url, so two bookmarks that were
wrongly treated as one stay that way, and a URL saved before the fix may not
match the same URL saved after. Parameter order still matters (`?a=1&b=2` and
`?b=2&a=1` differ).
```

Comparing with the diff is the point of the exercise. Typical things people discover:

- **A detail they misremembered**, such as whether the filter checks the parameter *name* or the whole `name=value` string. (The fix checks `param.startsWith("utm_")`, which is the whole `name=value` pair. For a name starting with `utm_` that's the same thing.)
- **A risk they hadn't thought of until writing it down**, like the existing rows above. Writing "what could go wrong" forces it.
- **A part they can't explain at all.** That's the signal from this article: you didn't own that part yet. Go back and understand it before the next change in that area.

If your description matched the diff and you could name real risks, you own the change. If not, you've found exactly where to look.
