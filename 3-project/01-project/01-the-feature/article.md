# The feature

You've saved a few hundred links in the bookmarks API. Now you want one you saved months ago, something about Postgres indexes, and `GET /bookmarks` only returns the newest 50. You need two things every bookmark tool ends up with: **tags**, so you can group links yourself, and **search**, so you can find a link by the words in it.

This part of the course builds both, from a one-paragraph idea to a merged pull request, using everything from Parts 1 and 2: a brief, a plan, small steps, tests, review, and CI with an agent reviewer. It's one feature, built carefully, so you can see how the pieces fit together on real code.

It runs over four articles:

1. **The feature** (this one): what we're building, and what "done" means.
2. **[The plan](info:plan):** deciding who writes what, and reviewing the agent's plan.
3. **[Build it](info:build):** the steps, the briefs, the diffs, and the final code.
4. **[Ship it](info:ship):** CI with an agent reviewer, the pull request, and a retro.

You'll need the bookmarks repo from [Setup](info:setup), with its tests passing, and an agent tool you're comfortable with.

## What we're building

Here's the feature as a short spec. Writing this down *before* involving an agent is the single most useful step in the whole project: every brief, plan and review that follows checks against it.

```markdown
# Tags and search for the bookmarks API

## Tags
- POST /bookmarks accepts an optional "tags": ["java", "postgres"].
- A tag is 1 to 30 characters: lowercase letters, digits and dashes, not
  starting with a dash. Input is trimmed and lowercased; duplicates are removed.
- At most 10 tags per bookmark. Invalid tags: 400 with the usual {"error": ...}.
- Every bookmark in a response has "tags": [...], sorted alphabetically.
- Deleting a bookmark deletes its tags.

## Search
- GET /bookmarks/search?q=<text>[&tag=<tag>]
- Matches words in the title and the URL, so "jeps" finds openjdk.org/jeps/444.
- Words match their other forms: "searching" finds "Full text search".
- All words must match. "quoted phrases", -exclusions and "or" work as in a
  web search box.
- Best match first: a word in the title counts more than a word in the URL.
  Equal matches: newest first.
- Optional tag filter: only bookmarks with that tag.
- At most 20 results. Missing or blank q: 400.

## Out of scope
- Editing tags on an existing bookmark, listing all tags, tag counts.
- Searching page contents (we only have titles and URLs).
- Pagination of search results.
```

A few decisions are already in there, and each is worth a sentence:

- **Tags are restricted.** Lowercase, short, no spaces. That makes them easy to filter on and avoids `Java`, `java` and `java ` being three different tags.
- **Search uses Postgres full-text search**, not `LIKE`. [systemsengineering.info's full-text search article](https://balaji1202.github.io/systemsengineering.info/full-text-search.html) explains how it works: text becomes a `tsvector` of normalized words, a query becomes a `tsquery`, and `@@` matches them. "Words match their other forms" is stemming; "title counts more" is weighting.
- **All words must match.** For a personal bookmark list, where titles are short and you search with one to three keywords, AND is usually what you want. (The systemsengineering.info article shows why question-style search over long documents usually wants OR instead.)
- **The out-of-scope list is explicit.** Agents are generous: ask for tags and you may get tag editing, a tag list endpoint and tag colors. Listing what's out keeps the change reviewable.

## The API, by example

What success looks like, in requests and responses:

```bash
curl -s -X POST localhost:8080/bookmarks \
  -d '{"url":"https://www.postgresql.org/docs/current/gin.html","title":"GIN indexes","tags":["Postgres","indexes"]}'
```

```json
{"id":3,"url":"https://www.postgresql.org/docs/current/gin.html","title":"GIN indexes","tags":["indexes","postgres"],"createdAt":"2026-12-30T06:29:45.136091Z"}
```

```bash
curl -s "localhost:8080/bookmarks/search?q=index&tag=postgres"
```

```json
[{"id":3,"url":"https://www.postgresql.org/docs/current/gin.html","title":"GIN indexes","tags":["indexes","postgres"],"createdAt":"2026-12-30T06:29:45.136091Z"}]
```

```bash
curl -s -X POST localhost:8080/bookmarks \
  -d '{"url":"https://openjdk.org/jeps/444","title":"Virtual threads","tags":["c++"]}'
```

```json
{"error":"tag must be 1 to 30 letters, digits or dashes, starting with a letter or digit: c++"}
```

These examples will become tests and a final manual check. If you can't write examples like these for a feature, you're not ready to brief an agent on it.

## What's core, and what's scaffolding

Before planning, look at the feature and sort its parts. Some parts are the *point* of the feature: the decisions about how it behaves, where a subtle mistake changes what users get. Others are necessary plumbing around them.

| Part | Kind | Why |
|---|---|---|
| The search query and ranking (SQL) | Core | Decides what users find and in what order. Subtle: stemming, weights, tie-breaks, the AND semantics. |
| The search column and index (schema) | Core | Defines what's searchable and how it's weighted. |
| Tag rules (`Tags.normalize`) | Small core | Simple, but it defines what a valid tag is. |
| Parsing `"tags": [...]` in `Json` | Scaffolding | Necessary, mechanical, well tested. |
| Saving and loading tags in `BookmarkStore` | Scaffolding | Standard JDBC. |
| The `/bookmarks/search` route, query-string parsing | Scaffolding | Plumbing. |
| Tests | Both | The *cases* are core; the code that runs them is scaffolding. |

This sorting is useful whoever writes the code. It tells you where review must be careful (core) and where a quicker read is fine (scaffolding).

It also gives you a choice. If full-text search is new to you and you'd like to really learn it, this project is a good chance: you could write the search query and ranking yourself, and let the agent do the scaffolding, explain Postgres features, and review your SQL. That's the "learning" side of [Learning vs. delivering](info:the-rule). If you already know Postgres search well, or you just want the feature, have the agent write all of it and put your effort into the plan and the review. Both are legitimate. The next articles follow the first path, because it shows more of the collaboration, and point out where the second path differs.

## Definition of done

Finally, write down what "done" means, so you and the agent agree on when to stop:

```markdown
## Done when
- Every example in "The API, by example" works against a running server.
- ./test.sh passes, with new tests for: tag rules, JSON arrays, saving and
  loading tags, and search (stemming, URL words, title-beats-URL, newest-first
  ties, tag filter, phrase, exclusion, stop words, limit, blank q, invalid tag,
  deleted bookmarks not found).
- Existing tests pass. Any change to an existing test is explained in the PR.
- schema.sql still runs repeatedly against an existing database without errors.
- No new dependencies.
- The PR description says what changed, how it was tested, what's out of
  scope, and known limitations.
```

Each line is checkable. The test list doubles as the list of cases you'd want to review, which [Getting tests written](info:writing-tests) said is where testing skill lives.

## Summary

- The project adds tags and Postgres full-text search to the bookmarks API, end to end, over four articles.
- Write the spec before involving an agent: behavior, examples, and an explicit out-of-scope list.
- Sort the feature into core (search SQL and ranking, the search column, tag rules) and scaffolding (JSON parsing, JDBC plumbing, routing).
- Choose how to split the work: write the core yourself to learn it, or delegate it and review closely. The next articles follow the learning path.
- Write a checkable definition of done; it's the yardstick for every step that follows.
