# When not to delegate

It's Friday afternoon, and you need one change in the bookmarks API: the list should return 100 bookmarks instead of 50. You open the agent, write a brief, wait while it reads four files, approve a test run, and read the diff. It changed one number. Changing it yourself would have taken ten seconds.

That's the harmless end of a real question: which work should you *not* hand to an agent? The expensive end is a production data migration, a security decision, or a design choice that nobody noticed was a choice. This article collects the cases.

## 1. It's faster to do it yourself

Delegating has a fixed cost: writing the brief, waiting for the loop, and reviewing the diff. For a change you can make in a minute and fully understand, that overhead is larger than the work.

Rules of thumb: if you know exactly which line to change and what to type, just type it. If explaining the change takes longer than making it, make it.

## 2. You can't check the result

Your review is only as good as your understanding ([Learning vs. delivering](info:the-rule)). When you couldn't tell a right answer from a subtly wrong one, delegating means accepting whatever comes back.

The usual danger zones:

- **Security**: authentication, password hashing, permission checks, input that ends up in SQL or shell commands.
- **Concurrency**: locks, transactions, anything where two requests at once behave differently from one at a time.
- **Money and time**: rounding, currencies, time zones, daylight saving.
- **Data that can't be recovered**: deletes, migrations, anything that rewrites stored data.

You can still use the agent here, but differently: to explain, to list risks, to review *your* version, or to write tests you can read. If it writes the code, get the code checked by someone who could have written it.

## 3. The task is a decision, not typing

Some tasks look like code but are really decisions. Should `https://example.com/docs/` count as a duplicate of `https://example.com/docs`? On many sites they're the same page; on some they aren't. Whichever way you choose, some users will be surprised. That's a product decision.

Delegate it, and the agent decides silently, usually by picking whatever is most common in code it has seen. The decision then lives in a diff, not in anyone's head.

Use the agent to lay out options instead:

```text
Should normalize treat /docs/ and /docs as the same URL? Don't change code.
List the options, what each one means for users saving bookmarks, and which
real websites would behave differently.
```

Then *you* decide, write the decision down (in the code comment, the commit message, or the docs), and delegate the typing if you like.

Other decisions in disguise: naming a public API, choosing a database schema, picking a library, deciding which errors a client can see.

## 4. The context can't be given

The agent knows only what's in its context ([What the agent sees](info:what-it-sees)). Some knowledge is hard or impossible to write down:

- What a customer actually meant in a conversation you had.
- The history behind a strange piece of code, known only to one colleague.
- Why the team rejected a design last year.

And some context mustn't be given: production customer data, secrets, information your company doesn't allow to leave its systems. [Secrets](info:secrets) covers this. If the task can't be done without that context, it can't be done well by the agent.

## 5. The action can't be undone

The agent's work in your repo is easy to undo: `git restore`, `git reset`. Actions outside the repo usually aren't:

- Running a migration or a `DELETE` against a real database.
- Pushing to a shared branch, publishing a package, deploying.
- Sending an email, posting a comment, calling a paid API.
- Deleting files outside the repo.

Let the agent *prepare* these: write the migration, draft the message, show the command. Then you read it and run it yourself. [Permissions, approvals and sandboxes](info:permissions-sandboxes) shows how to make the harness enforce this, so it doesn't depend on remembering.

```warn header="An approval prompt isn't a review"
Agents ask before running risky commands, and after the twentieth prompt it's tempting to approve without reading. For irreversible commands, read every word of the command before you approve it, or better, copy it and run it yourself.
```

## 6. The agent is going in circles

Sometimes delegation starts fine and stops working. The agent tries a fix, the test still fails, it tries another, and another. Each attempt adds to the context, and later attempts often undo earlier ones.

After two or three failed attempts at the same problem, stop the loop. Then:

- **Think it through yourself.** Read the failing test and the error. Often the problem is a wrong assumption early on that the agent keeps building on.
- **Start a fresh session** with a short summary of what's known: "The test fails because X. Attempts A and B didn't work because Y." A clean context often helps more than a fifth attempt.
- **Change the task.** Ask for a diagnosis instead of a fix: "Don't change code. Explain why this test fails, with evidence."

## A quick check

Before delegating, run through this:

| Question | If yes |
|---|---|
| Would I be faster doing it myself? | Do it yourself |
| Am I learning this topic? | Consider writing the core yourself |
| Could I spot a subtle bug in the result? | If not, change how you use the agent |
| Is there a decision hidden in it? | Decide first, then delegate |
| Does it need context I can't or mustn't share? | Do it yourself |
| Is any step irreversible or outside the repo? | Agent prepares, you run |

Most tasks pass all six, and delegating them is fine. The point is to notice the ones that don't.

## Summary

- Don't delegate what's faster to do yourself: briefing and reviewing have a fixed cost.
- Be careful delegating what you can't check: security, concurrency, money and time, unrecoverable data.
- Pull decisions out of tasks: ask for options, decide, write it down, then delegate the typing.
- Some context can't or mustn't be shared; tasks that need it stay with you.
- Irreversible actions outside the repo: the agent prepares, you run.
- After two or three failed attempts, stop, think, and restart with a clean session or a diagnosis task.
