A typical trace is the one in the article: search, read, edit, run, answer. Some agents read the file directly without searching; some also read `Urls.java` to check what `normalize` does with ports; some run `./build.sh` before `./test.sh`. All are reasonable.

1. The **run** step. Everything before it was the agent working from text it had read; the test output is the first evidence about whether the change works.
2. In the transcript, a real run appears as a tool call followed by its output (`UrlsTest: 15 passed, 0 failed`). If the final answer says "all tests pass" but there's no run step with that output above it, the claim is unsupported. Agents occasionally say they ran something they didn't, especially late in a long session.

`git diff` should show a two-line addition to `UrlsTest.java` and nothing else. If it touched other files, ask yourself why; that's [scope creep](info:why-agents-go-wrong), and it's worth catching early.
