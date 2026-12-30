# Git worktrees

An agent is working on tags in the bookmarks repo. It will be busy for twenty minutes: editing files, running the build, running tests. Meanwhile you'd like a second agent to add pagination to `GET /bookmarks`.

You can't run the second agent in the same folder. Both would edit the same files on disk, one agent's half-finished change would break the other's build, and `git status` would show a mix of two unrelated changes. You could clone the repo a second time, but then you have two copies of the history to keep in sync, and branches made in one aren't visible in the other.

**Git worktrees** solve this. A worktree is an extra working folder attached to the same repository: its own checked-out branch and its own files, sharing one history. Each agent gets its own folder, and git keeps them from stepping on each other's branches.

## Creating a worktree

From the main folder of the repo, on `main`:

```bash
git worktree add ../bookmarks-tags -b tags
```

```
Preparing worktree (new branch 'tags')
HEAD is now at 6040200 Bookmarks API from setup
```

That created a folder `../bookmarks-tags` next to the repo, made a new branch `tags` from the current commit, and checked it out there. Add a second one:

```bash
git worktree add ../bookmarks-pagination -b pagination
```

```
Preparing worktree (new branch 'pagination')
HEAD is now at 6040200 Bookmarks API from setup
```

Now list them:

```bash
git worktree list
```

```
/Users/sam/bookmarks             6040200 [main]
/Users/sam/bookmarks-pagination  6040200 [pagination]
/Users/sam/bookmarks-tags        6040200 [tags]
```

Three folders, three branches, one repository. A commit made in any of them is immediately visible from the others (`git log tags` works from the main folder), because there's only one `.git` store. Each extra worktree has a small `.git` *file* instead of a folder, pointing back to the main one.

`git branch` marks branches checked out in other worktrees with a `+`:

```
* main
+ pagination
+ tags
```

Git won't let two worktrees check out the same branch, which is exactly the protection you want for parallel agents:

```bash
git worktree add ../bookmarks-x tags
```

```
Preparing worktree (checking out 'tags')
fatal: 'tags' is already used by worktree at '/Users/sam/bookmarks-tags'
```

Now start one agent session in `../bookmarks-tags` and another in `../bookmarks-pagination`. Each sees an ordinary repository on its own branch, and neither can touch the other's files.

## What a new worktree doesn't have

A worktree contains the files git tracks, and nothing else. Look inside the new one:

```bash
cd ../bookmarks-tags
git status
ls
```

```
On branch tags
nothing to commit, working tree clean
AGENTS.md
README.md
build.sh
run.sh
schema.sql
src
test
test.sh
```

No `lib/` (the JDBC driver is downloaded by `build.sh` and ignored by git), no `out/`, and no `.env`. That has consequences:

- **The first build is slower**, because `build.sh` downloads the driver again. Fine here; for a project with a large dependency cache, worth knowing.
- **`.env` is missing**, so `PGPASSWORD` isn't set when the agent's shell loads it the usual way. Don't solve that by committing `.env`. Copy it into each worktree yourself, or export the variable in the shell you start the agent from ([Secrets](info:secrets)).
- **Anything else untracked is missing too**: local config, generated files, IDE settings. If the agent's first build fails mysteriously in a new worktree, this is the first thing to check.

## Shared things still collide

Worktrees separate *files*. They don't separate anything outside the folder, and two agents running tests at the same time share all of it. In the bookmarks repo, the important one is the test database: `BookmarkStoreTest` starts with `TRUNCATE` on `bookmarks_test`. Two agents running `./test.sh` at the same moment will delete each other's rows halfway through, and you'll get failures that come and go.

Branches can also disagree about the schema. Here's what happened when a bug-fix branch from `main` ran its tests against a `bookmarks_test` database that the tags branch had already changed:

```
UrlsTest: 16 passed, 0 failed
JsonTest: 12 passed, 0 failed
Exception in thread "main" org.postgresql.util.PSQLException: ERROR: cannot truncate a table referenced in a foreign key constraint
  Detail: Table "bookmark_tags" references "bookmarks".
```

The bug-fix branch was fine. The database had a `bookmark_tags` table that only the other branch knows about.

The fix is one database per worktree. The repo reads the test database URL from `BOOKMARKS_TEST_DB_URL`, so:

```bash
docker exec se-postgres psql -U postgres -c 'CREATE DATABASE bookmarks_test_tags'
# in the shell where you start the tags agent:
export BOOKMARKS_TEST_DB_URL=jdbc:postgresql://localhost:5432/bookmarks_test_tags
```

The same goes for the server port: two agents both running `./run.sh` will fight over 8080. Give each worktree its own `PORT`. [Running several sessions](info:parallel-sessions) looks at splitting the work itself so agents don't collide in the code.

```warn header="Configuration that lives outside the folder"
Anything shared by path or name is shared between worktrees: databases, Docker containers, ports, files in your home directory, a global package cache being upgraded. Before running two agents at once, list what `./test.sh` and `./run.sh` touch outside the repo folder, and give each worktree its own copy or name.
```

## Finishing: merge, then remove

When the tags agent finishes and you've reviewed its work, commit in that worktree as usual. Then merge the branch from the main folder (or push it and open a pull request), and remove the worktree:

```bash
git worktree remove ../bookmarks-tags
git worktree list
```

```
/Users/sam/bookmarks             6040200 [main]
/Users/sam/bookmarks-pagination  6040200 [pagination]
```

The folder is gone, but **the branch stays**, with its commits:

```bash
git log --oneline tags
```

```
3f0cc33 Add tags table (draft)
6040200 Bookmarks API from setup
```

Removing a worktree never loses commits. It can lose *uncommitted* work, so git refuses if there's any:

```bash
git worktree remove ../bookmarks-pagination
```

```
fatal: '../bookmarks-pagination' contains modified or untracked files, use --force to delete it
```

That refusal is useful. Before forcing, look at what's there (`git -C ../bookmarks-pagination status` and `diff`). If the agent's work is worth keeping, commit it. If you're abandoning the attempt, force the removal and delete the branch:

```bash
git worktree remove --force ../bookmarks-pagination
git branch -D pagination
```

```
Deleted branch pagination (was 6040200).
```

If a worktree folder gets deleted some other way (you `rm -rf` it, or a tool cleans it up), git still has a record of it, and lists it as prunable:

```
/Users/sam/bookmarks         6040200 [main]
/Users/sam/bookmarks-review  3f0cc33 [tags] prunable
```

`git worktree prune` removes the stale record (with `-v` it says what it did):

```
Removing worktrees/bookmarks-review: gitdir file points to non-existent location
```

## When to use worktrees

Worktrees are worth it when:

- Two or more agents work at the same time on different tasks.
- You want to keep working yourself while an agent runs, without its edits appearing under your cursor.
- You want to try two approaches to the same problem and compare them (two branches, two worktrees, then keep one).
- You need to review or test a colleague's branch without stashing your own work.

They're not worth it for one agent doing one task while you watch; a branch in the main folder is simpler.

```smart header="Today's tools"
Several agent tools create worktrees for you. Claude Code can run a session or a subagent in its own worktree, Codex and Cursor run background agents in isolated copies of the repo, and some desktop apps for agents create a worktree per conversation. Under the hood these are the same git commands, so everything above still applies: untracked files are missing, shared databases and ports still collide, and branches outlive the folders. Check where your tool puts worktrees and whether it cleans them up.
```

## Summary

- A worktree is an extra working folder on its own branch, sharing one repository; `git worktree add <path> -b <branch>` creates one.
- Git won't check out the same branch in two worktrees, so parallel agents can't edit the same branch's files.
- New worktrees contain only tracked files: no `.env`, no downloaded dependencies, no build output.
- Databases, ports and other outside resources are still shared; give each worktree its own.
- `git worktree remove` deletes the folder but keeps the branch, and refuses if there's uncommitted work; `git worktree prune` cleans up records of folders deleted by other means.
