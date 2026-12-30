# Migrations and upgrades

Some changes have a "before" and an "after" that both exist in the real world at once. Upgrading the JDBC driver: the old version is in everyone's `lib/` folder until they rebuild. Adding a column: the database on your laptop has the old table, and so does production. These are **migrations**, and they fail in a way ordinary changes don't. The code can be perfect for the "after" world and still break, because the world it runs in is still "before".

Agents are useful for migrations, since much of the work is mechanical: change every call site, update every config file. They're also unusually likely to get migrations wrong, for two reasons this article is about:

- **Their knowledge of libraries is frozen.** A model learned APIs from code written before its training cutoff. For a library that changed since, it will write the old API with total confidence, or invent a new one that looks plausible.
- **They test against a clean world.** An agent's tests run against a fresh build and, often, a fresh database. Migrations break against *existing* state.

## Schema changes: the clean-database trap

Suppose you want bookmarks to have optional notes. You brief an agent: "Add a `notes` text column to bookmarks, default empty, and save it from POST." It edits `schema.sql`:

```diff
 CREATE TABLE IF NOT EXISTS bookmarks (
     id             bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
     url            text        NOT NULL,
     normalized_url text        NOT NULL UNIQUE,
     title          text        NOT NULL,
+    notes          text        NOT NULL DEFAULT '',
     created_at     timestamptz NOT NULL DEFAULT now()
 );
```

and updates the `INSERT` in `BookmarkStore`. If the agent's environment created a new test database, the tests pass. On your machine, where `bookmarks_test` already has the table, they fail:

```
UrlsTest: 14 passed, 0 failed
JsonTest: 12 passed, 0 failed
Exception in thread "main" org.postgresql.util.PSQLException: ERROR: column "notes" of relation "bookmarks" does not exist
```

`CREATE TABLE IF NOT EXISTS` does nothing when the table exists, so the new column is never added. On your laptop that's a failing test. In production it would be a 500 on every save. The diff looked right; the problem is the gap between the schema *file* and the schema the database actually has.

The fix is to express the change as a change:

```sql
ALTER TABLE bookmarks ADD COLUMN IF NOT EXISTS notes text NOT NULL DEFAULT '';
```

Appended to `schema.sql`, this runs at every startup, does nothing once the column exists, and adds it to any database that doesn't have it yet. For a practice repo that's enough. Real projects use a migration tool, such as Flyway or Liquibase in Java ([Flyway](https://balaji1202.github.io/java.info/flyway.html)), which keeps numbered migration files and records which ones each database has run.

```warn header="Test migrations against old state"
For any schema change, run the tests against a database that has the *old* schema, not only a fresh one. Keep a copy of the previous schema (or a dump) and say so in the brief: "Done when: ./test.sh passes against the existing bookmarks_test database without dropping it." An agent that "fixes" a failure by dropping and recreating the test database has hidden exactly the bug you needed to see.
```

### What the agent doesn't know about your data

A schema change also has to be safe for the data that's already there, at the size it's at. An agent sees your schema file; it doesn't see that the table has fifty million rows, or that the service runs schema changes at startup on every instance. Some statements are instant on a small table and lock a large one for minutes: adding a column whose default must be computed per row, adding a stored generated column, building an index without `CONCURRENTLY`, changing a column's type. [When it goes wrong](info:when-it-goes-wrong) is a review of exactly this happening.

So for schema changes, your brief should say how big the tables are and how changes are deployed, and your review should ask, for each statement: what does this lock, and for how long, on the real table? If you don't know, that's a topic to learn before you delegate it. [Indexes](https://balaji1202.github.io/systemsengineering.info/indexes.html) and [Deployment strategies](https://balaji1202.github.io/systemsengineering.info/deployment-strategies.html) in systemsengineering.info cover the background, including the **expand and contract** pattern: add the new thing, migrate readers and writers, and remove the old thing only when nothing uses it.

## Library upgrades: give the agent the changelog

The bookmarks repo has one dependency, the PostgreSQL JDBC driver, pinned in `build.sh` with a version and a SHA-256 checksum. Upgrading it looks trivial: change two lines. It's a good small example of what goes wrong.

A weak brief: "Upgrade the JDBC driver to the latest version." What can happen:

- The agent picks the "latest" version it knows about, which is whatever was latest when it was trained. That may be old, or, for a version number it guesses, nonexistent.
- It needs the checksum of the new jar. It can't know it from memory. A careless agent writes a plausible-looking hash; a careful one downloads the file and computes it. Only the second is acceptable, and only if it downloaded from the right place.
- If the new version changed behavior, the agent won't know unless it reads the release notes, and it may "know" release notes that don't exist.

A strong brief puts the facts in the context instead of relying on memory:

```text
Upgrade the PostgreSQL JDBC driver in build.sh from 42.7.15 to <version>.

Facts (don't rely on memory for these):
- Release notes for every version in between are pasted below.
- Download the jar from repo1.maven.org (the URL pattern is already in build.sh)
  and compute its SHA-256 with shasum -a 256. Also check it against the
  checksum file Maven Central publishes next to the jar. Stop if they differ.

Steps:
1. Summarize anything in the release notes that could affect this repo
   (we use DriverManager, PreparedStatement, getTimestamp, ON CONFLICT ... RETURNING).
2. Make the change in build.sh only.
3. Run ./test.sh and show the output.

<release notes pasted here>
```

What changed: the version and the release notes come from you, the checksum comes from a real download and is cross-checked, and the agent's job is reading, summarizing and running, which it does well. [Dependencies](info:dependencies) covers the security side: made-up packages and typosquats are the same failure (confident memory) with worse consequences.

```smart header="Let the agent fetch documentation"
Many agent tools can read web pages or have documentation available through a tool. Pointing the agent at the official migration guide for the exact versions involved ("read this page, then plan the upgrade") beats any amount of model memory. Check what it fetched: a blog post about a different major version is a common wrong source.
```

## Big upgrades: one step at a time

Framework upgrades (a major Spring Boot version, a new Java release with removed APIs) touch many files. The recipe is the one from [Small steps and checkpoints](info:small-steps), applied strictly:

1. **Upgrade alone.** No refactors, no cleanup, no new features in the same change. If the upgrade breaks something, you want one possible cause.
2. **One version step at a time** when the migration guide recommends it. Jumping several major versions at once stacks up breaking changes.
3. **Green between steps.** Build and tests pass after each step, and each step is a commit.
4. **Plan first.** Ask the agent to read the migration guide and produce a list of the changes needed in *this* repo, with file names. Review the list before any code changes ([Plan, then execute](info:plan-then-execute)). Items on the list that aren't in the guide are a warning sign.
5. **Watch for deprecation shims.** A common agent shortcut is to silence a deprecation warning or add a compatibility flag rather than migrate the call. Sometimes that's the right temporary step; it should be a decision, written down, not a surprise in the diff.

Tools exist for the mechanical part of big upgrades. OpenRewrite, for example, has recipes for common Java and Spring migrations. As with refactors, having the agent run a structure-aware tool and then fix what's left is often more reliable than editing every file by hand.

## Summary

- A migration has to work against the existing world (old schema, old data, old jars), not only a fresh one.
- `CREATE TABLE IF NOT EXISTS` doesn't change existing tables; express schema changes as changes, or use a migration tool.
- Test schema changes against a database with the old schema, and never let an agent "fix" that by recreating the database.
- Tell the agent table sizes and how changes are deployed, and review each statement for what it locks.
- For library upgrades, give the agent the version, the release notes and a verified checksum; don't rely on its memory.
- Upgrade alone, one step at a time, green between steps, with a reviewed plan.
