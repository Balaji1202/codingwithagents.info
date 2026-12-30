`.claude/hooks/protect-tests.sh`:

```bash
#!/usr/bin/env bash
# PreToolUse hook for Edit|Write: new test files are fine; changing existing ones needs a human.
input=$(cat)
file=$(jq -r '.tool_input.file_path // ""' <<<"$input")

if [[ "$file" == */test/* && -f "$file" ]]; then
    echo "Blocked: $file is an existing test. Don't change tests to make them pass." >&2
    echo "If you believe the test is wrong, stop and explain why; a human will decide." >&2
    exit 2
fi
exit 0
```

Testing it:

```bash
for f in test/bookmarks/UrlsTest.java test/bookmarks/NewThingTest.java src/bookmarks/Urls.java; do
    echo "{\"tool_name\":\"Edit\",\"tool_input\":{\"file_path\":\"$PWD/$f\"}}" | .claude/hooks/protect-tests.sh
    echo "exit $?"
done
```

```
Blocked: /Users/sam/bookmarks/test/bookmarks/UrlsTest.java is an existing test. Don't change tests to make them pass.
If you believe the test is wrong, stop and explain why; a human will decide.
exit 2
exit 0
exit 0
```

Register it in `.claude/settings.json` under `PreToolUse` with the matcher `Edit|Write`.

What it gets in the way of: plenty of legitimate test changes. Adding a case to an existing test class, renaming a method that tests call ([Refactors](info:refactors)), or updating test setup when the schema changes. In [Build it](info:build), adding a table means `BookmarkStoreTest`'s `TRUNCATE` must include it, which is a correct edit to an existing test.

Ways to handle it:

- **Keep the block and let the message do its job.** The agent stops and explains; you make the edit yourself or approve it. For a team that's been burned by bent tests, the interruption is the point.
- **Scope it to the risky moments.** Enable the hook only for sessions whose brief says "implementation only", for example by having the brief tell the agent that tests are fixed, and the hook enforce it.
- **Check after instead of blocking before.** A CI step that flags any pull request where tests changed in the same commit as the code they test, so a human looks closely at exactly those diffs. That doesn't interrupt anyone, and it catches the pattern no matter which tool made the change.

And as with any hook on tool inputs: it only sees edits made through the edit and write tools. `sed -i` in a shell command goes around it. It's a guardrail for an honest agent, not a guarantee.
