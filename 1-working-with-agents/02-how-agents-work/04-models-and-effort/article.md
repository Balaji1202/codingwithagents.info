deep: true

---

# Choosing a model and effort

This deep dive builds on [The agent loop](info:the-agent-loop) and [What the agent sees](info:what-it-sees). It's optional: the defaults of any good agent are fine for everything in this tutorial, and no later article depends on it. Read it when you start wondering why some sessions are slow or expensive, or why the same task goes better on one setting than another.

Most coding agents let you choose two things: **which model** runs the loop, and **how much effort** it spends thinking before each step. Picking well is a matter of matching both to the task.

## What differs between models

Providers offer families of models at different points on a curve:

| | Larger models | Smaller models |
|---|---|---|
| Hard reasoning (a subtle bug, a design choice) | Better | Worse |
| Following long, detailed instructions | Better | Worse |
| Speed per step | Slower | Faster |
| Price per token | Higher, often several times | Lower |
| Simple, well-specified edits | Good | Usually also good |

The last row is the important one. For a mechanical task, such as renaming `Check.equal` everywhere or adding a field to a record and its JSON, a smaller model often does just as well, faster and cheaper. The gap shows on tasks that need judgment: finding why a test fails only sometimes, planning a change that touches five files, or noticing that a request conflicts with an existing rule.

## Effort and thinking

Many models can **think** before they act: write out reasoning that you don't necessarily see, then decide on the next tool call. An **effort** setting controls how much. Low effort answers quickly; high effort considers more options, checks itself more, and takes longer and more tokens.

More effort helps when the next step is genuinely hard to decide. It mostly wastes time when the next step is obvious. "Read `Urls.java`" doesn't need deep thought; "why does the duplicate check fail only for URLs with a port?" might.

```smart header="Go deeper"
[Thinking and effort](https://balaji1202.github.io/aiengineering.info/thinking-and-effort.html) on aiengineering.info shows what thinking and effort look like in the API itself.
```

## Where the cost comes from

You pay per token, separately for tokens the model reads (input) and writes (output). In an agent loop, the model rereads the whole context at every step. So a session's cost is roughly:

```text
cost ≈ Σ over steps (context size at that step × input price
                     + tokens written at that step × output price)
```

Two things follow:

- **Long sessions cost more than you'd guess.** Step 40 rereads everything from steps 1 to 39. Starting a fresh session for a new task is a cost habit as well as a quality habit.
- **Input usually dominates.** The context is reread many times; output is written once. Higher effort adds output (thinking tokens), but in a long session the rereading is often the larger part.

Providers soften the rereading cost with **prompt caching**: a repeated prefix of the context is billed at a discount. Agents use it automatically, and it's one reason a long session costs less than the formula suggests, though still more than a short one. [Prompt caching](https://balaji1202.github.io/aiengineering.info/prompt-caching.html) explains how it works, if you're curious.

On a subscription plan you may not see a price per session, but the same arithmetic shows up as usage limits.

## Speed matters too

A slower model isn't only a cost. If you're watching each step and approving commands, every extra ten seconds per step breaks your concentration. For small interactive work, a fast setting keeps you in the loop. For a long task you start and come back to, speed per step matters less than getting it right without your help.

## Matching settings to tasks

A reasonable starting point:

| Task | Model | Effort |
|---|---|---|
| Rename, move, reformat, update imports | Smaller | Low |
| Add an endpoint shaped like existing ones | Either | Low to medium |
| Write tests for existing behavior | Either | Medium |
| Explain unfamiliar code, quiz you | Larger | Medium |
| Plan a change across several files | Larger | High |
| Debug a failure you don't understand | Larger | High |
| Review a diff for subtle problems | Larger | High |

A common pattern combines them: a larger model with high effort writes the [plan](info:plan-then-execute), you review it, and a faster setting carries out the well-specified steps.

```warn header="Don't fix vague briefs with bigger models"
When a session goes badly, the first instinct is to switch to the biggest model at maximum effort. Often the real problem is a vague task or missing context, and a bigger model just produces a more elaborate version of the wrong thing. Fix the [brief](info:task-briefs) first.
```

## Measure on your own tasks

Published benchmarks tell you how models do on someone else's tasks. What you care about is how they do on yours, and that's easy to check:

1. Pick a task you've already done, with a known good result.
2. Commit, run it with setting A, save the diff and note the time and cost (or usage), then `git restore .`.
3. Run the same brief with setting B.
4. Compare: is the diff correct? How long did *your review* take? How many corrections did you need?

Review time is the number people forget. A cheaper setting that produces a diff you have to read twice isn't cheaper.

```smart header="Today's tools"
Most agents let you switch models mid-session and set an effort or reasoning level, with names like low, medium, and high. Some pick the model automatically per step. Claude Code, Codex CLI, Cursor, and Copilot all expose model choice; which models are offered, and their prices and limits, change often, so check your tool's current documentation. For choosing models as an engineering decision, [Choosing a model](https://balaji1202.github.io/aiengineering.info/choosing-a-model.html) on aiengineering.info has a process that applies here too.
```

## Summary

- Larger models reason better and follow long instructions better; smaller ones are faster and cheaper, and often just as good for mechanical edits.
- Effort controls how much the model thinks before each step; it helps on hard decisions and wastes time on easy ones.
- The loop rereads the context every step, so cost grows with session length; fresh sessions save money.
- Match settings to the task; consider a strong setting for planning and a fast one for execution.
- Fix vague briefs before reaching for a bigger model, and compare settings on your own tasks, counting your review time.
