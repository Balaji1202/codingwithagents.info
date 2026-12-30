importance: 5

---

# Trace a session

Commit your work, then give your agent the task from the article:

```text
Add a check to UrlsTest that a non-default port is kept for http too, e.g.
http://example.com:8080/. Run the tests.
```

Write down every step it took as `read`, `search`, `edit`, `run`, or `answer`, with a few words each. Then answer:

1. Which step gave the agent information it couldn't have guessed?
2. Did it run the tests itself, or only say it did? How can you tell from the transcript?

Afterwards, look at `git diff` and run `./test.sh` yourself.
