1. **Delivering.** A mechanical rename teaches nothing, and it's easy to check: the build compiles and the tests pass.
2. **Delivering.** You know HTTP status codes well. Review that the header lists the right methods for each path.
3. **Learning.** Indexes are new to you, and they're the kind of decision you'll be asked about. One way: ask the agent how PostgreSQL uses an index for `ORDER BY created_at DESC LIMIT 50`, write the `CREATE INDEX` yourself, and check it with `EXPLAIN`. (systemsengineering.info covers [indexes](https://balaji1202.github.io/systemsengineering.info/indexes.html) and [query plans](https://balaji1202.github.io/systemsengineering.info/query-plans.html).)
4. **A mix.** Delegate the routing and JSON parsing; the `UPDATE ... RETURNING` statement, the not-found case, and the validation are the SQL part you're learning.
5. **Learning.** It's a change to `Urls.normalize`, the heart of the duplicate rule, and it has a trap worth finding yourself: is `/docs/` really the same page as `/docs` on every site?
6. **Delivering**, with a light review. Check that the commands it writes really work.

The pattern: which one you're doing depends on *you* and the *topic*, not on how big the task is. The tiny change in task 5 is learning; the bigger change in task 2 is delivering.
