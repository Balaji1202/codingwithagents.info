# Keep learning

You've reached the end of the course. You can brief an agent so it builds the right thing, review a diff it wrote without being charmed by how tidy it looks, run several agents in parallel without them colliding, put one in CI with a budget and no merge button, and write a blameless review when something slips through. You also built a feature with an agent from brief to pull request. That's a real foundation.

It's also a moving one. The tools in the "Today's tools" callouts will change, some of them within a year. The ideas under them won't: a clear brief, a small step, a test that fails first, a careful review, and an engineer who owns the result. This page is about how to keep both your skills and your judgment growing on your own.

## The loop

Most of this course can be described as one loop that you can keep running without it:

1. **Learn** a new topic. If you want it to stick, write the core yourself and let the agent explain, quiz and review ([Learning vs. delivering](info:the-rule)).
2. **Ship** with the agent doing more of the work: brief, plan, small steps, review.
3. **Check** what happened: the review findings, the defects that escaped, the time you actually spent.
4. **Write down** what you'd do differently, and change one habit, one brief template or one context file.

Learning without shipping stays theoretical. Shipping without learning slowly turns you into the reviewer of code you can't judge ([Verification debt](info:verification-debt)). Checking is what turns "agents make me faster" into something you've seen. And writing it down is what makes it stick. The rest of this page has ideas for each step.

## Keep a learning list

If you choose to learn some topics hands-on, as [Learning vs. delivering](info:the-rule) suggests, it helps to know which topics those are. Keep a short list, a file in your notes is enough, with three columns:

| Learning (I write the core) | Comfortable (I delegate and review closely) | Routine (I delegate and skim) |
|---|---|---|
| Postgres full-text ranking | JDBC data access | Build scripts |
| Concurrency with virtual threads | HTTP handlers | Test scaffolding |

Move a topic right only when you can explain it without notes and spot a wrong answer quickly. Move it back left when a review surprises you. Look at the list once a month. If nothing has moved in three months, you've stopped learning, and the agent is doing the growing for you.

## Practice without the agent

Skills you don't use fade. That's not a moral failing; it's how memory works. [Keeping your skills sharp](info:keeping-your-skills) covered the habits; here they are as a routine:

- **A no-agent block each week.** Pick a small task from your learning column and do it alone, with documentation but without generated code. Notice where you get stuck: that's your next topic.
- **Re-derive before you read.** When an agent proposes a fix, spend two minutes predicting the cause yourself first. Then compare. This is the same "guess before you read" habit that makes postmortems instructive.
- **Explain it back.** After a task the agent did for you, explain the change to a colleague, or to the agent in quiz mode, without looking at the diff. Gaps show up immediately.
- **Katas with a twist.** Redo one of this course's tasks with a constraint: no ORM, no `LIKE`, a different test style. The constraint forces you to think rather than recall.

## Read incident reviews and diffs

Two kinds of reading pay off unusually well.

**Incident reviews.** Public postmortems teach how systems fail, and a growing number involve automated changes: a bad config rolled out everywhere, a cleanup script with the wrong scope, a migration that locked a table. Read them as in [When it goes wrong](info:when-it-goes-wrong): guess the cause before you read it, then look at why the checks didn't catch it. Dan Luu's `danluu/post-mortems` list on GitHub and the incident write-ups on cloud providers' and infrastructure companies' engineering blogs are good sources.

**Other people's diffs.** Open-source projects review changes in public. Pick a project you use, read merged pull requests and their review comments, and ask yourself what you'd have flagged. Some projects now state a policy on AI-assisted contributions; reading those policies, and the discussions behind them, is a quick education in what maintainers worry about.

## Build tools for yourself

The optional deep dives on [your own tools](info:custom-tools-mcp) and [hooks and commands](info:hooks-and-commands) are good starting points. Building small tools is the best way to understand what agents can and can't do, because you see the loop from the inside. Ideas, each an evening or a weekend:

- A **reset-and-seed script** for any project you work on, exposed to your agent as a tool, with a guard that refuses to touch anything but a local database.
- A **review hook** that runs your formatter, compiler and fastest tests after every edit and feeds failures back to the agent.
- A **brief linter**: a script that checks a task brief has a goal, constraints and a "done when" before you hand it to an agent.
- A **tiny coding agent** of your own, following [aiengineering.info's agent loop](https://balaji1202.github.io/aiengineering.info/agent-loop.html), with read, write and run-tests tools. Two hundred lines teach you more about context, tool design and failure modes than a year of using one.

Keep them small, measure something with each (minutes saved, failures caught), and throw them away when they stop helping.

## Contribute, carefully

Open source is still the best place to get your work reviewed by experienced engineers. With agents, the bar for a good contribution goes up, not down:

- **Read the project's contribution guide and its AI policy first**, if it has one. Respect it.
- **Understand every line you submit.** A maintainer's time is the scarce resource. A large, agent-written pull request that you can't explain costs them far more than it saves.
- **Start with the things agents are bad at.** A minimal bug reproduction, a test for an edge case that nobody covered, documentation for something that confused you. These need judgment and context, and maintainers value them.
- **Say how you worked** if the project asks. Many do.

## Keep a working journal

A short running document where you record how you worked with agents, and what came of it:

- **Task.** What you asked for, in one line, and which mode (learning or delivery).
- **What happened.** Time spent, how many review rounds, what the agent got wrong.
- **Later.** A week or a month on: did anything break? Did you understand the code when you came back to it?

The "later" part is what makes it useful. Without it, you remember the fast sessions and forget the expensive ones. With it, you build calibration: which kinds of task you can hand off, which need a plan first, and which you should simply do yourself. That calibration is most of what experience with agents means, and it transfers to whatever tool you use next.

## Watch the tools change without chasing them

New agent tools, models and features will keep arriving. A few rules keep you from spending your time on churn:

- **Ask which idea it implements.** Most new features are a familiar idea in new clothes: a context file, a subagent, a hook, a sandbox, a plan step. If you know the idea, you learn the feature in minutes.
- **Try it on a task you've done before.** Comparing against a known result is the only fair test. A new tool's demo is chosen to look good.
- **Keep your briefs, checklists and tests portable.** They're the part of your practice that survives a tool switch. Plain Markdown and plain scripts move between tools; vendor-specific configuration doesn't.

## Where to go next

This course is one of a family by the same author, and the next steps are in the siblings:

- **[aiengineering.info](https://balaji1202.github.io/aiengineering.info/)** shows how agents work inside: model APIs, tool calling, the agent loop, evaluations and running agents in production. Reading it makes you a better user of coding agents, because you'll know what's in the context and why the loop fails the way it does.
- **[systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/)** teaches the systems agents help you change: databases, queues, distributed systems and running them in production. Keep its topics in your learning column until you can review an agent's change to them with confidence.
- **[productengineering.info](https://balaji1202.github.io/productengineering.info/)** goes from a business problem to an AI product capability you own, which is where the time agents save should go.
- **[career.info](https://balaji1202.github.io/career.info/)** covers turning these skills into a role, including how to talk about AI-assisted work honestly in a resume and an interview.
- **[java.info](https://balaji1202.github.io/java.info/)** remains the reference for the language the practice repo is written in.

And this course stays useful as a reference. The [glossary](info:glossary), the [brief and context-file templates](info:brief-templates) and the [review checklist](info:reviewing-a-diff) are meant to be copied and adapted, and the articles are short enough to reread the week you need them.

## Summary

- Keep running the loop: learn, ship, check, write down.
- Keep a learning list, and move topics only when you can explain them and spot wrong answers.
- Practice without the agent every week, predict before you read, and explain changes back.
- Read incident reviews and other people's diffs, guessing before you look.
- Build small tools for your agent, and a tiny agent of your own, to see the loop from the inside.
- Contribute to open source with code you understand, following each project's policy.
- Keep a working journal with a "later" section; it builds the calibration that outlasts any tool.
- Learn new tools by asking which lasting idea they implement.
