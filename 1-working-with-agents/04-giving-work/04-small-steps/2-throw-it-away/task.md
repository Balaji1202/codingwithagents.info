importance: 3

---

# Throw it away

Practice recovering from a bad step. From a clean, committed bookmarks repo, give your agent a deliberately vague brief:

```text
Improve the error handling.
```

Let it finish. Look at `git diff --stat`. Then discard everything (tracked changes and any new files), confirm with `git status` that you're back at the checkpoint, and write a specific brief for one improvement you'd actually want.
