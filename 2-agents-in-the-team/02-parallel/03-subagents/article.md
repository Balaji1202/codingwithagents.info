# Subagents

You're in the middle of a session adding tags to the bookmarks API. The agent has read half the codebase, drafted a plan, and written the schema change. Now you want two side jobs done:

- **Research:** "How does every query in `BookmarkStore` build its column list? I need to add tags to all of them."
- **Review:** "Read the diff so far, cold, and tell me what's wrong with it."

You could ask the same agent. But the research means reading every file again and dumping the results into a context that's already full, and a review by the agent that wrote the code is a review by the one reader most likely to see what it meant rather than what it wrote.

A **subagent** is a second agent that the main agent starts for one job. It gets its own fresh context and a brief, does the job with its own tool calls, and returns only a short report. The main agent's context gets the conclusion, not the hundred file reads behind it.

[aiengineering.info's multi-agent article](https://balaji1202.github.io/aiengineering.info/multi-agent.html) explains how this works inside: a subagent is a tool whose implementation is another agent loop. This article is about when to use one in coding work, and how to keep the report trustworthy.

## Two good uses

### Research that would flood the context

Questions that need a lot of reading but have a short answer are the classic subagent job:

- "Find every place that reads `created_at` and say how each one uses it."
- "Which tests touch the database, and which tables do they write?"
- "Read the Postgres documentation on `websearch_to_tsquery` and summarize how it treats quotes, `or` and `-`."

Each of these might involve dozens of file reads or a long web page. In the main session, all of that text stays in the context, pushing out things that matter, and the agent gets worse at the actual task ([What the agent sees](info:what-it-sees)). Delegated, the main session receives a paragraph.

### A review by a fresh reader

A reviewer subagent hasn't seen the conversation that led to the code. It doesn't know which shortcuts were agreed, which edge case "we'll handle later", or what the code was *meant* to do. It sees only the diff and whatever you put in its brief. That's a weakness for judging intent and a strength for catching what the code actually does.

A brief for a review subagent:

```text
Review the uncommitted changes in this repo (git diff). You have not seen
the conversation that produced them; judge only what's in the diff and the
files it touches.

Check against the checklist in docs/review-checklist.md. In particular:
- SQL uses PreparedStatement parameters only.
- No test was modified to make it pass.
- New behavior has a test that would fail without the change.

Report: a list of findings, each with file, line, severity (must-fix /
should-fix / nit) and one sentence of reasoning. Say "no findings" for a
checklist item that passes. Don't change any files.
```

The last line matters. A reviewer that can also edit tends to "fix" what it finds, and then you're reviewing the reviewer's changes too.

## Writing a subagent's brief

A subagent knows only what its brief says. Everything from [Writing a task brief](info:task-briefs) applies, and three things matter even more:

- **State the question precisely.** "Look into the queries" returns a tour of the code. "List each SQL string in `BookmarkStore` with the method it's in and its column list" returns something you can use.
- **Ask for evidence.** File names, line numbers, quotes from the docs. A summary with references can be checked; a summary without them has to be trusted.
- **Say what not to do.** Read-only for research and review. Restrict its tools if your agent tool allows it.

When the main agent writes the brief for you (most tools let the agent decide to start a subagent), look at the brief it wrote. A vague brief from the main agent is the most common reason a subagent comes back with something unhelpful.

## The report is a lossy summary

Everything the subagent learned passes through a few paragraphs on the way back. That's the point (it keeps the main context small) and also the risk.

- **Detail gets dropped.** A research subagent that read twelve files may report the four that seemed relevant. If the fifth mattered, nothing in the report tells you it existed. Asking for "every place", with counts ("found 7 queries in 2 files"), makes omissions easier to spot.
- **Confidence gets added.** "All queries use the same column list" sounds certain. It may mean "the three I looked at did". Ask the subagent to say what it didn't check.
- **The question shapes the answer.** If the brief says "confirm that the bug is in `Urls.normalize`", you'll usually get a confirmation. Ask open questions ("where could this bug be?") when you want an independent view.

```warn header="Don't stack unverified reports"
A subagent's report is a claim, not a fact. If the main agent acts on it directly (edits seven queries because the report listed seven), an error in the report becomes an error in the code. For anything that drives changes, spot-check the report: open two of the listed locations yourself, or have the main agent verify the list before editing.
```

## Costs

Subagents aren't free:

- **Tokens.** Each subagent reads files the main agent may also read, so total usage goes up, often by a lot. Running several in parallel multiplies it.
- **Time to set up.** For a question that takes one `grep`, a subagent is slower than asking the main agent to run `grep`.
- **Lost context.** The subagent doesn't know what the main session knows. Facts you established an hour ago have to go into its brief, or it rediscovers them (or gets them wrong).

A rule of thumb: use a subagent when the job needs a lot of reading but returns little, or when you specifically want a reader without the main session's assumptions. For quick lookups, ask the main agent. For big, separate pieces of work, a separate session in its own worktree is often better than a subagent, because you can review and steer it directly ([Running several sessions](info:parallel-sessions)).

## Subagents in practice

Here's how the tags session might use them. Midway, you ask: "Before you change the queries, have a subagent list every SQL statement in `BookmarkStore` with its columns. Then have a separate subagent review the diff when you're done, using the review checklist."

The research report:

```text
Found 4 SQL statements in src/bookmarks/BookmarkStore.java (no SQL elsewhere in src/):
- add (line 59): INSERT ... RETURNING id, url, title, created_at
- find (line 75): SELECT id, url, title, created_at ... WHERE id = ?
- list (line 87): SELECT id, url, title, created_at ... ORDER BY created_at DESC, id DESC LIMIT ?
- delete (line 104): DELETE ... WHERE id = ?
Three return the same four columns, all read by read(ResultSet) at line 110.
Not checked: test/ in detail. Noticed BookmarkStoreTest runs TRUNCATE bookmarks at line 17.
```

That's useful: the count, the locations, the shared `read` method, and a note about what it didn't check. The note about `TRUNCATE` turns out to matter: the new `bookmark_tags` table will need to be truncated too. The review report later catches a missing test for deleting a tagged bookmark. Both are small, specific and checkable, which is what you want from a subagent.

```smart header="Today's tools"
Claude Code lets the main agent start subagents on its own, and lets you define named subagents as Markdown files in `.claude/agents/`, with a frontmatter `name` and `description` (which the main agent reads to decide when to use it), and optionally the `tools` it may use and the `model` it runs on. A reviewer limited to read-only tools is a common first one. Other tools offer similar features under different names, or let you run a second session for the same purpose. The ideas above apply to all of them: a precise brief, read-only where possible, evidence in the report, and a spot-check before acting.
```

A definition file for the reviewer above might look like this (`.claude/agents/reviewer.md`):

```markdown
---
name: reviewer
description: Reviews uncommitted changes against docs/review-checklist.md. Use after a task is done, before committing. Read-only.
tools: Read, Grep, Glob, Bash
---

You review diffs you did not write. Run `git diff` to see the changes.
Judge only what is in the diff and the files it touches.

Check every item in docs/review-checklist.md. For each finding, give file,
line, severity (must-fix / should-fix / nit) and one sentence of reasoning.
For checklist items that pass, say so. Never edit files.
```

`Bash` is in the tool list so it can run `git diff`; "never edit files" is an instruction, not an enforcement, so pair it with your tool's permission settings ([Permissions, approvals and sandboxes](info:permissions-sandboxes)) if it matters.

## Summary

- A subagent is a second agent started for one job, with its own fresh context, that returns a short report.
- Use one for research that needs much reading but has a short answer, and for review by a reader who didn't write the code.
- Brief it precisely, ask for evidence and counts, ask what it didn't check, and keep it read-only.
- The report is a lossy summary that can drop detail, add confidence and echo the question; spot-check before acting on it.
- Subagents cost tokens, setup time and shared context. For quick lookups ask the main agent; for big separate work, use a separate session.
