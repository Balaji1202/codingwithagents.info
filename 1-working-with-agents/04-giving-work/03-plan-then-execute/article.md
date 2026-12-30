# Plan, then execute

You want deleted bookmarks to be recoverable for a while, so `DELETE /bookmarks/{id}` should archive a bookmark instead of removing it. You brief an agent and get back a diff of 180 lines across five files. Halfway through reading it you realize it made a choice you disagree with on line 12: archived URLs still count as duplicates, so a user who deletes a bookmark can never save that URL again. Everything after line 12 builds on that choice.

Reading 180 lines to find a wrong decision on line 12 is expensive. Finding it in a 15-line plan, before any code exists, is cheap. That's the whole idea of this article: **for anything bigger than a small change, ask for a plan first, review it, and only then let the agent write code.**

## Why a plan is cheaper

A diff mixes two kinds of content: decisions ("archived rows don't block new saves") and the code that carries them out. You have to reverse-engineer the decisions from the code, and a wrong decision means much of the code is wrong too.

A plan is the decisions alone, in plain language. It's short, quick to read, and quick to fix: changing one line of a plan costs nothing, while changing one decision in a finished diff can mean redoing half of it. And the agent writes better code from a reviewed plan, because the hard choices are already settled.

## Asking for a plan

Say clearly that you want a plan and no changes:

```text
I want DELETE /bookmarks/{id} to archive bookmarks instead of deleting them,
so they can be restored later. Don't change any files yet.

Write a plan: the decisions you'd make, the files you'd change and how, the
order of steps, how each step will be tested, and any risks or questions for
me. Keep it under 30 lines.
```

A typical plan (yours will differ):

```text
Decisions
1. Add archived_at timestamptz NULL to bookmarks; NULL means active.
2. DELETE sets archived_at = now() instead of deleting the row; 204 / 404 as now.
3. GET /bookmarks and GET /bookmarks/{id} ignore archived rows.
4. Saving a URL that exists only as an archived bookmark returns 409.

Steps
1. schema.sql: add the archived_at column to CREATE TABLE.
2. BookmarkStore: delete() → UPDATE ... SET archived_at = now();
   find() and list() add WHERE archived_at IS NULL.
3. BookmarkStoreTest: update delete checks; add "archived not listed".
4. Run ./test.sh.

Risks / questions
- Should there be a restore endpoint? Not included.
```

## Reviewing a plan

Read a plan for the things a diff hides:

- **Decisions.** Is each one what you want? Any missing?
- **Assumptions.** What does it take for granted about the code, the data, or the users?
- **Scope.** Does it do more, or less, than you asked?
- **Order and testing.** Can each step be checked before the next one starts?

Applied to this plan:

1. **Decision 4 is wrong for users.** A user who deletes a bookmark and later saves the same URL gets "already exists", for a bookmark they can't see. Either saving should restore the archived one, or archived rows shouldn't block. That's your call; say, "restore it": set `archived_at` back to `NULL` and update the title.
2. **Step 1 doesn't work on an existing database.** `schema.sql` uses `CREATE TABLE IF NOT EXISTS`. On your database, the table already exists, so the statement does nothing and the column is never added. The first query mentioning `archived_at` fails. The plan needs an `ALTER TABLE bookmarks ADD COLUMN IF NOT EXISTS archived_at timestamptz` as well. The agent assumed a fresh database, the way tests often start.
3. **The `UNIQUE` constraint interacts with decision 4.** Restoring on save means the insert with `ON CONFLICT DO NOTHING` has to become `ON CONFLICT ... DO UPDATE` for archived rows, which changes the SQL you know best in this repo. Ask for the exact statement in the plan before any code.
4. **Scope is fine.** A restore endpoint can wait.

Three comments, five minutes, and no code to rewrite. Send them back:

```text
Changes to the plan:
- Decision 4: saving a URL that is archived restores it (archived_at = NULL,
  new title) and returns 201. Show me the exact SQL for add().
- Step 1: also ALTER TABLE ... ADD COLUMN IF NOT EXISTS, since existing
  databases already have the table.
- Add a test: delete, then save the same URL, expect it back with the new title.
Revise the plan; still no code.
```

Two rounds of plan review are normal. When the plan reads as something you'd have written yourself, it's ready.

```warn header="A plan can be wrong in the same ways as code"
Plans suffer from the same [failure causes](info:why-agents-go-wrong) as code: missing context, confident guesses, drift. The `CREATE TABLE IF NOT EXISTS` problem is missing context: the agent didn't think about databases that already exist. Review the plan's assumptions as carefully as its decisions.
```

## Executing the plan

Save the agreed plan in a file, such as `PLAN.md`, so it survives [compaction](info:what-it-sees) and a fresh session can pick it up. Then execute it one step at a time:

```text
Do step 1 of PLAN.md only. Run ./test.sh and show me the diff. Stop there.
```

After each step, read the diff, check it matches the plan, and commit. If the agent wants to deviate ("step 2 needs a change I didn't expect"), that's a signal to update the plan first, not to let the code drift. [Small steps and checkpoints](info:small-steps) covers this rhythm.

## When to skip the plan

Planning has a cost too. Skip it when:

- the change is small and its shape is obvious (a new field in the JSON, a rename),
- your brief already *is* the plan, with every decision made, like the `limit` brief in [Writing a task brief](info:task-briefs).

Plan when the change touches several files, when it touches the database schema or stored data, or when you notice yourself thinking "it depends".

```smart header="Today's tools"
Many agents have a planning mode in which the agent can read and search but not edit, and ends with a plan for you to approve: Claude Code's plan mode, for example, and similar plan or "ask" modes in Cursor, GitHub Copilot, and others. They enforce "no changes yet" for you. A plain prompt that says "don't change any files; write a plan" works in any agent.
```

## Summary

- For changes bigger than a small edit, ask for a plan first, with no code.
- A plan shows the decisions alone, so it's quick to review and cheap to change.
- Review plans for decisions, assumptions, scope, and testable order.
- Plans can be wrong like code: here, a user-hostile duplicate rule and a schema change that doesn't apply to existing databases.
- Save the agreed plan to a file, and execute it one reviewed step at a time.
- Skip planning when the change is small or the brief already contains every decision.
