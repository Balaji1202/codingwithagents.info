# Team conventions for agent use

The bookmarks repo has grown a team: three developers now work on it. Each uses an agent, each in a different way. One keeps a long personal prompt in a notes app. One uses a different tool that never reads `AGENTS.md`. One opens 900-line pull requests that are mostly agent-written and says "the agent's review was clean". Code review has become slow and tense, and nobody's sure what's normal.

Everything in this course so far has been about one person and an agent. A team needs a few shared agreements on top: where the project's context lives, what a pull request must look like whoever wrote it, how review works, and which areas need extra care. None of it is complicated. Writing it down is what makes the difference.

## Where conventions live

Put them in the repo, in plain files, so they're versioned, reviewed and visible to both people and agents:

| File | For | Contains |
|---|---|---|
| `AGENTS.md` (and whatever your tools read) | Agents, and new people | Commands, layout, rules for code changes ([Project context files](info:context-files)) |
| `CONTRIBUTING.md` | People | How the team works: pull requests, review, the agent policy below |
| `docs/review-checklist.md` | Reviewers, human and agent | What every review checks ([Reviewing a diff](info:reviewing-a-diff)) |
| `docs/brief-template.md` | Anyone giving an agent work | The brief structure ([Writing a task brief](info:task-briefs)) |

Two practical points:

- **One source of truth for agent context.** Tools read different file names. Keep the content in one file and have the others point to it (a one-line `CLAUDE.md` that says "See AGENTS.md", or whatever import mechanism your tools support), so the tool a teammate uses doesn't decide which rules apply. A rule that only some agents see isn't a team rule.
- **The same rules for everyone.** If the context file says "don't add dependencies without asking", that applies to humans too. Conventions that only bind agents invite people to route around them.

## An agent policy in CONTRIBUTING.md

A short section is enough. Here's one for the bookmarks team:

```markdown
## Working with coding agents

Agents are welcome for any part of the work. The rules below apply to every
change, however it was written.

1. **You own what you submit.** You've read every line, you can explain it,
   and you've run it. "The agent wrote it" is never an answer in review.
2. **Keep pull requests reviewable.** Aim for under 400 changed lines; split
   larger work into a stack. Refactors and behavior changes go in separate
   pull requests.
3. **Say how it was made.** In the PR description, note which parts were
   mostly agent-written and anything you weren't sure about.
4. **Tests change only on purpose.** If a pull request changes an existing
   test, the description says why.
5. **Never commit secrets**, and never paste them into an agent session.
6. **Careful areas** (`Urls.normalize`, schema changes, anything touching
   deletes) need a reviewer who knows the area, and a plan reviewed before
   the code is written.
7. **The bot reviews first, a human approves.** An AI review comment is
   addressed or answered; a human approval is required to merge.
```

Each rule is there for a reason this course has covered: ownership ([Ownership](info:ownership)), small reviewable steps ([Small steps and checkpoints](info:small-steps)), bent tests ([Tests as guardrails](info:tests-as-guardrails)), secrets ([Secrets](info:secrets)), and human approval ([AI code review](info:review-bots)). Rule 6 names specific places in *this* codebase; yours will have its own.

## Disclosure without blame

Rule 3 deserves a closer look. Asking people to note agent-written parts isn't about judging them. It tells the reviewer where to look harder. Agent-written code has characteristic failure patterns ([Reading AI-written code](info:reading-ai-code)), and knowing that a part was mostly generated changes how a reviewer reads it: more attention to invented APIs, drive-by changes and missing edge cases, less to style.

Some teams use a label (`agent-assisted`) or a commit trailer for this. Some tools add a co-author line to commits automatically. Pick one lightweight convention and keep it. What matters:

- **It's normal.** If disclosure is treated as a confession, people stop disclosing, and reviewers lose the information.
- **It doesn't lower the bar.** Agent-assisted code meets exactly the same standard. Rule 1 doesn't change.
- **It's about uncertainty too.** "I'm not sure the ranking is right for short titles" in a PR description is worth more than any label.

## Review norms

Review is where agent use affects a team most, because writing code got faster and reading it didn't. A few norms keep review healthy:

- **Size limits are enforced kindly.** A reviewer can ask for a large pull request to be split, without having to justify it. With agents, a 2,000-line PR costs the author minutes and the reviewer hours; the limit puts the cost back where it can be reduced.
- **The author reviews first.** Before requesting review, the author reads their own diff as a reviewer would, runs the checklist, and fixes what they find. Handing unread agent output to a colleague is handing them your job.
- **Questions get real answers.** "Why does this retry three times?" deserves an answer from the author's understanding, not a pasted agent explanation. If the author doesn't know, that's a finding.
- **Plans can be reviewed too.** For the careful areas, a short plan reviewed before coding ([Plan, then execute](info:plan-then-execute)) is cheaper than reviewing a finished diff in the wrong direction.

## Learning on the team

Teams have people at different stages. Someone new to the codebase, or to Postgres, often learns faster by writing some of the core code themselves with the agent as tutor and reviewer, as [Learning vs. delivering](info:the-rule) describes. A team can support that choice without mandating it:

- **Mark good learning tasks** in the backlog: small, contained, in an area the person wants to grow in.
- **Pair on review.** A senior reviewer explaining *why* a change is wrong teaches more than an approved PR.
- **Don't measure people by output alone.** If the only thing that's rewarded is shipped lines, nobody will spend time learning ([Measuring productivity honestly](info:measuring-productivity)).

## Tools and data

The team should also agree on a few things that aren't about code:

- **Which tools are approved**, and on which plans or settings. Organizations often have rules about where code can be sent; follow them, and if there are none, ask.
- **What may go into a session.** Source code, usually yes. Customer data from production, secrets, other people's private messages: no. A short list prevents the most common mistakes.
- **Shared configuration:** permission settings, hooks and MCP servers checked into the repo, so everyone's agent works within the same limits. The optional deep dives [Hooks, custom commands and skills](info:hooks-and-commands) and [Giving agents your own tools](info:custom-tools-mcp) show how.

```smart header="Start small, revise often"
Don't write a policy for problems you haven't had. Start with rules 1, 2 and 7, which almost every team needs. Add a rule when something goes wrong twice, and remove one that nobody follows or needs. Revisit the section every few months; tools change, and so does the team.
```

## Summary

- Put team conventions in the repo: the context file, `CONTRIBUTING.md`, a review checklist and a brief template.
- Keep one source of truth for agent context, whichever tool each person uses.
- A short agent policy covers ownership, PR size, disclosure, test changes, secrets, careful areas and human approval.
- Disclosure tells reviewers where to look harder; keep it normal, blame-free and without lowering the bar.
- Review norms: enforced size limits, authors review first, real answers to questions, plans for careful areas.
- Support learning as a choice, agree on tools and data, and grow the policy only from real problems.
