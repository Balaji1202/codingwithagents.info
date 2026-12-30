# What the agent sees

You start a session on the bookmarks repo with "Add a `limit` parameter to `GET /bookmarks`. Don't touch `Json.java`." It goes well. An hour later, after the limit, a fix to a test, and some back and forth about error messages, you ask for one more thing, and the diff includes a "small cleanup" of `Json.java`.

The agent didn't decide to ignore you. Most likely, by then it couldn't see your instruction clearly anymore, or at all. To work well with agents, you need a clear picture of what the model sees at each step, and what it doesn't.

## The context window

In [the agent loop](info:the-agent-loop), the model rereads the whole conversation at every step. That conversation is the **context**, and the most a model can take in at once is its **context window**. It's measured in **tokens**, chunks of text of a few characters each. As a rough rule, English prose averages about four characters per token; code often tokenizes less efficiently.

At any step, the context holds:

| Part | Where it comes from | Example |
|---|---|---|
| Harness instructions | The agent program | How to use tools, how to behave, safety rules |
| Tool descriptions | The agent program | "`read_file(path)`: returns the contents of a file" |
| Project context files | Files in your repo | `AGENTS.md`: commands, rules ([Context files](info:context-files)) |
| Your messages | You | The task, your corrections |
| Tool calls and results | The loop | Every file it read, every command output |
| The model's own messages | The model | Its plans, explanations, summaries |

That's the model's whole world. If something isn't in there, the model doesn't know it, however obvious it is to you.

```smart header="Go deeper"
[The context window](https://balaji1202.github.io/aiengineering.info/context-window.html) on aiengineering.info explains tokens and context limits from the API side, for readers who want to see how they work in code. You don't need it to follow this article.
```

## What it doesn't see

The gaps cause more trouble than the limit does. A coding agent doesn't see:

- **Files it hasn't read.** It knows a file exists only if it listed the folder or searched. It knows what's in it only after reading it.
- **The current version of a file it read earlier.** If you edit `Urls.java` in your editor after the agent read it, its copy in the context is stale until it reads the file again.
- **Anything running.** Not your server, not the database's contents, not the browser tab you're looking at. It sees them only through a command's output, such as `curl` or `psql`.
- **Your other conversations.** Each session starts empty. Yesterday's session, where you explained why ids skip after a `409`, is gone.
- **What nobody wrote down.** Why the title limit is 300 characters, that your team prefers small commits, that `bookmarks_test` gets wiped by the tests. Unless it's in a file the agent reads, or in your message, it doesn't exist.

The last point explains many "obvious" mistakes. The agent isn't careless; it's working from a smaller picture than yours. [Why agents go wrong](info:why-agents-go-wrong) starts there.

## How big is the bookmarks repo?

The whole bookmarks repo, every source file, test, and script, is about 25,000 characters. That's roughly 7,000 tokens, give or take. Current context windows are many times that, so the agent could read the entire repo and still have plenty of room.

Real codebases are different. A work repository may have thousands of files and millions of lines. The agent can never read all of it, so it searches and reads selectively, and what it chooses to read decides what it knows. Pointing it at the right files ("the routing is in `BookmarksHandler.java`") saves searching and makes it less likely to miss the code that matters.

## The window fills up

Even in a small repo, a long session fills the context. Every step adds to it:

```text
your task                                     ~100 tokens
read BookmarksHandler.java                  ~1,200
read BookmarkStore.java                     ~1,100
run ./test.sh (pass)                           ~50
run ./test.sh (fail, with a stack trace)      ~600
your correction, its explanation              ~400
read BookmarkStore.java again                ~1,100
...
```

(The numbers are rough estimates, for illustration.) Output is the usual culprit. A build with fifty compile errors, a long log file, or reading a big generated file can add thousands of tokens in one step. That's one reason the bookmarks tests print only failures and a one-line summary: short output keeps the context for things that matter.

A full context causes two problems:

- **Cost and speed.** The model rereads everything at every step, so each step gets slower and more expensive as the session grows.
- **Attention.** Long before the hard limit, models tend to use a long context less reliably. An instruction buried under 50,000 tokens of file contents and test output gets less weight than the same instruction in a short conversation.

## Compaction: how agents "forget"

When the context nears the limit, the agent can't just keep going. Most agents then **compact** the conversation: they ask the model to summarize the session so far, replace the old messages with that summary, and continue.

A summary is shorter than the original, which means something was left out. It typically keeps the task, the files changed, and the current state. It often drops:

- exact wording of your instructions ("don't touch `Json.java`" may become "user wants a limit parameter"),
- the reason behind a decision,
- an approach that was tried and failed, so the agent may try it again.

That's the opening story. After compaction, the instruction about `Json.java` may simply not be there anymore.

```warn header="Lasting instructions don't belong in the chat"
Anything that must hold for the whole session, or every session, goes in a file the agent reads at the start: the project's [context file](info:context-files), or a notes file for the current task. Context files are typically loaded fresh and kept intact, so they survive compaction. A chat message from an hour ago may not.
```

## Habits that follow

Knowing what the agent sees suggests a few habits:

1. **One task per session.** Start a fresh session for each separate task. A clean context is cheaper and sharper than a long one carrying old detours.
2. **Point, don't make it search.** Name the files and functions that matter.
3. **Keep outputs short.** Run the one test class that matters, filter logs, paste only the relevant twenty lines of an error.
4. **Write lasting things down.** Rules go in the context file. For a long task, ask the agent to keep a short progress note in a file, such as `NOTES.md`, so a fresh session can continue from it.
5. **Tell it when you change files.** "I edited `Urls.java`; reread it before you continue."
6. **Restate key constraints when they matter.** If you're about to ask for something near `Json.java`, say again that it stays untouched.

```smart header="Today's tools"
Most agents show how full the context is, and have commands to start a fresh conversation or to compact the current one on demand. Claude Code and Codex CLI, for example, both have a compact command and compact automatically near the limit. Context windows at the time of writing range from a couple of hundred thousand tokens to around a million, depending on the model. These numbers change; the habits above don't.
```

## Summary

- The **context** is everything the model sees at a step: harness instructions, tool descriptions, context files, your messages, and every tool result so far.
- The agent doesn't see files it hasn't read, changes since it read them, running systems, earlier sessions, or anything nobody wrote down.
- Long sessions fill the context, which costs more, runs slower, and makes the model less reliable.
- Near the limit, agents **compact**: they replace history with a summary, and details such as exact instructions can be lost.
- Keep sessions to one task, point at files, keep outputs short, and put lasting instructions in files.
