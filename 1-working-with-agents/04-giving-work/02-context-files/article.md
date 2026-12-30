# Project context files

By your fifth session on the bookmarks repo, you've typed the same things many times: "run `./test.sh` to test", "the tests use `bookmarks_test`", "don't add dependencies", "never edit a test to make it pass". Each session starts empty ([What the agent sees](info:what-it-sees)), so each session needs telling again, and the time you forget is the time it wipes your data.

A **project context file** fixes this. It's a Markdown file in the repository that the agent reads at the start of every session. You write the standing instructions once, commit them, and every session, and every teammate's session, starts with them.

## A context file for the bookmarks repo

Create `AGENTS.md` in the repo root:

```markdown
# bookmarks

Bookmarks API: Java 25, com.sun.net.httpserver, plain JDBC, PostgreSQL 18. No frameworks.

## Commands
- Build: `./build.sh`
- Test: `./test.sh` (needs the `se-postgres` container running and `PGPASSWORD` set)
- Run: `./run.sh` (http://127.0.0.1:8080)

## Layout
- `src/bookmarks/Urls.java`: URL normalization, the duplicate rule. Core logic.
- `src/bookmarks/BookmarkStore.java`: all SQL. `schema.sql`: the table.
- `src/bookmarks/BookmarksHandler.java`: routing and status codes.
- `test/bookmarks/`: main-method tests using `Check`. No JUnit.

## Rules
- Don't add dependencies. Ask first if you think one is needed.
- Never edit a test to make it pass. If a test looks wrong, stop and say why.
- SQL uses PreparedStatement parameters, never string concatenation.
- Tests use the `bookmarks_test` database only.
- Don't read or print `.env`.
- I'm learning URL handling and SQL: for `Urls.java` and the queries in
  `BookmarkStore.java`, explain and review, but don't write the code unless I ask.
```

That's the whole file: about 25 lines. Start a fresh session and ask "How do I run the tests, and which database do they use?" The agent answers from the file without searching.

Look at what each section does.

**Commands.** The single most useful thing in any context file. With the exact build and test commands, the agent can close its own [feedback loop](info:the-agent-loop) without guessing (`mvn test`? `gradle test`? there's no build tool here). Note the condition: tests need the container and `PGPASSWORD`. That one line saves a confused session when the database is down.

**Layout.** Not a full tour, just pointers to where the important things are, so the agent reads the right file first. "Core logic" tells it which file deserves extra care.

**Rules.** Each rule is there because an agent would otherwise get it wrong:

- *No dependencies*: agents add libraries readily, and each one is a [risk](info:dependencies).
- *Never edit a test to make it pass*: the [reward-hacking](info:why-agents-go-wrong) failure, headed off before it happens.
- *PreparedStatement*: a security rule that matters more than any style rule.
- *`bookmarks_test` only*: the wiped-data story from [Why agents go wrong](info:why-agents-go-wrong).
- *Don't read `.env`*: a request, not a guarantee; [Secrets](info:secrets) explains how to enforce it.
- *The learning line*: optional. If you want to write the URL and SQL code yourself while you learn ([Learning vs. delivering](info:the-rule)), this saves saying so in every prompt. Delete it when you don't.

## What goes in

A line earns its place if, without it, an agent would likely do the wrong thing. That usually means:

- **Commands**: build, test, run, lint, format, and the faster variant for a single test.
- **Non-obvious facts**: "tests wipe `bookmarks_test`", "the `legacy/` folder is generated; don't edit it".
- **Rules for every task**: dependencies, tests, security, what never to touch.
- **Conventions that differ from the usual**: "we return errors as `{"error": ...}`", "no frameworks".
- **Pointers**: where the core logic, the SQL, the tests live.
- **Lessons**: when the agent makes the same mistake twice, add one line that prevents it.

## What stays out

Every line is read in every session, costs context, and competes for the model's attention with your actual task. So leave out:

- **What the code already says.** "`Bookmark` is a record with id, url, title, and createdAt": the agent can read `Bookmark.java`.
- **Generic advice.** "Write clean, maintainable code." "Follow best practices." It changes nothing.
- **Long style guides.** Use a formatter and a linter, and put the command in the file ([Types, linters and formatters](info:types-and-linters)). A tool enforces style better than a paragraph.
- **Task-specific instructions.** "The limit should be 1 to 100" belongs in today's [brief](info:task-briefs), not in every future session.
- **Secrets.** Never. The file is committed, and it's sent to the model provider in every session.
- **Wishes.** "We're moving to Spring Boot next quarter" invites the agent to start moving.

Here's a weak version of a rule and a strong one:

```markdown
- Be careful with the database.
```

```markdown
- Tests use the bookmarks_test database only. BookmarkStoreTest deletes every
  row in it. Never point a test at the bookmarks database.
```

The strong one says what, why, and what not to do.

```warn header="A context file is a request, not a lock"
The agent reads the rules and usually follows them, but nothing forces it to. Late in a long session, or when a rule conflicts with finishing the task, it can break one. For rules that must hold, such as never reading `.env` or never pushing, use the harness's permission settings ([Permissions, approvals and sandboxes](info:permissions-sandboxes)), which are enforced by code.
```

## Keep it short and alive

Treat the context file like code:

- **Review changes** to it in pull requests. It shapes every agent session on the team.
- **Keep it short.** A page is plenty for most repos. If it grows past that, look for lines the code or a tool could carry instead.
- **Update it from mistakes.** When you correct the agent for the same thing twice, the correction belongs in the file.
- **Prune it.** Delete rules for problems that no longer exist, such as a folder that's gone or a command that changed. A wrong command in a context file is worse than none.

## Personal and folder-level files

Most agents read more than one context file:

- A **project file** in the repo root, shared by the team: commands, rules, conventions.
- A **personal file** in your home folder, for you only: your preferences, such as "explain SQL before writing it, I'm learning it", or "answer briefly".
- **Folder files** in subfolders of large repos, read when the agent works there: "this module talks to the payments provider; never call it in tests".

Put things where they belong. In a team repo, "I'm learning SQL" goes in your personal file, not the shared one.

```smart header="Today's tools"
Two file names are common at the time of writing. `AGENTS.md` is a shared convention read by many agents, including OpenAI's Codex CLI, Cursor, and GitHub Copilot. Claude Code reads `CLAUDE.md` (in the project, and a personal one in your home folder), and a `CLAUDE.md` can pull in another file with an `@` import, so a one-line `CLAUDE.md` containing `@AGENTS.md` lets one file serve both. Gemini CLI uses `GEMINI.md` by default, Cursor also has its own rules folder, and Aider loads a conventions file you name. Check your tool's documentation for the exact names and locations; the content advice above applies to all of them.
```

## Summary

- A **context file** is a committed Markdown file every session reads first: write standing instructions once.
- Put in commands, non-obvious facts, rules for every task, unusual conventions, pointers, and lessons from repeated mistakes.
- Leave out what the code says, generic advice, long style guides, task-specific details, secrets, and wishes.
- Say what, why, and what not to do; one specific rule beats three vague ones.
- It's a request, not enforcement: back important rules with permissions.
- Keep it short, reviewed, and up to date. Personal preferences go in your personal file.
