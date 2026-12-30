importance: 5

---

# Two worktrees, two databases

In your bookmarks repo:

1. Create two worktrees, `../bookmarks-a` on a new branch `try-a` and `../bookmarks-b` on a new branch `try-b`.
2. Make both able to run `./test.sh` at the same time without interfering: each needs `PGPASSWORD` and its own test database.
3. Run the tests in both at once (two terminals, or `&` in one).
4. Clean up: remove both worktrees and delete both branches, leaving `git worktree list` with only the main folder.
