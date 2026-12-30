Problems, by principle:

**Headless**
- "Review this PR and fix any problems you find" is a vague, unversioned brief, with no output format and no "not checked" section. An unattended agent will interpret it freely.
- "Review and fix" combines two jobs. A reviewer that also edits is reviewing its own changes.

**Least privilege**
- The default token can push and merge. The agent can do both, whatever the prompt says.
- All tools enabled: arbitrary shell commands and network access in a job that has secrets.
- It runs on pull requests from forks, so anyone on the internet can put text in front of the agent (in the diff, commit messages or PR description), with a write-capable token and a database password in the job. That's the prompt-injection setup at its most dangerous.
- The staging database password is in the job. A review doesn't need it; tests that need it belong in a separate job without the agent.

**Budget**
- On every push: a busy pull request triggers many runs. No timeout, turn limit or spend limit is mentioned.

**Output**
- "Fix any problems" means the agent pushes commits to other people's branches, each push re-triggering CI (and the agent).

**Never auto-merge**
- It merges automatically when the agent finds nothing. "The agent found nothing" isn't "there is nothing", and nobody owns the merge.

A proposal:

> Run a review-only agent when a pull request is marked ready for review or gets the `agent-review` label, not on every push. Only for branches in our repository; for outside contributions, a maintainer adds the label after reading the diff. The job gets its own token that can read the repo and post comments, and no other secrets. The agent has read-only tools, a 10-minute timeout, a turn limit and a spend limit. Its brief lives in `ci/review-brief.md` and asks for at most 10 findings plus what it couldn't check. Output is one pull request comment. Merging stays manual, with a human approval required. After two weeks, we look at cost per run and how many findings were useful, and decide whether to keep it.
