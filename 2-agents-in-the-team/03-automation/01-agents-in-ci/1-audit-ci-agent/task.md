importance: 5

---

# Audit a CI agent setup

A teammate proposes this for the bookmarks repo and asks for your review:

> On every push to any pull request, including from forks, CI runs our agent with the prompt "Review this PR and fix any problems you find." The job uses the default CI token, which can push to branches and merge pull requests. The agent has all its tools enabled so it can run the tests. If the agent's review finds no problems and the tests pass, the job merges the pull request automatically, so small fixes don't wait for a human. The job also has our staging database password, because some tests need it.

List every problem you see, grouped by the five principles in this article, and write a short proposal for what you'd do instead.
