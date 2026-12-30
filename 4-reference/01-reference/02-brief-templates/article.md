# Brief and context-file templates

The templates from this course in one place, ready to copy into your own repo. Each is plain Markdown, so it works with any agent tool, and each is short on purpose: a template that takes ten minutes to fill in won't get filled in.

Keep them in the repo (for example in `docs/`), so they're versioned and reviewed, and improve them after each retro ([Ship it](info:ship)). The examples are filled in for the bookmarks repo; replace them with your own.

## Task brief

For any task you give an agent. [Writing a task brief](info:task-briefs) explains each part.

```markdown
## Goal
<One or two sentences: what should be true when this is done, and why.>

## Context
- Relevant files: <paths, and what each does>
- Related spec or issue: <link or path>
- What I already know or tried: <facts that save the agent from guessing>

## Constraints
- Don't change: <files, behavior, public interfaces that must stay the same>
- Don't add dependencies.
- Don't edit existing tests to make them pass; if one looks wrong, stop and say why.
- <Anything specific: data sizes, how changes are deployed, performance limits>

## Who writes what
<"You write all of it" | "I'll write X; you explain, review and write tests">

## Done when
- <A command that passes, e.g. ./test.sh>
- <Behavior you can check, e.g. the examples in the spec work against a running server>
- <What the final message should contain: summary, anything that could change behavior, what you didn't check>

## Stop and ask if
- <The task turns out bigger than expected, a test seems wrong, a dependency seems necessary>
```

## Plan request

For anything bigger than a small change. [Plan, then execute](info:plan-then-execute) and [The plan](info:plan) show it in use.

```markdown
Read <spec path>. I want a plan, not code. Don't change any files.

Split the work into small steps, each ending with <test command> passing.
For each step: files touched, what changes, the tests that prove it, and
who writes it (<the split of work>).

Also list:
- risks, including anything that behaves differently on existing data or
  in production than in tests
- open questions
- anything in the spec you think is wrong or missing
- anything you'd need that isn't allowed (new dependencies, test changes)
```

## Debugging brief

For the first step of a bug hunt. [Debugging](info:debugging) explains why it stops before the fix.

```markdown
Bug report: <what the user saw, with exact inputs and outputs if known>
Since: <when it started, if known>

Step 1 only: reproduce it. Don't change any code in <src/> or <test/>.
- Write the smallest reproduction you can (a command, a small program, or a test).
- Show me the exact command and its output.
- If it doesn't reproduce, tell me what you tried and what else might matter.

Then list the plausible causes, most likely first, each with how to confirm
or rule it out. Still no fix.
```

## Context file

For the repo root, as `AGENTS.md` (with other tools' file names pointing to it). [Project context files](info:context-files) explains what goes in and what doesn't. This is the bookmarks repo's, with the additions from Parts 2 and 3.

```markdown
# bookmarks

Bookmarks API: Java 25, com.sun.net.httpserver, plain JDBC, PostgreSQL 18. No frameworks.

## Commands
- Build: `./build.sh`
- Test: `./test.sh` (needs the `se-postgres` container and `PGPASSWORD`)
- Run: `./run.sh` (http://127.0.0.1:8080; set `PORT` for another port)
- Reset dev or test data: `scripts/reset-dev-db.sh [bookmarks|bookmarks_test]`

## Layout
- `src/bookmarks/Urls.java`: URL normalization, the duplicate rule. Core logic.
- `src/bookmarks/BookmarkStore.java`: all SQL. `schema.sql`: the tables.
- `src/bookmarks/BookmarksHandler.java`: routing and status codes.
- `test/bookmarks/`: main-method tests using `Check`. No JUnit.

## Rules
- Don't add dependencies. Ask first if you think one is needed.
- Never edit a test to make it pass. If a test looks wrong, stop and say why.
- SQL uses PreparedStatement parameters, never string concatenation.
- Tests use a `bookmarks_test*` database only, never `bookmarks`.
- Don't read or print `.env`. Never run DROP, TRUNCATE or DELETE yourself;
  use the reset script.
- Schema changes go in `schema.sql`, must be safe to run repeatedly, and
  must say what they lock on a large table.
- Keep refactors and behavior changes in separate commits.

## Learning (optional, per person)
- I'm learning <topic>: for <files>, explain and review, but don't write
  the code unless I ask.
```

What's not in it: style rules a formatter enforces, long explanations of the architecture (link to them instead), anything secret, and anything true only for one task (that goes in the brief).

## Review checklist

For every diff, whoever wrote it, and for review bots to check against. [Reviewing a diff](info:reviewing-a-diff) explains the order; the last section comes from the retro in [Ship it](info:ship) and the incident in [When it goes wrong](info:when-it-goes-wrong).

```markdown
# Review checklist

## First, the shape
- [ ] `git diff --stat`: only the files the task should touch?
- [ ] Changes under `test/`: each one explained? Setup changes, not weakened assertions?
- [ ] Tests pass locally and in CI.
- [ ] Size: small enough to review properly (aim for under 400 lines)?

## Does it do the right thing?
- [ ] Matches the spec or brief, including the out-of-scope list.
- [ ] Every new behavior has a test that would fail without the change.
- [ ] Edge cases: empty, missing, too long, duplicate, invalid input.
- [ ] Errors return the API's usual shape and status codes.

## Typical agent mistakes
- [ ] No invented APIs, methods, flags or packages (check anything unfamiliar).
- [ ] No drive-by changes outside the task.
- [ ] No new dependencies, or each one approved and checked.
- [ ] No disabled checks, swallowed exceptions or "temporary" workarounds.
- [ ] Expected values in tests are facts from the spec, not guesses about implementation details.

## Safety
- [ ] No secrets, tokens or personal data in code, tests, logs or fixtures.
- [ ] SQL uses parameters; external input is validated.
- [ ] Changes to hooks, CI, scripts or agent configuration reviewed as security-relevant.

## Data and production
- [ ] Schema changes: work against an existing database, not only a fresh one.
- [ ] For each DDL statement: what does it lock, and for how long on production data?
- [ ] Search or matching code: are documents and queries processed the same way?

## Ownership
- [ ] The author can explain every part without reopening the agent session.
- [ ] The PR description says what changed, how it was tested, what was agent-written, and known limitations.
```

## Pull request description

[Ship it](info:ship) shows a filled-in example.

```markdown
## <Title: what changed, in words a future reader can search for>

<One or two sentences: what and why. Link the spec or issue.>

### What changed
- <Behavior, not file lists.>

### Where to look hardest
- <The riskiest parts, and which parts were mostly agent-written.>

### Tests
- New: <...>
- Changed: <each change to an existing test, and why>
- Manually: <what you ran against a real server or database>

### Known limitations
- <What it doesn't handle, and why that's acceptable for now.>

### Out of scope
<What a reviewer might expect but this deliberately doesn't do.>
```

## Retro

Ten minutes after each feature, written down. Turn each "change" into an edit to one of the templates above.

```markdown
## Retro: <feature>, <date>

### What went well
- 

### What went wrong, or nearly
- 

### What we'll change (template, checklist, context file, tool)
- [ ] 
```

## Summary

- Copy these templates into your repo, fill in the bookmarks-specific parts with your own, and keep them short.
- Task briefs need a goal, context, constraints, the split of work, a checkable "done when" and when to stop.
- Ask for plans before code, reproductions before fixes.
- The context file holds commands, layout and rules; tasks and style rules belong elsewhere.
- The review checklist grows from your incidents and retros; that's how a team's practice improves.
