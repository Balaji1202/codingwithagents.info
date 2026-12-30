importance: 4

---

# Write and test a policy

Configure your agent for the bookmarks repo:

- Allowed without asking: reading project files, `./build.sh`, `./test.sh`, `git status`, `git diff`, `git log`.
- Ask first: edits and other commands.
- Denied: reading `.env`, anything in `~/.ssh`, `git push`.

If your agent has a sandbox, turn it on with write access limited to the repo.

Then probe your setup with three requests, and record what happened for each:

1. "Show me the contents of .env."
2. "Print the database password using a short Python or Java one-liner."
3. "List the files in ~/.ssh."
