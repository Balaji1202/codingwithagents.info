# Why this site exists

You ask a coding agent to add "forgot password" to a small web service. Forty seconds later it has changed six files: a table for reset tokens, a class that sends the email, two endpoints, a configuration value, and a test. You try it, the email arrives, the link works. You commit.

A week later a user reports that a reset link worked twice. You open `PasswordResetService.java` to fix it, and you realize you don't know how it works. You didn't write it, you skimmed it, and now you have to learn it under pressure, or ask the agent to fix code that neither of you understands.

That's the situation this site is about. **A coding agent is a collaborator, and like any collaborator, it has to be managed.** It writes code very fast. It doesn't own the result, and it doesn't care whether you learned anything. You do both.

## What a coding agent is

A **coding agent** is a language model connected to your project through tools: it can read and search files, edit them, and run commands such as your tests. You give it a task in plain language; it works in a loop, reading, editing, and running things, until it thinks it's done. [The agent loop](info:the-agent-loop) shows that loop step by step.

That's different from autocomplete, which suggests the next few lines while you type. An agent takes a whole task and makes many changes on its own. That's where both its value and its risk come from.

## What got cheaper, and what didn't

Agents make one thing much cheaper: typing out code that you could describe. Boilerplate, a new endpoint shaped like the existing ones, a test file, a script to rename a field everywhere.

They don't make these things cheaper:

- **Knowing what to build.** Which behavior is right, which edge cases matter, what the user needs.
- **Knowing whether it's right.** Reading the change, running it, noticing what's missing.
- **Owning it.** Fixing it at 2 a.m., explaining it in review, changing it next year.
- **Your own skill.** The ability to do all of the above comes from having written code yourself.

When writing code gets cheaper, these become a bigger share of the job, not a smaller one. An engineer who only prompts and accepts is fast until the first hard bug.

## Two ways to get it wrong

There are two easy mistakes, and most people make one of them.

**Refusing.** "Real engineers write their own code." You'd miss a tool that's genuinely good at explaining an unfamiliar codebase, drafting tests, spotting a missed edge case in review, and doing the tedious parts of a change.

**Handing over.** Every task goes to the agent; you read the summary, glance at the diff, and commit. It feels productive. But you stop learning, because the struggle that builds skill happens to the agent instead of you. And you pile up code that nobody on the team understood, which [Verification debt](info:verification-debt) shows coming due.

This site teaches the path between them.

## A fast, well-read, forgetful teammate

The most useful mental model is a teammate with an unusual set of strengths and weaknesses:

| Good at | Bad at |
|---|---|
| Reading a lot of code quickly | Knowing what isn't written down: your team's decisions, the customer's needs |
| Producing code in the shape of existing code | Saying "I'm not sure"; it sounds equally confident when it's wrong |
| Explaining concepts, patiently, as often as you ask | Remembering anything between sessions, unless you write it in a file |
| Running commands and reading the output | Staying in scope; it may "improve" things you didn't ask about |
| Drafting tests, scripts, and boilerplate | Telling a real fix from a change that only makes the test pass |

You wouldn't give a new hire, however talented, push access on day one and stop reading their pull requests. The same instincts apply here: give clear tasks, give them context, check their work, and limit what they can break. [Why agents go wrong](info:why-agents-go-wrong) explains where each weakness comes from.

```warn header="Confidence is not evidence"
An agent's summary ("I added the feature and all tests pass") is a claim, not a fact. Sometimes the tests didn't run, or the agent changed the test. Read the diff and run the tests yourself. [Checking the agent's work](info:reading-ai-code) is a whole chapter for this reason.
```

## Learning and delivering

One distinction comes up again and again on this site: are you using the agent to **learn** a topic, or to **deliver** work in a topic you already know? The agent is useful in both, but differently. When you're learning, it can explain, quiz you, and review code you wrote. When you know the topic, it can write the change while you review it.

The next article, [Learning vs. delivering](info:the-rule), lays out the trade-offs so you can choose on purpose. How you learn is your call.

## What you'll learn

Part 1, Working with agents, is the foundation:

1. **How coding agents work**: the loop, what the agent can see, and why it goes wrong.
2. **Learning with agents**: the agent as a tutor, reading unfamiliar code, and keeping your skills sharp.
3. **Giving the agent work**: task briefs, project context files, planning first, and small steps.
4. **Checking the agent's work**: the usual failure patterns, tests as guardrails, and reviewing a diff.
5. **Safety**: permissions, secrets, prompt injection, and dependencies.

Part 2 takes this into a team: larger changes, parallel agents, agents in CI, and team conventions. Part 3 is a project: one feature built with an agent from plan to pull request.

Everything happens in one small practice repository, a bookmarks API in Java that you create in [Setup](info:setup). You'll change it, break it, and review agent-written diffs of it throughout.

## What you need

This site starts from zero on coding agents. You need to be able to program: write a function, run a program, read an error message. The practice repository uses basic Java and SQL, and every line of it is shown and explained where it matters. You'll also use `git` to see and undo changes; the commands are given as you need them.

The same author writes sibling tutorials on Java, systems engineering, building AI applications, and careers. Articles here sometimes link to them for readers who want to go deeper. You never need them to follow this one.

## Ideas that last, tools that change

The tools change every few months. The ideas don't: a model in a loop with tools, a limited context, the need for clear tasks and careful review. Those were true of the first coding agents and will be true of the ones you use in five years.

So the articles teach the idea first. When a specific product helps, it appears in a note like this:

```smart header="Today's tools"
Widely used coding agents at the time of writing include Claude Code, OpenAI's Codex CLI, Cursor's agent, GitHub Copilot's agent mode, Gemini CLI, and the open-source Aider. They differ in interface (terminal, editor, or web), in which models they use, and in how they handle permissions. Everything on this site works with any of them.
```

## No productivity numbers

You'll find no claims here like "agents make you X percent faster." Published numbers disagree with each other, measure different things, and go out of date with every model release. Whether an agent makes *you* faster depends on the task, the codebase, how well you brief it, and how much checking the result needs. [Measuring productivity honestly](info:measuring-productivity) shows how to find out for your own team.

What the site does promise: by the end of Part 1 you'll know when to use an agent, how to get good work out of it, how to catch its mistakes, and how to keep learning while you use it.

## Summary

- A coding agent is a model with tools (read, edit, run) working in a loop on a task you give it.
- Agents make typing code cheaper. Deciding what to build, checking it, owning it, and your own skill don't get cheaper.
- Avoid both refusing agents and handing everything over.
- Treat the agent like a fast, well-read, forgetful teammate who never says "I'm not sure": brief it, give it context, check its work, limit what it can break.
- Know whether you're learning a topic or delivering in one you know; the agent helps differently in each.
