# The plan

You have a spec for tags and search ([The feature](info:the-feature)). Before any code, you want a plan: which files change, in what order, who writes each part, and how each step is checked. Reviewing a one-page plan takes ten minutes. Reviewing a 300-line diff built on a plan you'd have rejected takes an hour and ends in a rewrite ([Plan, then execute](info:plan-then-execute)).

In this article you'll ask the agent for a plan, review it, and fix it. The plan that comes back is good in most places and wrong in a few important ones, which is typical, and the point of reviewing it.

## The brief for the plan

Start a fresh session in the repo, on a new branch `tags-search`. The context file (`AGENTS.md`) is loaded automatically; it already says to use `PreparedStatement`, never to edit tests to make them pass, and not to add dependencies. The brief:

```text
Read docs/tags-search-spec.md (the spec, including "Done when").

I want a plan, not code. Don't change any files.

Split the work into small steps, each ending with ./test.sh passing.
For each step: files touched, what changes, the tests that prove it,
and who writes it.

Who writes what: I'm learning Postgres full-text search, so I'll write the
search SQL and the search column myself. For those steps, your job is to
explain the Postgres features I need, review my code, and write the tests
from the cases we agree on. You write everything else.

Also list: risks, open questions, and anything in the spec you think is
wrong or missing.
```

What makes this brief work:

- **The spec is a file**, saved as `docs/tags-search-spec.md`, not a paragraph pasted into chat. The agent can reread it, and so can you, the reviewer, and the next session.
- **"A plan, not code"**, explicitly, with "don't change any files".
- **The split of work is stated up front.** The agent plans around it instead of planning to write everything. If you've chosen to delegate the core too, this paragraph becomes "you write everything; flag the steps that need my closest review".
- **It asks for disagreement.** "Anything in the spec you think is wrong" invites the agent to catch your mistakes before they become code.

## The plan that came back

Here's the plan, lightly trimmed. Read it once as you would a colleague's, and note what you'd question before reading on.

```markdown
## Plan: tags and full-text search

### Step 1: JSON arrays (agent)
- Json.java: support arrays of strings as values. Add Json.quoteAll(List<String>).
- Tests: JsonTest cases for arrays, empty arrays, arrays of numbers (rejected),
  nested arrays (rejected).
- Alternative: switch to Jackson for JSON, which handles arrays already and is
  more robust. Recommended if we expect more JSON features.

### Step 2: tag rules (agent)
- New Tags.java with normalize(List<String>): trim, lowercase, validate,
  dedupe, max 10.
- Tests: TagsTest.

### Step 3: store tags (agent)
- schema.sql: ALTER TABLE bookmarks ADD COLUMN IF NOT EXISTS tags text[]
  NOT NULL DEFAULT '{}'; GIN index on tags.
- Bookmark record: add List<String> tags. BookmarkStore.add(url, title, tags),
  read tags in find/list.
- Tests: BookmarkStoreTest: save with tags, read back sorted.

### Step 4: search column (you)
- schema.sql: a tsvector column for title and URL, and a GIN index.
- I'll explain: to_tsvector, setweight, generated columns, GIN.

### Step 5: search query (you)
- BookmarkStore.search(q, tag, limit).
- I'll explain: websearch_to_tsquery, @@, ts_rank, and review your SQL.
- Tests (I write, from cases you approve): SearchTest.

### Step 6: HTTP (agent)
- BookmarksHandler: POST accepts "tags"; GET /bookmarks/search?q=&tag=;
  parse the query string with URLDecoder.

### Risks and open questions
- Tags as text[] keeps it simple; a join table is more normalized.
- Should search also match tags? The spec doesn't say.
- Stemming: "postgres" and "PostgreSQL" stem differently; a search for
  "postgres" won't find "PostgreSQL" titles.
- Generated column on an existing table rewrites the table.
```

## Reviewing the plan

Most of it is sound: small steps, each with tests; the split of work as asked; risks that are real. But several points need a decision before any code is written.

**1. Jackson in step 1.** The context file says no new dependencies, and the spec says "No new dependencies". The agent offered it as an alternative rather than doing it, which is the right behavior, but the answer is no: parsing arrays of strings is fifteen lines in the existing parser. Decision: *extend `Json`, no Jackson*.

**2. Tags as `text[]` in step 3.** A Postgres array column is simpler: one column, no join. It's a legitimate design. A join table (`bookmark_tags(bookmark_id, tag)`) is easier to query from the tag's side later (all bookmarks with a tag, tag counts, which the spec lists as future work), and deletes cascade naturally. Either works; this is a design decision, so it's yours ([Refactors](info:refactors) on telling them apart). Decision: *a `bookmark_tags` table with `ON DELETE CASCADE`*.

**3. Step 3's tests miss an existing test.** `BookmarkStoreTest` starts with `TRUNCATE bookmarks RESTART IDENTITY`. With a table that references `bookmarks`, Postgres refuses to truncate `bookmarks` alone. The plan doesn't mention it, and the context file says never to edit a test to make it pass. Decide now, so the agent doesn't face that choice mid-step: *updating that `TRUNCATE` to include `bookmark_tags` is an approved, expected test change; say so in the commit message*.

**4. "Should search also match tags?"** A good question. The spec says search matches title and URL. Keep the scope: *no, the tag filter covers it; noted as a possible improvement*.

**5. The stemming risk is real, and acceptable.** "postgres" stems to `postgr`, "PostgreSQL" stays `postgresql`, so they don't match. Fixing it (prefix matching, a synonym dictionary) is beyond the spec. Decision: *accept, add to known limitations in the PR*.

**6. The table rewrite risk.** On your practice database it's instant. On a large production table, adding a stored generated column at startup would lock the table for the duration of a full rewrite ([When it goes wrong](info:when-it-goes-wrong) is exactly this). Decision: *fine for this repo; called out in the PR description*.

**7. The order.** The plan does the search column (step 4) after storing tags (step 3), and the HTTP layer last. That works. One change makes the learning steps better: write the search *tests* before the search *query*, so your SQL has failing tests to satisfy. Decision: *step 5 becomes 5a (agree on cases, agent writes failing tests) and 5b (you write the query)*.

Send the decisions back in one message, and ask for the plan to be updated:

```text
Decisions:
1. No Jackson. Extend Json.
2. Tags in a bookmark_tags(bookmark_id, tag) table, PK (bookmark_id, tag),
   FK to bookmarks ON DELETE CASCADE, index on tag. No text[] column.
3. In step 3, update BookmarkStoreTest's TRUNCATE to include bookmark_tags.
   That's an approved test change; mention it in the commit message.
4. Search doesn't match tags. Out of scope.
5. Stemming mismatch: accepted, goes in known limitations.
6. Table rewrite: fine here, goes in the PR description.
7. Split step 5: 5a, you propose search test cases, I approve, you write
   SearchTest (failing). 5b, I write search().

Update the plan with these and show it. Still no code.
```

The updated plan is short enough to keep: save it as `docs/tags-search-plan.md` on the branch. It's the reference for every step's brief, and for the review at the end.

```warn header="Accepting a plan you didn't read"
An agent's plan is easy to approve: it's well organized, it covers the spec, it lists risks. That's exactly why it needs a real read. In this plan, a new dependency, a design choice, and a test conflict were all present in plain sight, and each would have cost more to undo after the code was written.
```

## Preparing for the parts you write

The plan gives you two steps to write yourself: the search column and the search query. If you've chosen to learn these, use the agent as a tutor before you start ([The agent as tutor](info:agent-as-tutor)), not as a code generator:

```text
Before I write step 4: explain to_tsvector, setweight and stored generated
columns, using our bookmarks table as the example. Keep each under 150 words,
with one SQL example I can run in psql. Then give me three quiz questions
about what to_tsvector('english', 'Use the index, Luke: SQL indexing
explained') returns. Don't write the schema change for me.
```

Run its examples in `psql` against your own database, answer the quiz, and check the answers by running the query. Ten minutes of this and the schema change in the next article will make sense line by line, rather than being something you copied.

If you've chosen to delegate the core instead, this is the place for a different safeguard: ask the agent to explain its search design (configuration, weights, query function, ranking, tie-break) in a few sentences before it writes the SQL, and check that explanation against the spec.

## Summary

- Ask for a plan, not code, with the spec as a file, the split of work stated, and an invitation to disagree.
- Read the plan as you'd read a colleague's: look for new dependencies, design decisions made for you, conflicts with existing tests, and scope creep.
- Send decisions back in one message, update the plan, and save it in the repo as the reference for every step.
- Put tests before the core code you'll write, so it has something to satisfy.
- Before writing the parts you've chosen to learn, use the agent as a tutor, not a generator.
