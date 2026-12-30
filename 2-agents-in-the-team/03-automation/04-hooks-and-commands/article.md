deep: true

---

# Hooks, custom commands and skills

This deep dive builds on [Project context files](info:context-files), [Types, linters and formatters](info:types-and-linters) and [Giving agents your own tools](info:custom-tools-mcp). It's optional; come back to it when you find yourself typing the same instructions into every session, or when a rule in your context file keeps being ignored.

The bookmarks repo's context file says "Don't read or print `.env`." It also says to run the build after changing Java code. Most of the time, the agent follows both. Sometimes it doesn't: a long session pushes the context file's rules out of focus, or the agent decides `cat .env` is the quickest way to check a variable. And every week you type the same review request: "check the diff against our checklist, list must-fix issues first."

A context file *asks*. Two other mechanisms make team practice repeatable:

- A **hook** is a command that runs automatically when the agent does something: before a tool call, after a file edit, when the agent finishes. It runs every time, whether or not the model remembers the rule.
- A **custom command** or **skill** is a saved, named instruction (a prompt, a procedure, maybe with scripts) that anyone on the team can invoke, so the good version of a request is written once.

The ideas are tool-independent: deterministic actions on agent events, and versioned, shareable procedures. The examples use Claude Code's formats, because a concrete file is easier to learn from; other tools have comparable features, noted at the end.

## Hooks: rules that don't depend on memory

An agent tool that supports hooks lets you attach a command to events in its loop ([The agent loop](info:the-agent-loop)). The most useful events are:

- **Before a tool call**, with the tool's name and input. The hook can allow it, or block it with a reason the agent sees.
- **After a tool call**, for example after a file was edited. The hook can run a check and report problems back to the agent.
- **When the agent stops**, to run a final check before it declares the task done.

The hook gets the event as JSON on its standard input and answers through its exit code and output. In Claude Code, exit code 0 means "carry on", and exit code 2 means "stop and tell the agent": for a before-tool-call hook, the call is blocked and the hook's stderr is shown to the agent as the reason; for an after-tool-call hook, the call already happened, but stderr is shown to the agent so it can react.

### A hook that guards a file

`.claude/hooks/protect-env.sh`:

```bash
#!/usr/bin/env bash
# PreToolUse hook: refuse tool calls that mention the .env file.
input=$(cat)
target=$(jq -r '.tool_input.file_path // .tool_input.command // ""' <<<"$input")

if [[ "$target" =~ (^|[^A-Za-z0-9_.])\.env($|[^A-Za-z0-9_.]) ]]; then
    echo "Blocked: .env holds local secrets. Variable names are in .env.example." >&2
    exit 2
fi
exit 0
```

It reads the file path (for read and edit tools) or the command (for the shell tool) and refuses anything that mentions `.env` as a whole word, while allowing `.env.example`. You can test a hook without any agent, by feeding it the JSON it would receive:

```bash
echo '{"tool_name":"Read","tool_input":{"file_path":"/Users/sam/bookmarks/.env"}}' | .claude/hooks/protect-env.sh; echo "exit $?"
echo '{"tool_name":"Read","tool_input":{"file_path":"/Users/sam/bookmarks/.env.example"}}' | .claude/hooks/protect-env.sh; echo "exit $?"
echo '{"tool_name":"Bash","tool_input":{"command":"source .env && ./test.sh"}}' | .claude/hooks/protect-env.sh; echo "exit $?"
```

```
Blocked: .env holds local secrets. Variable names are in .env.example.
exit 2
exit 0
Blocked: .env holds local secrets. Variable names are in .env.example.
exit 2
```

Now the agent gets a clear, immediate "no" with a pointer to the right file, every time, however long the session.

```warn header="A hook is a guardrail, not a security boundary"
This hook stops an agent that's trying to be helpful. It doesn't stop one that's been manipulated, or a creative command: `cat .en""v` reads the file and passes the check (try it: exit 0). Pattern-matching shell commands can't be made airtight. If a file must be unreadable, enforce it outside the agent: keep secrets out of the repo folder, use your tool's permission rules and sandbox ([Permissions, approvals and sandboxes](info:permissions-sandboxes), [Secrets](info:secrets)). Use hooks for consistency, and real controls for security.
```

### A hook that gives feedback

`.claude/hooks/compile-check.sh` compiles the project after any Java file is edited, and hands compiler errors straight back to the agent:

```bash
#!/usr/bin/env bash
# PostToolUse hook: after a .java file is edited, compile, and report errors back.
input=$(cat)
file=$(jq -r '.tool_input.file_path // ""' <<<"$input")
[[ "$file" == *.java ]] || exit 0

cd "$(jq -r '.cwd' <<<"$input")" || exit 0
if ! out=$(./build.sh 2>&1); then
    echo "Build failed after editing $file:" >&2
    echo "$out" | head -20 >&2
    exit 2
fi
exit 0
```

After an edit that drops a semicolon, the agent sees:

```
Build failed after editing /Users/sam/bookmarks/src/bookmarks/Urls.java:
src/bookmarks/Urls.java:68: error: ';' expected
        return kept.isEmpty() ? "" : "?" + kept
                                               ^
1 error
```

The agent fixes it in the next step, before building anything else on top. This is the fast feedback loop from [Types, linters and formatters](info:types-and-linters), made automatic. Keep such hooks **fast**: compile and format, maybe the fastest tests. A hook that runs the full test suite after every edit makes every step slow. Run the slow checks when the agent stops instead.

### Registering the hooks

In Claude Code, hooks are configured under a `"hooks"` key in a settings file. The project-level `.claude/settings.json` is checked into the repo, so the whole team gets them:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Read|Edit|Write|Bash",
        "hooks": [{ "type": "command", "command": ".claude/hooks/protect-env.sh" }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": ".claude/hooks/compile-check.sh" }]
      }
    ]
  }
}
```

The `matcher` selects which tools trigger the hook. Both scripts need `jq` installed; say so in the README.

### Good uses for hooks

- **Formatting after edits**, so diffs never contain formatting noise.
- **Fast checks after edits:** compile, type-check, lint the changed file.
- **Blocking known-bad actions:** edits to generated files, migrations that are already applied, lock files, or anything under a "do not touch" folder.
- **A final check when the agent stops:** run `./test.sh`, and if it fails, tell the agent it isn't done.
- **Logging:** record each tool call to a file, for your own review of how sessions go.

And some bad ones: hooks that silently change what the agent wrote (it gets confused when files differ from what it remembers), slow hooks on every event, and hooks that encode judgment calls better left to review.

## Custom commands and skills: the good prompt, written once

Hooks handle the mechanical. The other half of team practice is the *requests* you make: "review this diff against our checklist", "write a brief for this issue", "add characterization tests for this class". Each has a good version that someone on the team worked out, and many worse versions typed from memory.

A **custom command** saves a prompt under a name, so `/review` sends the good version. A **skill** is the bigger idea: a folder with instructions, and optionally scripts and reference files, that the agent can load when the task calls for it, or that you invoke by name. The point of both is the same: team knowledge about *how to ask* goes into the repo, versioned and reviewed, instead of living in people's heads.

A review skill for the bookmarks repo, `.claude/skills/review/SKILL.md`:

```markdown
---
name: review
description: Review the current uncommitted changes against the team's checklist. Use when the user asks for a review, or before committing a change you made.
---

Review the output of `git diff` (and `git diff --staged`) as a careful
reviewer who did not write the code.

1. Read docs/review-checklist.md and check every item.
2. Run ./test.sh and include the summary line of its output.
3. Report findings as a list, most important first. For each: file and line,
   severity (must-fix / should-fix / nit), and one sentence of reasoning.
4. List checklist items you couldn't judge from the diff under "Not checked".
5. Don't change any files.
```

The `description` tells the agent when the skill applies, so it can use it on its own initiative; you can also invoke it by name. The procedure inside is exactly the review request from [AI code review](info:review-bots), and when the team improves it ("also check that new endpoints return `{"error": ...}` on 4xx"), everyone gets the improvement in their next session.

Commands can take arguments. A brief-writing command, `.claude/commands/brief.md`, using the `$ARGUMENTS` placeholder for whatever you type after the command name:

```markdown
Write a task brief for: $ARGUMENTS

Use the template in docs/brief-template.md (goal, context, constraints,
done when). Read the files the task will touch before writing the context
section. Ask me about anything you'd otherwise have to guess.
Don't start the task itself.
```

Typing `/brief add a Location header to 201 responses` produces a draft brief to edit, rather than a session that starts coding from a one-line request ([Writing a task brief](info:task-briefs)).

```smart header="Keep the content portable"
The checklist and the brief template live in `docs/`, and the skill and command only point at them. If the team switches tools, or uses several, the valuable part (the checklist, the template) moves as-is, and only the thin wrappers need rewriting. The same goes for hook scripts: they're plain shell, reusable by any tool that can run a command on an event.
```

## Making it the team's practice

Hooks, commands and skills are code, and they deserve the same care:

- **Check them into the repo**, in the project-level location, and review changes to them in pull requests. A hook is a script that runs on every developer's machine.
- **Keep personal ones personal.** Most tools also have user-level settings for preferences that shouldn't be imposed on the team (a notification sound, a favorite model).
- **Document them** in the README: what runs automatically, what's available by name, and what each needs installed (`jq` here).
- **Start with the pain.** Add a hook when a rule in the context file has been broken more than once. Add a command when the same request has been typed by three people. Don't build a framework up front.
- **Review them like any automation.** A hook that runs a project script on every edit is executing code from the repo; a malicious pull request could change it. Treat changes under `.claude/` (or your tool's equivalent) as security-relevant in review ([Prompt injection through the repo](info:prompt-injection-repo)).

```smart header="Today's tools"
Claude Code supports hooks on many events (including `PreToolUse`, `PostToolUse`, `Stop` and `SessionStart`), configured in `.claude/settings.json`; custom commands as Markdown files in `.claude/commands/`; and skills as folders in `.claude/skills/` with a `SKILL.md`. Commands have been folded into skills, and the older command files keep working. Other tools have comparable pieces: Cursor has project rules and its own hooks and commands; GitHub Copilot supports repository instructions and reusable prompt files; Codex CLI reads `AGENTS.md` and supports skills, which replace its older custom prompts; Aider can load convention files and run a lint or test command after each change. Names and file locations differ and change; the two ideas (automatic actions on agent events, and named, versioned procedures) carry over.
```

## Summary

- A context file asks; a hook runs every time. Use hooks for rules that must not depend on the model remembering them.
- Hooks receive the event as JSON and answer with an exit code; a blocking exit returns a reason the agent can act on.
- Good hooks are fast and mechanical: formatting, compiling, blocking edits to known-bad places, a final test run when the agent stops.
- Hooks are guardrails, not security: a pattern check on commands can be bypassed. Use permissions and sandboxes for real limits.
- Custom commands and skills save the team's best requests as named, versioned procedures; keep the real content (checklists, templates) in plain files they point to.
- Check all of it into the repo, review it like code, and add each piece in response to real, repeated pain.
