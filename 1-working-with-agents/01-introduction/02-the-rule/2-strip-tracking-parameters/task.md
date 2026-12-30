importance: 4

---

# Strip tracking parameters

In the bookmarks repo from [Setup](info:setup), change `Urls.normalize` so that query parameters whose name starts with `utm_` (in any case) are dropped. Other parameters stay, in their original order. If no parameters are left, the `?` goes too.

```
https://example.com/a?utm_source=news            ->  https://example.com/a
https://example.com/a?utm_source=x&id=7&page=2   ->  https://example.com/a?id=7&page=2
```

Try it as a learning task: use the agent only to explain, to list edge cases, and to review your code, and write the method and the test checks yourself. Finish with `./test.sh` passing, then ask the agent to quiz you.
