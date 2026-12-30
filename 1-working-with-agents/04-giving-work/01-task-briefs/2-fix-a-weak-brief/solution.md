"Smarter" is a goal-shaped hole: the agent will fill it with whatever URL normalization rules are common in code it has seen, some of which are wrong for bookmarks. Decide first. For example:

1. Drop `utm_*` tracking parameters. Risk: low; they don't change the page.
2. Treat `www.example.com` and `example.com` as the same. Risk: usually the same site, but not always; some organizations serve different content on each.

Say you choose only the first. The brief:

```text
Goal: saving https://example.com/a?utm_source=news when https://example.com/a
is already saved should be a 409 duplicate.

Context: normalization is in Urls.normalize; tests are in UrlsTest.

Constraints:
- Drop query parameters whose name starts with "utm_", any case. Keep all
  other parameters, in their original order. If none are left, drop the "?".
- Don't change anything else normalize does. In particular, paths stay
  case-sensitive.
- Don't edit existing checks in UrlsTest; add new ones.

Done when: UrlsTest has checks for a utm-only query, utm mixed with other
parameters, uppercase UTM_, a parameter like "utmost" (kept), and an empty
query. ./test.sh passes; show me the diff.
```

Notice the line "paths stay case-sensitive" and "don't edit existing checks". They prevent the exact failure from [Why agents go wrong](info:why-agents-go-wrong), where the agent lowercased the whole URL and changed the test.
