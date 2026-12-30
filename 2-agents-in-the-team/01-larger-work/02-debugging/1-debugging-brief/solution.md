One good brief:

```text
Bug report: since last week's release, POST /bookmarks sometimes returns 500
when the title contains an emoji. Example from the user: "Weekend plans 🎉".

Step 1 only: reproduce it. Don't change any code in src/ or test/.

- Write the smallest reproduction you can: first try curl against a local
  server, then, if it reproduces, a main-method program or a Check-based test
  that calls the code directly.
- Show me the exact command and its output, including the stack trace from
  the server log.
- If it doesn't reproduce, tell me what you tried and what other inputs might
  matter (title length, position of the emoji, which emoji).

Done when: I have a command I can run that fails, or a clear list of what
didn't reproduce it.
```

Why it's good:

- **It's one step.** Reproduction only, so you can check the result before the agent builds a theory on it.
- **It forbids the fix explicitly.** Without that line, many agents "helpfully" change code as soon as they see something suspicious.
- **It asks for evidence**: the command, the output and the stack trace, not a summary.
- **It handles failure.** "Sometimes" suggests the bug depends on the input. Asking what didn't reproduce it is as useful as a reproduction, because it narrows the space.
- **It mentions "since last week's release".** That points at `git bisect` as the next step once a reproduction exists.

A detail worth knowing when the reproduction comes back: Java's `String.length()` counts UTF-16 code units, so an emoji such as 🎉 counts as two characters toward the 300-character title limit. That causes a 400 near the limit, not a 500. If the reproduction shows a 500, the stack trace will point somewhere else, such as the JSON parser or the database, which is exactly why you ask for it.
