```
   24858 total
```

About 25,000 characters, so roughly 6,000 to 8,000 tokens: well within any current context window. A failing run of `./test.sh` prints only a few lines (the failed check, expected and actual, and a summary), so a few dozen tokens.

In this repo, neither is a real risk; what fills a long session is the *repetition*: the agent rereading files after each edit, plus your back-and-forth. In a repository with 2,000 files the picture flips. The agent can't read everything, so **what it chooses to read** decides what it knows, and output gets riskier too: a full build or test run of a large project can print thousands of lines. Pointing it at the right files and running narrow commands (one test class, not the whole suite) matter much more there.

The four-characters rule is only an estimate. If you want exact numbers, most model providers offer a token-counting endpoint or show token usage per request.
