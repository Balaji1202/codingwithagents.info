importance: 4

---

# A hook for "never edit a test to make it pass"

The bookmarks context file says "Never edit a test to make it pass." Write a before-tool-call hook for file edits and writes that blocks changes to *existing* files under `test/`, while still allowing the agent to create new test files. Test it by piping JSON into it, as in the article.

Then answer: what legitimate work does this hook get in the way of, and how would you handle that?
