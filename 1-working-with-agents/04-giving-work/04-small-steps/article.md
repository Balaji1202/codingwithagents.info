# Small steps and checkpoints

The agent has been working on the archive feature from [Plan, then execute](info:plan-then-execute) for twenty minutes. It changed the schema, the store, the handler, and the tests, all in one go. Now `./test.sh` fails, the diff is 300 lines, and the agent's third attempt at a fix has touched files that were fine before. Which change broke it? The only safe point to go back to is where you started, twenty minutes ago.

Compare: the same work in four steps, each ending with the tests passing and a commit. When step 3 breaks something, you know it's in step 3's 40 lines, and you can throw step 3 away without losing steps 1 and 2.

**Work in small steps, and end each one at a checkpoint: tests passing, diff reviewed, committed.** This article shows the rhythm.

## What a step is

A good step:

- **does one thing** you can describe in a sentence ("`delete()` archives instead of deleting"),
- **leaves the code working**: it compiles and the tests pass,
- **is small enough to review in a few minutes**, typically tens of lines, not hundreds.

The plan from the last article already had this shape: schema, then store methods, then `add()`. A plan's steps are your natural checkpoints.

## The rhythm

Each step goes the same way:

```bash
git status                 # 1. clean before you start
```

```text
2. Brief the step: "Do step 2 of PLAN.md only. Run ./test.sh. Stop and
   show me the diff."
```

```bash
./test.sh                  # 3. run the tests yourself, don't take its word
git diff --stat            # 4. which files changed, and how much
git diff                   # 5. read it
git add -A
git commit -m "Archive instead of delete in BookmarkStore"   # 6. checkpoint
```

Step 1 matters more than it looks. If the working tree is clean before the agent starts, `git diff` afterwards shows exactly what the agent did, nothing mixed in from earlier.

Step 4 is the quickest drift check there is ([Why agents go wrong](info:why-agents-go-wrong)): if a "store-only" step changed `Json.java`, you know before reading a line.

## Checkpoints are your undo

The best thing about a checkpoint is how cheap it makes a bad step. If the diff goes in the wrong direction, don't argue with it line by line:

```bash
git restore .              # discard changes to tracked files
git clean -n               # list new untracked files the agent created
git clean -f               # delete them, after checking the list
```

Then re-brief the step with what you learned: "Do step 2 again. Don't change the handler; only `BookmarkStore`." A fresh attempt from a clean checkpoint, with a sharper brief, is usually faster and better than fixing a wrong attempt in place, because the wrong attempt's reasoning is still in the context, pulling the next try in the same direction.

```warn header="git doesn't undo everything"
`git restore` undoes file changes. It doesn't undo what commands did outside the repo's files: rows inserted into the database, a migration that ran, a package installed globally, a file deleted outside the repo. If a step ran `ALTER TABLE` on your `bookmarks` database, the column is still there after `git restore`. Know which steps have effects outside git, and plan how to undo them, or keep them in a database you can recreate.
```

## Who commits?

Agents can run `git commit` like any other command. Two common setups:

- **You commit** after reviewing. The commit means "a human read this." This is the safer default while you're building habits.
- **The agent commits** each step with a message, and you review commit by commit. That's convenient, but then a commit no longer means "reviewed", so review before you push.

Either way, read the commit message. Agents write fluent messages that sometimes describe what was intended rather than what the diff does.

## Tests between steps

Small steps work only if checking a step is quick. In the bookmarks repo, `./test.sh` takes a few seconds, so running it after every step costs nothing. In bigger projects, the full suite might take many minutes. Then:

- run the **relevant** tests after each step (one test class, one module),
- run the full suite before you push.

Put both commands in the [context file](info:context-files), so the agent knows the fast one exists.

Slow or missing tests make every step expensive, which pushes you toward big steps, which is where agents get into trouble. Investing in fast tests pays off twice with agents.

## How small is small?

Smaller isn't always better. A step that changes one line costs a brief, a test run, and a review: too much overhead for a mechanical change. Good signs that a step is too big:

- you can't describe it in one sentence,
- the diff takes more than a few minutes to read,
- if it fails, you wouldn't know where to look.

Signs that it's too small: you spend more time briefing than reviewing, and each step means nothing on its own.

```smart header="Today's tools"
Some agents keep their own checkpoints: they snapshot files before each edit and let you rewind the conversation and the files together, as Claude Code and Cursor do. That's handy for quick undo inside a session, but it typically covers only files the agent edited through its edit tool, not the effects of commands it ran. Commits remain the checkpoint that you control, that the whole team understands, and that survives the session.
```

## Summary

- Work in steps that do one thing, leave the code working, and can be reviewed in minutes.
- End every step at a checkpoint: tests pass, diff reviewed, committed.
- Start each step from a clean working tree, so `git diff` shows only the agent's work.
- When a step goes wrong, restore and re-brief rather than patching a wrong direction.
- `git` doesn't undo database changes or other effects outside the repo; plan for those.
- Fast tests make small steps cheap. Keep the fast command in the context file.
