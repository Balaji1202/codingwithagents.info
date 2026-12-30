# Measuring productivity honestly

Three months after the bookmarks team started using agents, someone asks the obvious question: "Is it working? Are we faster?" One developer says yes, clearly: she ships twice as many pull requests. Another isn't sure: his reviews take longer than they used to. A third points out that the last two incidents were in agent-written code. Each is describing something real. None of them is measuring.

This article is about measuring the effect of agents on a team honestly. It has no numbers about how much faster agents make people, on purpose. Published figures vary enormously with the task, the codebase, the people and the way they were measured, and a number from someone else's study tells you little about your team. What you can do is measure your own work, carefully, and know the traps.

## Feeling fast isn't being fast

The first trap is the easiest to fall into: **asking people how much faster they are.** Working with an agent feels productive. Code appears quickly, the hard-to-start parts are started for you, and the waiting (for the agent to finish, for a review) doesn't feel like your time.

That feeling can be wrong in either direction, and at least one careful study found it wrong in a striking way. In a randomized trial published by METR in 2025, experienced open-source developers working on their own repositories were measured as slower on tasks where AI tools were allowed, while believing afterwards that the tools had made them faster. The study was small and specific (one group of developers, one period, the tools of that time), so don't treat its result as a general fact about agents. Treat its *method* as the lesson: measure the work, don't survey the feeling.

Opinions are still useful data about friction, frustration and where people get stuck. They're just not a measurement of speed.

## Measure the system, not the typing

Writing code is one part of delivering a change. A team's real throughput is how quickly a change goes from "started" to "running in production, and not broken". Agents mostly speed up one stage (producing a diff) and can slow down others (reviewing it, fixing what it broke). So measure the whole path.

Four measures cover most of what matters, and all can be computed from data you already have in git, your pull request system and your issue tracker:

**Cycle time.** From first commit (or "in progress") to merged, or better, to deployed. Look at the median and a high percentile, because a few stuck pull requests hide in an average. Split it into stages: time to first review, time in review, time from approval to deploy. If agents help, the coding stage shrinks. If review becomes the bottleneck, you'll see the review stage grow.

**Rework.** How much of what was merged had to be changed again soon after. A practical proxy: the share of merged lines modified or reverted within, say, three weeks, or the number of follow-up "fix" pull requests linked to an original. Code produced faster but rewritten more often isn't progress.

**Defects.** Bugs found after merge, especially in production, linked back to the change that caused them. Incidents and their reviews ([When it goes wrong](info:when-it-goes-wrong)) are the high-severity end of this. The DORA research calls the production version **change failure rate**: the share of deployments that cause a failure needing a fix.

**Review load.** Time reviewers spend, the number of review rounds per pull request, and pull request size. This is where agent costs often land, on people who didn't choose them. A team where authors got faster and reviewers got slower may be no faster overall, and is less happy.

```smart header="The DORA metrics"
The DORA research program (written up in the book *Accelerate* by Forsgren, Humble and Kim) found that four delivery metrics tend to move together in high-performing teams: lead time for changes, deployment frequency, change failure rate, and time to restore service. They're a well-tested starting point. Cycle time and change failure rate above are versions of two of them.
```

## How to compare

A measure alone doesn't tell you whether agents helped. You need a comparison, and every comparison has a weakness.

**Before and after.** Compare the quarter before adopting agents with a quarter after. Simple, but many other things change over time: the team, the codebase, the kind of work. A quarter with a big migration looks different from a quarter of small features, with or without agents.

**Similar tasks, with and without.** Within the same period, compare comparable tasks done with heavy agent use and without. Better, but people choose which tasks to use agents on, and they tend to choose the ones agents are good at. The comparison then flatters the agent.

**Randomized.** Decide by coin flip, per task, whether agents are allowed, and measure both groups. The most trustworthy, and the most effort. For a small team, a few weeks of this on a set of similar, well-defined tasks can be worth it before a big decision (buying licenses for a large organization, say).

Whatever you choose, write down beforehand what you'll measure and what result would change your decision. Deciding afterwards which numbers matter is the easiest way to find what you hoped to find.

## The traps

**Counting output.** Lines of code, pull requests merged, commits per day. Agents inflate all of them, and none measures value. A 600-line pull request that should have been 150 lines looks four times as productive. Count outcomes (changes delivered and not reverted), not activity.

**Goodhart's law.** "When a measure becomes a target, it ceases to be a good measure." If people are rewarded for pull request count, pull requests get smaller and more numerous. If they're rewarded for "AI adoption", they'll use the agent where it doesn't help. Use measures to understand the system, not to rank people.

**Ignoring the review stage.** Measuring how fast authors produce pull requests, but not how long they wait for review or how much reviewer time they consume, moves work from one person to another and calls it a gain.

**Ignoring quality's delay.** Defects and rework show up weeks or months later. A measurement taken one month after adopting agents sees the speed and none of the cost. Look again after a quarter.

**Ignoring learning.** If junior developers ship faster but stop building skills, the team's capacity in a year is lower, and nothing in a quarterly metric shows it. Talk to people about what they're learning, and look at whether the [learning choices](info:the-rule) the team values are actually being made.

**Comparing individuals.** People work on different things. Comparing two developers' numbers mostly measures their tasks. Look at the team's trends.

**Small numbers.** Five pull requests a week is a small sample. A cycle time that went from 2.1 to 1.7 days might be noise. Look at several weeks, and at the spread, before believing a change ([Defensible claims](https://balaji1202.github.io/career.info/defensible-claims.html) has a good rule: a difference smaller than the normal variation isn't a claim).

## A simple setup for a small team

You don't need a platform. For the bookmarks team, a script and a spreadsheet would do:

1. **Each week, export merged pull requests** with: opened time, first review time, merged time, lines changed, review rounds, and whether the author marked it agent-assisted ([Team conventions](info:team-conventions)).
2. **Track reverts and fix-ups:** pull requests whose description links an earlier one as the cause, and reverts.
3. **Track production bugs** with a link to the change that caused them, when it's known.
4. **Plot medians monthly**, with the spread, split by agent-assisted or not, with the caveat that the split is self-selected.
5. **Ask a few questions quarterly** in a short survey: where do you lose time, what's frustrating, what are you learning? Read it next to the numbers, not instead of them.

Then, once a quarter, look at it together and ask: is the whole path faster? Is quality holding? Who is carrying the cost? What one change would we make? Decisions from that conversation, not a single number, are the point.

## Summary

- Don't rely on how fast people feel; at least one careful study found perception and measurement pointing in opposite directions.
- Measure the whole delivery path: cycle time by stage, rework, defects (change failure rate) and review load.
- Every comparison has a weakness: before/after confounds time, self-selected tasks flatter the tool, randomized is best but costly. Decide what you'll measure beforehand.
- Avoid counting output, turning measures into targets, ignoring review and quality delays, ignoring learning, comparing individuals and trusting small samples.
- A small team can measure with exported pull request data, linked defects, monthly medians with spread, and a short survey, reviewed together each quarter.
