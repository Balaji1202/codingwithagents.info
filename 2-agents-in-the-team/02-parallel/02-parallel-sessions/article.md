# Running several sessions

With [worktrees](info:worktrees), you can run three agents on the bookmarks repo at once. Your backlog has three items:

- **A. Pagination:** `GET /bookmarks?before=<id>` returns the next 50, so clients can scroll past the newest 50.
- **B. Edit a title:** `PATCH /bookmarks/{id}` with `{"title": "..."}`.
- **C. Request logging:** one line per request with method, path, status and duration.

Start three agents, go get coffee, come back to three finished features? Sometimes. More often you come back to three branches that each work alone and conflict with each other, and an afternoon of merging and re-reviewing. Running sessions in parallel is easy. Splitting the work so the results fit together is the actual skill.

## Map where each task lands

Before starting anything, write down which files each task will probably touch. You know the codebase well enough to guess, or you can ask an agent: "For each of these three tasks, list the files and methods you'd change. Don't change anything."

| | `BookmarkStore` | `BookmarksHandler` | `Main` | tests |
|---|---|---|---|---|
| A. Pagination | `list` (new parameter, new SQL) | `list`, query parsing | | `BookmarkStoreTest` |
| B. Edit title | new `updateTitle` | routing for `PATCH`, new method | | `BookmarkStoreTest` |
| C. Logging | | | wrap the handler | new `LoggingTest`? |

Read across the rows. A and B both change `BookmarksHandler`'s routing and both add to `BookmarkStoreTest`. They'll probably conflict, not because the features are related, but because they edit the same few lines: the `switch` on the method and the end of the test file. C touches only `Main`. It's independent of both.

That table is the whole plan:

- **C runs in parallel with anything.**
- **A and B overlap.** Run them one after the other, or remove the overlap first.

```smart header="Conflicts are about lines, not features"
Two features that have nothing to do with each other conflict if they edit the same lines. Two related features may not conflict at all if they live in different files. The collision map looks at where the edits land, which is the thing git actually merges.
```

## Ways to remove an overlap

When two tasks you'd like to run in parallel share a hotspot, you have three options.

**Sequence them.** Run A, review and merge it, then start B from the updated `main`. Slower in wall-clock time, but each agent starts from a codebase that already contains the other's work. For small tasks this is usually the best choice.

**Make the shared change first.** Often the overlap is a small piece of structure both tasks need. Here, both A and B need routing to grow: A needs query parameters, B needs a new method. You (or one quick agent session) can make that change on `main` first, for example by giving the handler a `queryParams` helper and turning the method `switch` into something easy to extend. Merge it, then start A and B from it. The two agents now add to the structure instead of reshaping it at the same time.

**Agree on an interface.** When one task produces something the other uses, write the interface down before either starts: the method signature, the JSON shape, the table columns. Put it in both briefs:

```text
Interface (fixed, don't change it):
  BookmarkStore.updateTitle(long id, String title) -> Optional<Bookmark>
  returns empty if the id doesn't exist; throws IllegalArgumentException
  for an invalid title, using the same rules as add().
```

Both agents can then work against the contract. One that "improves" the signature has broken the agreement, which is easy to see in review.

## Shared resources

Separate worktrees don't separate the things outside them, as [Git worktrees](info:worktrees) showed with the test database. Give each session its own:

| Resource | Session A | Session B | Session C |
|---|---|---|---|
| Worktree | `../bookmarks-pagination` | `../bookmarks-edit` | `../bookmarks-logging` |
| Test database | `bookmarks_test_a` | `bookmarks_test_b` | `bookmarks_test_c` |
| `PORT` | 8081 | 8082 | 8083 |

Put the values in each session's brief, or export them in the shell you start the agent from. An agent that doesn't know about the plan will reasonably use the defaults, and the defaults are shared.

## Merge in a planned order

When the sessions finish, merge one branch at a time, starting with the smallest or the one others build on. After each merge, the next branch needs to be brought up to date:

```bash
git switch logging && git rebase main    # or merge main into it
./test.sh
```

A rebase with no conflicts doesn't mean the combination works. Two changes can merge cleanly and still be wrong together. For example, the logging wrapper from C measures duration around the handler, and B's new `PATCH` path throws an exception the wrapper doesn't expect. Run the full tests after each merge, not only once at the end.

If there are conflicts, resolving them is a fine job for an agent in that worktree, with a brief like: "Rebase this branch on main. Resolve conflicts keeping both features. Run ./test.sh. Explain each conflict and how you resolved it." Then review the explanation as carefully as the code. Conflict resolution is where an agent most easily drops one side's change without noticing.

## You are the bottleneck

Parallel agents produce code faster than one. They don't make you review faster. Three sessions that each produce a 200-line diff give you 600 lines to read carefully, three sets of design questions to answer, and three contexts to keep in your head.

A few things keep this manageable:

- **Start small.** Two sessions at once is a good place to start. Add a third when two feels easy, not before.
- **Mix sizes.** One substantial task plus one or two small, well-specified ones (a test to add, a doc to update, a lint warning to fix) is easier to supervise than three large tasks.
- **Give the long-running one a good brief, and the attention to the short ones.** A detailed brief and a plan reviewed up front ([Plan, then execute](info:plan-then-execute)) means the session needs less of you while it runs.
- **Don't let finished work pile up.** A branch waiting a day for review goes stale as `main` moves, and the merge gets harder.

```warn header="Parallel sessions multiply mistakes too"
If your brief template has a gap (it never mentions the test database, say), every session inherits it. Three agents making the same mistake in parallel is worse than one, because you find it three times. Run a new kind of task in one session first, fix the brief, then go parallel.
```

## When not to run in parallel

Parallelism helps when tasks are independent, well specified, and each is big enough to take a while. It hurts when:

- **The tasks depend on each other's design.** If B's design depends on decisions you'll make while reviewing A, run them in order.
- **You're learning the topic.** Watching and questioning one session teaches you far more than skimming three ([Learning vs. delivering](info:the-rule)).
- **The tasks are tiny.** Setting up a worktree, a database and a brief for a five-minute change costs more than it saves.
- **The repo has no fast, reliable tests.** Without them you can't verify parallel work cheaply, and the review load lands entirely on you.

## Summary

- Before running sessions in parallel, map which files and methods each task touches; conflicts come from shared lines, not related features.
- Remove overlaps by sequencing tasks, making the shared structural change first, or fixing an interface in both briefs.
- Give each session its own worktree, test database and port, and say so in the brief.
- Merge one branch at a time and run the full tests after each merge; clean merges can still be wrong together.
- Your review capacity is the limit. Start with two sessions, mix task sizes, and don't let finished work wait.
