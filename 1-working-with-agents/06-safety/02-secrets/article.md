# Secrets

`BookmarkStoreTest` fails with `password authentication failed for user "postgres"`. You ask the agent to fix it. To investigate, it runs:

```bash
env | grep PG
cat .env
```

and then, to "make the tests work without setup", proposes:

```diff
-        BookmarkStore store = new BookmarkStore(url,
-                System.getenv().getOrDefault("PGUSER", "postgres"), System.getenv("PGPASSWORD"));
+        BookmarkStore store = new BookmarkStore(url,
+                System.getenv().getOrDefault("PGUSER", "postgres"),
+                System.getenv().getOrDefault("PGPASSWORD", "pick-a-local-password"));
```

In two steps, your password went into the agent's context, from there to the model provider, into the session transcript saved on your disk, and almost into a committed file. The real problem, a new terminal where you forgot `set -a; source .env; set +a`, didn't need any of it.

The password here guards a local database with test data, so not much is lost. The same moves with a cloud key or a production database URL are serious. This article is about keeping secrets out of two places: **the context** and **the repo**.

## Where secrets go in an agent session

Anything that enters the context ([What the agent sees](info:what-it-sees)) travels further than your terminal:

- **To the model provider**, with every step of the session. What happens to it there depends on the provider's data policies and your plan; either way, it has left your machine.
- **Into transcripts.** Most agents save sessions to disk so you can resume them. A secret printed once now sits in a file in your home folder.
- **Into later output.** Once a secret is in the context, the model can repeat it: in a test, a config file, a commit message, a pull request description, an error message.

And secrets reach the context in ordinary ways: reading `.env` or a config file, running `env` or `printenv`, printing a connection string in a log, a stack trace that includes a URL with a password in it, or you pasting a log without looking at it.

## Where secrets go in the repo

Agents put secrets into code for the same reason they [swallow exceptions](info:reading-ai-code): it makes the immediate problem disappear. Watch diffs for:

- a fallback value for a secret, as in the opening diff,
- a real value copied into `.env.example`, a README, or a test,
- a new config file with a token in it, and no matching `.gitignore` entry,
- a `.gitignore` line removed "because the file was needed".

Committed secrets are very hard to take back: anyone who cloned or forked the repo has them, and removing a file from the latest commit leaves it in history.

## Keep them out of the context

**Don't make them readable.** Deny reading `.env` and credential folders in the agent's permissions, and better, use a sandbox that hides them ([Permissions, approvals and sandboxes](info:permissions-sandboxes)). A rule in the context file ("don't read `.env`") is a polite request on top of that, not a replacement.

**Start the agent with a small environment.** Every environment variable in your shell is inherited by every command the agent runs, and one `env` prints them all. Start the agent from a shell that has only what the work needs, not your everyday shell with every token exported.

**Redact before you paste.** When you paste a log or an error into the session, read it first. Replace tokens, passwords, and connection strings with placeholders.

**Never give it production secrets.** No production database URLs, payment keys, or cloud admin credentials in an agent session on your machine. If a task needs production access, the agent [prepares, and you run](info:when-not-to-delegate).

## Give the agent its own, weaker credential

The tests need a database password, and so does the agent when it runs them. Rather than sharing yours, give the agent a credential that can do only what the tests need: a PostgreSQL role that owns the test table and nothing else.

```bash
docker exec -it se-postgres psql -U postgres -d bookmarks_test
```

```sql
CREATE ROLE bookmarks_agent LOGIN PASSWORD 'another-local-password';
GRANT CREATE ON SCHEMA public TO bookmarks_agent;
ALTER TABLE bookmarks OWNER TO bookmarks_agent;   -- if the table already exists
REVOKE CONNECT ON DATABASE bookmarks FROM PUBLIC;
```

The last line stops roles you haven't explicitly allowed from connecting to the `bookmarks` database at all (the `postgres` superuser still can). Then start the agent from a shell with:

```bash
export PGUSER=bookmarks_agent
export PGPASSWORD=another-local-password
```

`./test.sh` passes: `BookmarkStoreTest` reads `PGUSER` and `PGPASSWORD`. But the same credentials can't touch your real bookmarks:

```
FATAL:  permission denied for database "bookmarks"
DETAIL:  User does not have CONNECT privilege.
```

If this password ends up in a transcript, the worst it can do is delete test data. That's the idea behind every rule in this chapter: assume things will leak, and make what leaks worth little.

## Keep them out of the repo

- **`.gitignore` first.** Before a secret file exists, its name should be in `.gitignore`. The bookmarks repo ignores `.env` from the first commit.
- **Example files with fake values.** `.env.example` shows which variables exist, with obviously fake values.
- **Scan before you push.** A secret scanner checks commits for things that look like keys and passwords, and can run before each commit and on the server. It catches the mistakes reviewers miss.
- **Read diffs for secrets.** Add it to your review: any string that looks like a key, any change to `.gitignore`, any new config file ([Reviewing a diff](info:reviewing-a-diff)).

## If a secret leaks

If a real secret reached a session's context, a commit, or a pushed branch:

1. **Rotate it.** Change the password or revoke the key at the source, right away. This is the only real fix: a leaked secret that no longer works is harmless.
2. **Then clean up**: remove it from the code, and from history if it was committed; delete the transcript if your tool stores one.
3. **Check for use**, if the service keeps access logs.
4. **Fix the path** it leaked through: a missing deny rule, a broad environment, a missing `.gitignore` line.

```warn header="Deleting isn't rotating"
Removing a secret from the latest commit, or even rewriting history, doesn't un-leak it. Clones, forks, caches, and transcripts may still have it. Treat every leaked secret as known to others, and rotate it.
```

```smart header="Today's tools"
Common secret scanners at the time of writing include gitleaks and TruffleHog, which run locally or in CI, and GitHub's secret scanning with push protection, which blocks pushes that contain known key formats. Most coding agents store transcripts under a folder in your home directory; check your tool's documentation for where, and for how long. [Secrets management](https://balaji1202.github.io/systemsengineering.info/secrets-management.html) on systemsengineering.info covers secrets in deployed systems, if you want to go further.
```

## Summary

- Secrets in an agent session travel: to the model provider, into transcripts, and into later output.
- Agents put secrets into code to make problems go away: fallbacks, example files, config files. Watch diffs for them.
- Keep secrets unreadable (deny rules, sandbox), start agents with a small environment, and redact what you paste.
- Give the agent its own low-privilege credential, so a leak is worth little.
- `.gitignore` first, fake example values, and a secret scanner before pushing.
- If a secret leaks, rotate it first; deleting it isn't enough.
