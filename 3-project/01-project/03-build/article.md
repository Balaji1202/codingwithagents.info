# Build it

You have a spec ([The feature](info:the-feature)) and a reviewed plan ([The plan](info:plan)) saved in `docs/`. Now the code, one step at a time, each step ending with `./test.sh` green and a commit ([Small steps and checkpoints](info:small-steps)). This article shows each step's brief, the parts of the diff worth reading, the two places where things went wrong, and the final code.

The steps, from the updated plan:

| Step | What | Who writes it |
|---|---|---|
| 1 | `Json` parses arrays of strings | agent |
| 2 | `Tags.normalize` | agent |
| 3 | `bookmark_tags` table; save and load tags | agent |
| 4 | Search column and index in `schema.sql` | you |
| 5a | Search test cases, then failing `SearchTest` | you choose cases, agent writes |
| 5b | `BookmarkStore.search` | you |
| 6 | HTTP: tags in `POST`, `GET /bookmarks/search` | agent |

If you're delegating the core too, steps 4 and 5b become agent steps with your closest review. Everything else is the same.

## Step 1: JSON arrays

The brief, short because the plan carries the detail:

```text
Step 1 of docs/tags-search-plan.md: Json arrays of strings.
- Add the JsonTest cases from the plan first and show me they fail.
- Then extend Json.parseObject so a value may be an array of strings
  (List<String>), and add Json.quoteAll(List<String>).
- Arrays of anything else, nested arrays and a top-level array stay rejected.
- Don't change any other behavior of Json; existing JsonTest checks must pass unchanged.
Done when: ./test.sh passes. Stop after this step.
```

The core of the diff is one new branch in `value()` and a method that mirrors the existing `object()`:

```diff
     private Object value() {
         char c = peek();
         if (c == '"') return string();
+        if (c == '[') return stringArray();
         if (c == '-' || Character.isDigit(c)) return number();
```

```java
private List<String> stringArray() {
    List<String> result = new ArrayList<>();
    expect('[');
    skipSpace();
    if (peek() == ']') { pos++; return result; }
    while (true) {
        skipSpace();
        if (peek() != '"') throw error("arrays may only contain strings");
        result.add(string());
        skipSpace();
        char c = next();
        if (c == ']') return result;
        if (c != ',') throw error("expected , or ]");
    }
}
```

Review: it follows the parser's existing style, reuses `string()` for escapes, and rejects `[1, 2]`, `["a", ["b"]]` and `["a",]`. The existing check that rejects a top-level `[1, 2]` still passes, because `parseObject` still starts with `object()`. ([Legacy code](info:legacy-code) shows how to pin the parser's other behavior first if you're nervous about changing it.) Commit.

## Step 2: tag rules

Small and well specified, so the brief points at the spec section and asks for tests from it. The result, `src/bookmarks/Tags.java`:

```java
package bookmarks;

import java.util.LinkedHashSet;
import java.util.List;
import java.util.Locale;
import java.util.Set;
import java.util.regex.Pattern;

/** Validates and normalizes the tags a user typed. */
public final class Tags {

    static final int MAX_TAGS = 10;
    private static final Pattern TAG = Pattern.compile("[a-z0-9][a-z0-9-]{0,29}");

    private Tags() {}

    /**
     * Returns the tags trimmed, lowercased and without duplicates, in the order given.
     *
     * @throws IllegalArgumentException if a tag is invalid or there are too many
     */
    public static List<String> normalize(List<String> input) {
        Set<String> result = new LinkedHashSet<>();
        for (String raw : input) {
            String tag = raw == null ? "" : raw.strip().toLowerCase(Locale.ROOT);
            if (!TAG.matcher(tag).matches()) {
                throw new IllegalArgumentException(
                        "tag must be 1 to 30 letters, digits or dashes, starting with a letter or digit: " + raw);
            }
            result.add(tag);
        }
        if (result.size() > MAX_TAGS) {
            throw new IllegalArgumentException("at most " + MAX_TAGS + " tags");
        }
        return List.copyOf(result);
    }
}
```

Review against the spec: trimmed and lowercased (with `Locale.ROOT`, so a Turkish system locale can't turn `I` into a dotless `ı`), duplicates removed after normalizing (`Java` and `java` count once), the limit applied to distinct tags. `TagsTest` has 11 checks, including a null tag and eleven tags. Commit.

## Step 3: storing tags

This step touches the schema, the `Bookmark` record and every query in `BookmarkStore`, and it's where the plan's test decision matters.

The schema addition:

```sql
-- Tags: lowercase words, at most 10 per bookmark (see Tags.java).
CREATE TABLE IF NOT EXISTS bookmark_tags (
    bookmark_id bigint NOT NULL REFERENCES bookmarks (id) ON DELETE CASCADE,
    tag         text   NOT NULL,
    PRIMARY KEY (bookmark_id, tag)
);
CREATE INDEX IF NOT EXISTS bookmark_tags_tag_idx ON bookmark_tags (tag);
```

The agent's approach to reading tags is neat: one shared column list, with the tags gathered by a subquery, so `find`, `list` and (later) `search` all return the same shape with no extra queries:

```java
/** The columns every query returns, in the shape read() expects. */
private static final String COLUMNS = """
        b.id, b.url, b.title, b.created_at,
        ARRAY(SELECT t.tag FROM bookmark_tags t WHERE t.bookmark_id = b.id ORDER BY t.tag) AS tags
        """;
```

Saving runs in one transaction: insert the bookmark with `ON CONFLICT DO NOTHING RETURNING id`, insert its tags as a batch, commit; roll back on any error. Two things to check in the review, and both are right: validation (`Urls.normalize`, the title rules, `Tags.normalize`) happens *before* the transaction opens, and a duplicate URL rolls back and returns empty without inserting tags.

When the agent ran the tests, the existing `BookmarkStoreTest` failed before reaching any check:

```
Exception in thread "main" org.postgresql.util.PSQLException: ERROR: cannot truncate a table referenced in a foreign key constraint
  Detail: Table "bookmark_tags" references "bookmarks".
  Hint: Truncate table "bookmark_tags" at the same time, or use TRUNCATE ... CASCADE.
```

This is the conflict the plan review anticipated. Because the plan had already approved this exact change, the agent made it and named it in the commit message, rather than stopping or quietly editing a test:

```diff
         try (Connection c = store.connect(); Statement s = c.createStatement()) {
-            s.execute("TRUNCATE bookmarks RESTART IDENTITY");
+            s.execute("TRUNCATE bookmarks, bookmark_tags RESTART IDENTITY");
         }
```

It changes test *setup*, not an assertion, which is the difference between maintaining a test and bending it ([Tests as guardrails](info:tests-as-guardrails)). Commit: "Store tags in bookmark_tags (BookmarkStoreTest: truncate the new table too)".

## Step 4: the search column (yours)

This is where you write code. With the tutor session from [The plan](info:plan) behind you, the decisions are:

- **What's searchable:** the title, and the words in the URL (`openjdk.org/jeps/444` should be findable by "jeps").
- **Weights:** title words `A`, URL words `C`, so a title match ranks above a URL match.
- **Stored, not computed per query:** a stored generated column keeps itself up to date and can be indexed.
- **A GIN index** on it, for fast `@@` matching on a large table.

The URL needs turning into words first: replace every run of non-alphanumeric characters with a space. Here's the first version:

```sql
ALTER TABLE bookmarks ADD COLUMN IF NOT EXISTS search tsvector
    GENERATED ALWAYS AS (
        setweight(to_tsvector('english', title), 'A') ||
        setweight(to_tsvector('simple', regexp_replace(url, '[^[:alnum:]]+', ' ', 'g')), 'C')
    ) STORED;
CREATE INDEX IF NOT EXISTS bookmarks_search_idx ON bookmarks USING gin (search);
```

The reasoning behind `'simple'` for the URL: URLs aren't English, so don't stem them. It seems sensible. Hold that thought until step 5.

Ask the agent to review it ("review my schema change against the spec; don't rewrite it"). It confirms that `to_tsvector` with an explicit configuration and `regexp_replace` are both immutable, which a generated column requires, and points out that on a large existing table adding a stored generated column rewrites the whole table under a lock: the risk the plan already accepted for this repo.

## Step 5a: tests first

Before writing the query, agree on the cases. Ask the agent to propose them from the spec; edit the list; then have it write `test/bookmarks/SearchTest.java` and add it to `test.sh`. The heart of it:

```java
Bookmark gin = save(store, "https://www.postgresql.org/docs/current/gin.html",
        "GIN indexes", "postgres", "indexes");
Bookmark fts = save(store, "https://www.postgresql.org/docs/current/textsearch.html",
        "Full text search in PostgreSQL", "postgres", "search");
Bookmark luke = save(store, "https://use-the-index-luke.com/",
        "Use the index, Luke: SQL indexing explained", "sql");
Bookmark vt = save(store, "https://openjdk.org/jeps/444", "Virtual threads", "java");

Check.equal(List.of(fts), store.search("searching", null, 10), "stemming: searching finds search");
Check.equal(List.of(vt), store.search("jeps", null, 10), "words in the url count");
Check.equal(List.of(fts, gin), store.search("postgresql", null, 10), "title beats url");
Check.equal(List.of(fts, gin), store.search("docs", null, 10), "equal rank: newest first");
Check.equal(List.of(gin), store.search("index", "postgres", 10), "tag filter");
Check.equal(List.of(luke), store.search("index -gin", null, 10), "exclusion");
Check.equal(List.of(fts), store.search("\"full text\"", null, 10), "phrase");
Check.equal(List.of(), store.search("index", "java", 10), "tag filter can empty the result");
Check.equal(List.of(), store.search("the", null, 10), "stop words alone match nothing");
Check.equal(1, store.search("postgresql", null, 1).size(), "limit");
```

plus checks for a blank query, an invalid tag, and a deleted bookmark no longer being found.

One case needed fixing while you reviewed the list. The agent's first draft had `search("index")` returning `[gin, luke]`, "title match ranks first, then newest". Both titles match "index", and Luke's title matches it twice ("index", "indexing"), so Luke ranks higher; the expected order was a guess about ranking, not a property from the spec. The replacement checks test what the spec actually says: title beats URL ("postgresql"), and ties go to the newest ("docs" appears only in two URLs). That's the kind of correction only someone reading the cases carefully makes ([Getting tests written](info:writing-tests)).

Add an empty `search` method that throws, run the tests, and watch `SearchTest` fail. Commit the failing tests on the branch, so the next step has a fixed target.

## Step 5b: the search query (yours)

```java
/**
 * Full-text search over titles and URLs, best match first.
 * Words are ANDed; "quoted phrases", -exclusions and "or" work as in a web search box.
 *
 * @param query what the user typed; must contain at least one searchable word
 * @param tag   only return bookmarks with this tag, or null for all
 */
public List<Bookmark> search(String query, String tag, int limit) throws SQLException {
    if (query == null || query.isBlank()) {
        throw new IllegalArgumentException("q is required");
    }
    String sql = """
            SELECT %s
            FROM bookmarks b, websearch_to_tsquery('english', ?) AS q
            WHERE b.search @@ q
              AND (?::text IS NULL
                   OR EXISTS (SELECT 1 FROM bookmark_tags t
                              WHERE t.bookmark_id = b.id AND t.tag = ?))
            ORDER BY ts_rank(b.search, q) DESC, b.created_at DESC, b.id DESC
            LIMIT ?
            """.formatted(COLUMNS);
    String cleanTag = tag == null ? null : Tags.normalize(List.of(tag)).getFirst();
    try (Connection c = connect(); PreparedStatement ps = c.prepareStatement(sql)) {
        ps.setString(1, query);
        ps.setString(2, cleanTag);
        ps.setString(3, cleanTag);
        ps.setInt(4, limit);
        try (ResultSet rs = ps.executeQuery()) {
            List<Bookmark> result = new ArrayList<>();
            while (rs.next()) result.add(read(rs));
            return result;
        }
    }
}
```

The choices, each traceable to the spec: `websearch_to_tsquery` for AND, phrases, `-` and `or`; `ts_rank` with the column's weights for "title counts more"; `created_at DESC, id DESC` for "equal matches, newest first" (the `id` makes the order total); the tag filter as `EXISTS`, normalized with the same rules as saving, so `?tag=Postgres` works; every value a parameter.

Run the tests:

```
FAIL words in the url count
  expected: [Bookmark[id=4, url=https://openjdk.org/jeps/444, title=Virtual threads, tags=[java], ...]]
  actual:   []
FAIL equal rank: newest first
  expected: [Bookmark[id=2, url=https://www.postgresql.org/docs/current/textsearch.html, ...], Bookmark[id=1, ...]]
  actual:   []
SearchTest: 13 passed, 2 failed
```

Both failures are URL words, and both come from step 4's `'simple'`. The *query* goes through `websearch_to_tsquery('english', ...)`, which stems "jeps" to `jep` and "docs" to `doc`. The URL was indexed with `'simple'`, which keeps `jeps` and `docs` as they are. Different forms, no match. Document and query must be processed with the same configuration. You can see it directly in `psql`:

```sql
SELECT to_tsvector('simple',  'docs') @@ websearch_to_tsquery('english', 'docs') AS simple_matches,
       to_tsvector('english', 'docs') @@ websearch_to_tsquery('english', 'docs') AS english_matches;
```

```
 simple_matches | english_matches
----------------+-----------------
 f              | t
```

Change `'simple'` to `'english'` in the generated column. Because the column already exists in your databases, `ADD COLUMN IF NOT EXISTS` won't change it; drop the column in the dev and test databases (`ALTER TABLE bookmarks DROP COLUMN search`) and rerun. That's exactly the kind of state-versus-file problem [Migrations and upgrades](info:migrations) warned about, here harmless because nothing is in production.

```
UrlsTest: 14 passed, 0 failed
JsonTest: 18 passed, 0 failed
TagsTest: 11 passed, 0 failed
BookmarkStoreTest: 11 passed, 0 failed
SearchTest: 15 passed, 0 failed
All tests passed.
```

Then ask the agent to review your query. Its useful points: the tag parameter is bound twice, which is correct but could be a named CTE if it grows; a query of only stop words ("the") produces an empty `tsquery`, Postgres logs a notice, and the result is empty, which the tests already pin; and on a four-row table `EXPLAIN` shows a sequential scan, which is expected, because the planner only prefers the index when the table is big enough. On a test table of 2 million generated rows, the same kind of query uses it:

```
->  Bitmap Index Scan on bm_search_idx (actual time=0.024..0.024 rows=1.00 loops=1)
      Index Cond: (search @@ '''titl'' & ''123456'''::tsquery)
```

Commit.

## Step 6: HTTP

The last step is plumbing, briefed with the spec's API examples as the "done when". The handler gets a `/bookmarks/search` branch, a `queryParams` helper that splits and URL-decodes the query string, and `create` reads optional tags:

```java
List<String> tags = switch (body.get("tags")) {
    case null -> List.of();
    case List<?> list -> list.stream().map(String.class::cast).toList();
    default -> throw new IllegalArgumentException("tags must be an array of strings");
};
```

The JSON array is built by the `toJsonArray` helper extracted in [Refactors](info:refactors), now used by both list and search. The final check is the spec's examples against a running server:

```bash
curl -s "localhost:8080/bookmarks/search?q=%22full+text%22"
curl -s -i "localhost:8080/bookmarks/search"
```

```
[{"id":1,"url":"https://www.postgresql.org/docs/current/textsearch.html","title":"Full text search in PostgreSQL","tags":["postgres","search"],"createdAt":"2026-12-30T06:29:45.077385Z"}]
HTTP/1.1 400 Bad Request
...
{"error":"q is required"}
```

The branch, in the end:

```
 schema.sql                            |  16 +++++
 src/bookmarks/Bookmark.java           |   8 ++-
 src/bookmarks/BookmarkStore.java      | 108 +++++++++++++++++++++++++++++-----
 src/bookmarks/BookmarksHandler.java   |  52 +++++++++++++---
 src/bookmarks/Json.java               |  33 ++++++++++-
 src/bookmarks/Tags.java               |  37 ++++++++++++
 test.sh                               |   2 +-
 test/bookmarks/BookmarkStoreTest.java |   2 +-
 test/bookmarks/JsonTest.java          |   9 +++
 test/bookmarks/SearchTest.java        |  59 +++++++++++++++++++
 test/bookmarks/TagsTest.java          |  28 +++++++++
 11 files changed, 326 insertions(+), 28 deletions(-)
```

About 330 lines over six commits, each reviewed when it was small. Reviewing it as one diff at the end would have been much harder, and the two problems (a guessed ranking order in a test, a configuration mismatch in the schema) would have been buried in it.

## Summary

- Build in the plan's steps, each with its own short brief, a green test run and a commit.
- Decisions made in the plan (like the approved `TRUNCATE` change) let the agent handle expected conflicts without bending tests or stopping.
- Write tests before the core code, and review the cases: an expected order based on a guess about ranking had to be replaced by checks of what the spec says.
- The core code's mistake (`'simple'` for URLs while queries use `'english'`) was caught by the tests, and understood by checking the two configurations directly in `psql`.
- Use the agent to review your own code too; it explains the plan behind a sequential scan and confirms immutability rules.
