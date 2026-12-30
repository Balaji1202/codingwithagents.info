# Keeping your skills sharp

Imagine the agent is unavailable for an afternoon: the service is down, or you're on a machine where it isn't allowed. A bug report comes in: listing bookmarks returns the oldest ones instead of the newest. The fix is one line of SQL. You stare at `ORDER BY created_at DESC, id DESC` and aren't sure, any more, which direction `DESC` sorts, or why there are two columns.

Skills you don't use fade. Agents are very good at removing the everyday repetitions that keep skills in use. This article is about putting some of them back, on purpose, at a cost you choose.

## Why skills fade with an agent

You keep a skill by using it: retrieving it from memory, applying it, and getting feedback when you're wrong. Delegating a task skips all three. Reading the agent's correct SQL feels like practice, but recognizing a right answer is much easier than producing one, and it's producing that keeps the skill.

That doesn't mean you should stop delegating. It means that if a skill matters to you, it needs some practice that the agent doesn't do for you. Here are ways to get it, from cheapest to most effort.

## Predict before you look

The cheapest practice fits into work you're delegating anyway. Before you read the agent's diff, spend one minute predicting it:

```text
Task: add an optional ?limit= parameter to GET /bookmarks.

My prediction, before reading the diff:
- BookmarksHandler.list reads ex.getRequestURI().getRawQuery()
- splits on & and =, finds "limit", parses it with Integer.parseInt
- out of range or not a number → IllegalArgumentException → 400
- passes it to store.list(limit); BookmarkStore unchanged
```

Then compare. Where the diff differs, one of you was wrong or one of you thought of something the other didn't. Either way, you learned something, and your review is sharper because you know what you expected.

## Rewrite from memory

After you accept a delegated change in a topic you want to keep, close the diff and rewrite the core of it from memory, in a scratch file. Ten minutes. Then compare with what was committed.

This is close to what the agent took away: retrieving the idea and producing the code. It's surprisingly hard the first few times, which is exactly why it works.

## Explain it back

You met this in [Using the agent as a tutor](info:agent-as-tutor): explain a piece of code in your own words and have the agent check it strictly. It works for keeping skills as well as learning them. Pick a piece of code you delegated last week and explain it without looking. The gaps show you what didn't stick.

## Ask for exercises

The agent is good at producing practice material sized to you. Ask for exercises, not solutions:

```text
Give me five SQL exercises on the bookmarks table, from easy to hard, that
practice ORDER BY, LIMIT, GROUP BY, and date functions. Don't show the
solutions. After I answer each, run my query against bookmarks_test and tell
me if it's right.
```

Running your query against the real database, rather than having the agent judge it by reading, gives you honest feedback. Good exercises are slightly too hard: you should get some wrong.

## Sessions without the agent

The strongest practice is doing real work with no agent at all: a bug fix, a small feature, a refactor, from start to finish. Some people set aside one task a week; some keep one area, such as SQL or concurrency, agent-free while they're learning it.

You'll be slower, and the first sessions can be uncomfortable. That discomfort tells you which skills have faded. Write them down; they're the topics to practice.

```smart header="Choose what to keep"
You don't need to keep every skill sharp. Few people need to write a JSON parser by hand, and it's reasonable to let that fade. Decide which skills matter for your work and your goals, such as SQL, debugging, reading code, or designing APIs, and spend your practice there.
```

## Keep reading other people's code

Reviewing code is a skill too, and it's the one agents make *more* important. Read your colleagues' pull requests even when you're not the reviewer. Read the source of a library you use. Read agent diffs line by line instead of skimming them ([Reviewing a diff](info:reviewing-a-diff)). Each is practice at spotting what's wrong, the exact skill that keeps agent-written code safe.

## A simple log

To see whether this is working, keep a short list of the skills you care about, and once a month mark each one honestly:

```text
skill                         without the agent?
SQL: joins, GROUP BY          yes
SQL: indexes, EXPLAIN         with notes
JDBC transactions             no
reading stack traces          yes
HTTP status codes             yes
```

"No" isn't a failure; it's a pointer to what to practice next, or a conscious decision to let it go.

## Summary

- Skills stay sharp through producing, not recognizing; delegating skips the producing.
- Predict the diff before reading it: cheap practice inside work you're delegating anyway.
- Rewrite delegated core logic from memory, and explain code back to be checked.
- Ask the agent for exercises, and check your answers by running them.
- Agent-free sessions show which skills have faded. Choose which skills to keep, and practice those.
- Keep reading code, your colleagues' and the agent's, line by line.
