The answers depend on the project. What makes a good `NOTES.md`:

- **Commands that you actually ran.** "Build: `./gradlew build` (takes about a minute; needs Java 21)" is better than a command copied from the agent's summary.
- **A trace with real names.** Function and file names, in order, with a sentence each about what changes along the way.
- **Something surprising.** Every codebase has one: a global setting, a retry hidden in a helper, an unusual error path. If your notes have nothing surprising, you probably read only the summary.
- **A checked gap.** For question 3, a good answer names the behavior, shows the code, and says how you confirmed no test covers it (for example, the agent searched the tests and you confirmed by breaking the code and seeing the tests still pass).

That last technique is worth remembering: deliberately breaking a line and running the tests is the most reliable way to find out whether something is tested.
