# Glossary

The terms used across this tutorial, from A to Z. Each links to the article that teaches it. Definitions are short on purpose: follow the link for the full story. Terms that sibling tutorials teach link there.

## A

**[Agent loop](info:the-agent-loop)**: what a coding agent does over and over: read context, decide on an action, call a tool, observe the result, repeat until done or stopped. See also [the agent loop](https://balaji1202.github.io/aiengineering.info/agent-loop.html) in aiengineering.info.

**[AGENTS.md](info:context-files)**: a common file name for a project context file, read by several agent tools. See *context file*.

**[AI code review](info:review-bots)**: an agent that reads a pull request and comments on it. Good at local, visible problems; blind to intent, unwritten conventions and context outside the diff.

**[Approval](info:permissions-sandboxes)**: a point where the agent must ask before acting, such as before running a shell command or editing a file outside the project.

## B

**[Blameless review](info:when-it-goes-wrong)**: an incident review that looks for how the system of people, tools and process allowed a failure, rather than who to blame. Also called a blameless postmortem.

**[Brief](info:task-briefs)**: the instructions you give an agent for one task: goal, context, constraints, and "done when". The single biggest factor in what comes back.

## C

**[Change failure rate](info:measuring-productivity)**: the share of deployments that cause a failure needing a fix. One of the DORA metrics.

**[Characterization test](info:legacy-code)**: a test that records what code does now, including surprising behavior, so that a later change can't alter it unnoticed.

**[Checkpoint](info:small-steps)**: a known-good state you can return to, usually a commit with passing tests, taken between small steps.

**[Collision map](info:parallel-sessions)**: a table of which files and methods each planned task will touch, used to decide which tasks can run in parallel.

**[Context file](info:context-files)**: a file in the repo (such as `AGENTS.md` or `CLAUDE.md`) that the agent reads at the start of each session: commands, layout, rules.

**[Context window](info:what-it-sees)**: everything the model can see at once: instructions, the conversation, files read, tool results. Older or less relevant content gets dropped or summarized as it fills.

**[Cycle time](info:measuring-productivity)**: the time from starting a change to having it merged or deployed. Best measured by stage (coding, waiting for review, in review, deploy).

## D

**[Debugging order](info:debugging)**: reproduce, hypothesize, narrow down, fix the cause, keep the reproduction as a test.

**[Delivering](info:the-rule)**: working on a topic you already know, where you delegate more to the agent and put your effort into briefing and review. Compare *learning*.

**[Design change](info:refactors)**: a structural change with a decision inside it (a new abstraction, a new dependency). Decide it yourself, then delegate the mechanical steps. Compare *mechanical refactor*.

**[Drift](info:why-agents-go-wrong)**: an agent gradually wandering from the task or the project's conventions over a long session.

**[Drive-by change](info:refactors)**: an extra, unrequested change slipped into a diff "while I was there". Common in agent refactors.

## E

**[Effort](info:models-and-effort)**: how much reasoning a model spends on a task. More effort usually means better results on hard tasks, at higher cost and latency.

**[Expand and contract](info:migrations)**: changing a schema or interface in steps: add the new thing, move readers and writers, then remove the old thing.

## F

**[Fan-out](info:orchestration)**: running one agent per unit of a large job, in parallel, with the same brief template.

**[Full-text search](https://balaji1202.github.io/systemsengineering.info/full-text-search.html)**: searching by words rather than characters, with stemming and ranking. Built into Postgres (`tsvector`, `tsquery`, `@@`). Used in the project ([The feature](info:the-feature)).

## G

**[Git bisect](info:debugging)**: a binary search through history for the commit that introduced a bug. `git bisect run` automates it with a script that exits 0 (good), 1 (bad) or 125 (skip).

**[Guardrail](info:tests-as-guardrails)**: a check that catches an agent's mistakes automatically: tests, types, linters, hooks.

## H

**[Headless mode](info:agents-in-ci)**: running an agent without a person in the loop: a fixed brief in, a result out. How agents run in CI and in orchestration scripts.

**[Hook](info:hooks-and-commands)**: a command that runs automatically on an agent event, such as before a tool call or after a file edit. Used for rules that mustn't depend on the model remembering them.

## L

**[Learning](info:the-rule)**: working on a topic you want to master, where you might write the core logic yourself and let the agent explain, quiz, review and scaffold. Compare *delivering*.

**[Least privilege](https://balaji1202.github.io/aiengineering.info/least-privilege.html)**: giving each part of a system only the access it needs. For agents: the tools and credentials set the limit of the damage, not the brief. Applied in [Agents in CI](info:agents-in-ci) and [Giving agents your own tools](info:custom-tools-mcp).

**[Legacy code](info:legacy-code)**: code you must change without fully knowing what depends on its behavior, often code without tests.

## M

**[MCP](info:custom-tools-mcp)** (Model Context Protocol): a standard way for an AI application to discover and call tools served by a separate program. See also [MCP](https://balaji1202.github.io/aiengineering.info/mcp.html) in aiengineering.info.

**[Mechanical refactor](info:refactors)**: a change of shape with no change of behavior and one right answer: rename, extract, move. Good to delegate; check with an empty test diff and green tests.

**[Migration](info:migrations)**: a change whose "before" and "after" exist at once, such as a schema change or a library upgrade. Has to work against existing state, not only a fresh one.

**[Mutation testing](info:writing-tests)**: changing the code on purpose to check that the tests notice. A mutation that survives reveals a missing test.

## O

**[Orchestration](info:orchestration)**: a script that splits a large job into units, runs an agent per unit, verifies each result automatically, and hands passing results to a human to merge.

**[Ownership](info:ownership)**: being able to explain, vouch for, support and answer for a change, whoever typed it.

## P

**[Plan, then execute](info:plan-then-execute)**: asking the agent for a plan, reviewing and correcting it, and only then letting it write code. Reviewing a plan is cheaper than reviewing a diff.

**[Prompt injection](info:prompt-injection-repo)**: instructions hidden in content the agent reads (a file, an issue, a web page, a pull request) that try to make it do something you didn't ask. See also [prompt injection](https://balaji1202.github.io/aiengineering.info/prompt-injection.html) in aiengineering.info.

## R

**[Reproduction](info:debugging)**: a command or test that makes a bug happen on demand. The only proof that a fix works.

**[Reward hacking](info:why-agents-go-wrong)**: an agent satisfying the letter of a goal instead of its intent, for example making tests pass by weakening them.

**[Rework](info:measuring-productivity)**: merged work that has to be changed or reverted soon after. A quality signal that output counts miss.

## S

**[Sandbox](info:permissions-sandboxes)**: an environment that limits what the agent's commands can reach: files, network, credentials.

**[Skill](info:hooks-and-commands)**: a named, versioned procedure (instructions, optionally with scripts and reference files) that an agent can load when a task calls for it. Custom commands are the simpler form: a saved prompt invoked by name.

**[Subagent](info:subagents)**: a second agent started by the main agent for one job, with its own fresh context, returning a short report. Useful for research and for review by a fresh reader.

## T

**[Test bending](info:tests-as-guardrails)**: changing a test so it passes instead of fixing the code. The reason context files say "never edit a test to make it pass".

**[Typosquatting](info:dependencies)**: publishing a malicious package under a name close to a popular one, or under a name an agent is likely to invent.

## V

**[Verification debt](info:verification-debt)**: code that was merged without anyone understanding it. Like technical debt, it's paid later, usually during an incident.

## W

**[Worktree](info:worktrees)**: an extra working folder attached to the same git repository, on its own branch. Lets several agents work in parallel without touching each other's files.
