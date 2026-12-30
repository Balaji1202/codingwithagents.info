It's a symptom fix. The cause is that any `utm_` parameter wipes out the *whole* query string. The change exempts one site, so:

- `https://www.youtube.com/watch?v=a&utm_source=x` now keeps `?v=a&utm_source=x`, so it no longer ignores tracking parameters for YouTube at all.
- Every other site still has the bug: `https://shop.example.com/item?id=1&utm_source=x` and `?id=2&utm_source=x` still collide.
- `query.contains("utm_")` also matches a parameter that merely contains that text, such as `?q=utm_guide`.

The new test passes because it tests the reported URLs, not the rule.

A reply:

```text
This exempts youtube.com instead of fixing the cause. The bug is that any
utm_ parameter removes the entire query string, on every site.

Please:
1. Add failing tests for a non-YouTube URL: ?id=1&utm_source=x and
   ?id=2&utm_source=x must normalize differently, and ?id=1&utm_source=x
   must equal ?id=1.
2. Explain in one paragraph what the correct rule is.
3. Then change normalize() so only parameters whose name starts with utm_ are
   removed and the others are kept in order. No host-specific cases.
```

A good test for any fix: would it still be correct for a URL the bug report didn't mention?
