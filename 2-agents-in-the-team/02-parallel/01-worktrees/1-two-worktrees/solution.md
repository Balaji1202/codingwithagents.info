From the main folder of the repo, on `main`, with `PGPASSWORD` loaded (`set -a; source .env; set +a`):

```bash
git worktree add ../bookmarks-a -b try-a
git worktree add ../bookmarks-b -b try-b

docker exec se-postgres psql -U postgres -c 'CREATE DATABASE bookmarks_test_a'
docker exec se-postgres psql -U postgres -c 'CREATE DATABASE bookmarks_test_b'

(cd ../bookmarks-a && BOOKMARKS_TEST_DB_URL=jdbc:postgresql://localhost:5432/bookmarks_test_a ./test.sh) &
(cd ../bookmarks-b && BOOKMARKS_TEST_DB_URL=jdbc:postgresql://localhost:5432/bookmarks_test_b ./test.sh) &
wait
```

Both print `All tests passed.` (their output may interleave). Each `build.sh` downloads the JDBC driver into its own `lib/`, because `lib/` isn't tracked.

`PGPASSWORD` is inherited from your shell, so there was no need to copy `.env`. If you start an agent in a worktree and it loads `.env` itself, copy the file in; never commit it.

Clean up:

```bash
git worktree remove ../bookmarks-a
git worktree remove ../bookmarks-b
git branch -d try-a try-b
git worktree list
docker exec se-postgres psql -U postgres -c 'DROP DATABASE bookmarks_test_a' -c 'DROP DATABASE bookmarks_test_b'
```

`git worktree remove` may refuse if the build left untracked files that aren't ignored. Here `out/` and `lib/` are both in `.gitignore`, so it doesn't. `git branch -d` (lowercase) refuses to delete a branch with commits that aren't merged, which is a good safety net; use `-D` only when you mean to throw work away.

To see the interference you avoided, run both with the *same* `BOOKMARKS_TEST_DB_URL` a few times. Both runs truncate the table and insert the same URLs, so one of them usually crashes with something like:

```
Exception in thread "main" java.util.NoSuchElementException: No value present
```

That's `orElseThrow()` on an `add` that returned empty, because the *other* run had just saved the same URL. Depending on timing, you'll see different failures, or none. That's what "flaky" tests from parallel agents usually are: not flaky code, but shared state.
