Line by line:

- **"You are an expert Java developer... best practices."** Delete. Generic; it changes nothing.
- **The `Bookmark` fields.** Delete. The agent can read `Bookmark.java`, and this line goes stale when a field is added.
- **The formatting rules.** Delete, and use a formatter instead, with its command in the file. A tool enforces style exactly; a paragraph doesn't.
- **"Be careful with the database."** Rewrite as the specific rule: tests use `bookmarks_test` only, and why.
- **The PATCH title length.** Delete: it's task-specific, and the limit already lives in `BookmarkStore`. Task details go in the brief.
- **"Run tests with mvn test."** Rewrite: it's wrong. There's no Maven here; the command is `./test.sh`. A wrong command is worse than none: the agent tries it, fails, and starts guessing.
- **The password.** Delete immediately, and **change the password**: it's been committed and sent to the model provider. [Secrets](info:secrets) covers what to do.
- **Spring Boot.** Delete. A wish in a context file invites the agent to start the migration.

What's left, rewritten:

```markdown
# bookmarks

## Commands
- Test: `./test.sh` (needs the se-postgres container and PGPASSWORD set)

## Rules
- Tests use the bookmarks_test database only; BookmarkStoreTest deletes every
  row in it. Never point a test at the bookmarks database.
```

Then add back the useful lines from the article's version: layout pointers, no dependencies, never edit tests to pass, `PreparedStatement` only.
