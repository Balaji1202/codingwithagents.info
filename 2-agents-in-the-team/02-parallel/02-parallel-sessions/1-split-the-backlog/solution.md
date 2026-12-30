A collision map:

| | `BookmarkStore` | `BookmarksHandler` | `Main` | tests |
|---|---|---|---|---|
| 1. Location header | | `create` | | handler-level test (new) |
| 2. Title rule | `add` (validation) | | | `BookmarkStoreTest` |
| 3. Health | a `ping()` method, or uses `connect()` | | new context `/health` | new test |
| 4. Connection supplier | constructor, `connect()` | | constructs the store | every test that builds a store |

Reading it:

- **Task 4 touches everything that creates a `BookmarkStore`**, including both test classes that build one, and it changes `connect()`, which task 3 will probably use. It's also a design change ([Refactors](info:refactors)): decide the constructor's shape before delegating.
- **Task 3 depends on task 4's outcome** (how to get a connection) and touches `Main`, as task 4 does.
- **Tasks 1 and 2 are independent of each other** and of task 3. Task 2 touches the store, but only the validation in `add`, not the constructor.

A plan:

1. **First, alone:** task 4. You decide the shape (`BookmarkStore(Supplier<Connection>)`, with `Main` passing `() -> DriverManager.getConnection(...)`), then delegate the mechanical change. Review, merge.
2. **Then in parallel:** tasks 1, 2 and 3, each in its own worktree with its own test database and port, all starting from the updated `main`. Task 3's brief says to use the store's supplier and not to add a second way to connect.
3. **Merge order:** 2, then 1, then 3, smallest first, running `./test.sh` after each.

Why not run everything in parallel? Task 4 would conflict with every other task in constructors and tests, and task 3 would have to guess how connections work. Doing it first costs maybe an hour of wall-clock time and saves three painful merges.

Other reasonable plans exist. Running task 1 in parallel with task 4 from the start is also fine, because they don't overlap. The point is that the decision comes from the map, not from the order the tasks were written in.
