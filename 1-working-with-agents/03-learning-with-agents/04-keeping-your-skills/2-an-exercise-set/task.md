importance: 3

---

# An exercise set

Ask your agent for five SQL exercises on the `bookmarks` table, as in the article. Do them in `psql` against `bookmarks_test` without the agent's help, after inserting a dozen bookmarks with varied dates. (Hint: `INSERT ... VALUES (..., now() - interval '3 days')` sets `created_at` in the past.)

Then have the agent check each answer by running it. Which ones did you get wrong, and what does that tell you to practice?
