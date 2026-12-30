# Ship it

The `tags-search` branch is done: six commits, all tests green, the spec's examples working against a running server ([Build it](info:build)). What's left is getting it merged responsibly: a pull request that a reviewer can actually review, CI with an agent reviewer as a first reader, a human approval, and a short retro so the next feature goes better.

## The pull request description

A reviewer reads the description before the diff. A good one tells them what changed, why, how it was verified, where to look hardest, and what's deliberately not done. You can ask the agent for a first draft ("draft a PR description from the spec, the plan and the commits; include how it was tested and known limitations"), and then make it yours: check every claim, and add what only you know.

```markdown
## Tags and full-text search

Adds optional tags to bookmarks and a search endpoint, per
docs/tags-search-spec.md.

### What changed
- `POST /bookmarks` accepts `"tags": [...]`. Tags are normalized (trimmed,
  lowercased, deduplicated), max 10, `[a-z0-9][a-z0-9-]{0,29}`. Stored in a
  new `bookmark_tags` table (cascade on delete). Every bookmark in a response
  now has `"tags"`, sorted.
- `GET /bookmarks/search?q=...&tag=...`: Postgres full-text search over title
  (weight A) and URL words (weight C), `websearch_to_tsquery` semantics (AND,
  "phrases", -exclusion, or), ranked by `ts_rank`, ties newest first, max 20.
- `Json` parses arrays of strings.

### Where to look hardest
- `BookmarkStore.search` and the `search` column in schema.sql. I wrote these;
  the rest was agent-written from the plan in docs/tags-search-plan.md and
  reviewed step by step.
- The transaction in `BookmarkStore.add`.

### Tests
- New: TagsTest (11), SearchTest (15), JsonTest array cases (6).
- Changed: BookmarkStoreTest's TRUNCATE now includes bookmark_tags (setup only;
  needed because of the foreign key). No assertions changed.
- Manually: every example from the spec against a local server.

### Known limitations
- Stemming differs between "postgres" (-> postgr) and "PostgreSQL"
  (-> postgresql), so searching "postgres" doesn't find "PostgreSQL" titles.
- All words must match; long natural-language queries will often find nothing.
- schema.sql adds a stored generated column at startup. That rewrites the
  table. Fine at this size; on a large table it would lock it for the
  duration (see the team's incident review on this).

### Out of scope
Editing tags, listing tags, searching page contents, paginating results.
```

Notice what it does for the reviewer: it says which parts a human wrote and which an agent wrote, without apology ([Team conventions](info:team-conventions)); it explains the one test change before the reviewer finds it; and it states limitations plainly, which is more convincing than claiming there are none.

## CI with an agent reviewer

The repo's CI runs `./test.sh` against a Postgres service container on every pull request. For this branch, the team also runs the review agent from [Agents in CI](info:agents-in-ci): triggered by the `agent-review` label, with a read-only token that can only post a comment, a versioned brief in `ci/review-brief.md`, a timeout, and turn and spend limits. Its output is a comment. It can't push and it can't merge.

Here's the review it posted, as an example of what such a review looks like:

```markdown
**Agent review** (checklist: docs/review-checklist.md)

1. **should-fix** `BookmarkStore.java`, `add`: after `c.commit()`, `find(c, id)`
   runs on the same connection with autocommit still off, so it opens a new
   transaction that's never committed. It's only a read and the connection is
   closed right after, so there's no data risk, but restoring autocommit or
   reading the bookmark before committing would be cleaner.
2. **nit** `BookmarksHandler.java`, `create`: `String.class::cast` can't fail,
   because `Json` only produces string arrays. Fine, but a comment would help a
   future reader who changes `Json`.
3. **should-fix** `schema.sql`: adding a STORED generated column rewrites the
   table under an exclusive lock. (Already noted in the PR description.)

Not checked: performance on large tables (no data available); whether AND
semantics suit users (product question).
```

Triage it like any review ([AI code review](info:review-bots)):

- **Finding 1 is real and small.** Fix it: move the `find` before the commit, inside the transaction. One commit, tests green.
- **Finding 2 is a fair nit.** Add the comment; it costs nothing.
- **Finding 3 was already known**, and the description covers it. Reply on the comment with a pointer, so the reviewer sees it was considered.
- **The "not checked" section is honest and useful.** Those are exactly the questions for the human reviewer.

## The human review

Your teammate reviews next, and spends their time where the bot couldn't help:

- **Does it do what users need?** They try searching their own bookmarks and hit the stemming limitation within a minute: "postgres" finds nothing, though they have several "PostgreSQL" pages. Is that acceptable for a first version? You agree it is, since it's documented, and open a follow-up issue: "search: match prefixes, so 'postgres' finds 'PostgreSQL'" (one approach is building the query with prefix matching, `postgres:*`, from the user's words).
- **Does it fit the system?** They check that the new error messages match the existing `{"error": ...}` shape, and that `GET /bookmarks` still returns the same fields plus `tags`, so existing clients aren't broken.
- **Could the author explain it?** They ask why `ts_rank` and not `ts_rank_cd`. You can answer: for short titles, proximity of words matters little, so the simpler function is enough, and the tests pin the ordering that matters. That answer is the difference between having written the query and having pasted it ([Ownership](info:ownership)).

Approval, merge, and the branch's worktree and test database are cleaned up.

## The retro

A short retro after each feature, ten minutes, written down, is how working with agents gets better over time rather than staying the same. Three questions:

**What went well?**
- The spec's out-of-scope list kept the agent from adding tag editing and tag listing.
- The plan review caught a new dependency, a design decision (array vs. table) and a test conflict before any code existed.
- Tests before the core code caught the configuration mismatch in seconds.
- Small steps meant every review was short.

**What went wrong, or nearly?**
- A test case's expected order was a guess about ranking. It was caught in review, but only because the cases were read carefully.
- The `'simple'` configuration mistake came from reasoning that sounded right ("URLs aren't English") without checking how queries are processed.
- `ADD COLUMN IF NOT EXISTS` didn't apply the fix to existing databases; the column had to be dropped by hand.

**What will we change?**
- Brief template: add "how will existing databases get this change?" to every schema step.
- Review checklist: "for search or matching code, are documents and queries processed the same way?"
- Test-case review: "is each expected value a property from the spec, or a guess about implementation details?"

Each change goes into the files from [Brief and context-file templates](info:brief-templates), so the next feature, and the next teammate, benefits.

## And what did you learn?

If you chose to write the search core yourself, check whether it worked as learning, not only as delivery. Without notes, try to answer:

- What does `to_tsvector('english', 'Use the index, Luke: SQL indexing explained')` return, and why are "index" and "indexing" one lexeme?
- Why must the document and the query use the same text-search configuration?
- What do weights `A` and `C` do in `ts_rank`, and why does the order need `id` after `created_at`?
- Why would `plainto_tsquery` have been a worse choice than `websearch_to_tsquery` here, and when would OR semantics be better?

If you can answer them, Postgres full-text search can move from your "learning" column to "comfortable" ([Keep learning](info:keep-learning)), and next time you might delegate more of it and review it with confidence. If you can't, that's useful to know too: ask the agent to quiz you on the gaps, or reread [systemsengineering.info's full-text search](https://balaji1202.github.io/systemsengineering.info/full-text-search.html).

If you delegated the core instead, ask yourself the same questions. You own the change either way, and the reviewer's "why `ts_rank`?" deserves an answer from you, not from the session history.

## Summary

- Write a PR description that says what changed, where to look hardest, what was agent-written, how it was tested, the known limitations and what's out of scope.
- Run the agent reviewer in CI as a first reader with minimal permissions; triage its findings, reply to known issues, and use its "not checked" list.
- The human review focuses on user needs, fit with the system, and whether the author can explain the change.
- Hold a short written retro and turn its lessons into changes to templates and checklists.
- Check whether you learned what you meant to learn, and update your learning list accordingly.
