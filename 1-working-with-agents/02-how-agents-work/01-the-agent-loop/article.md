# The agent loop

In [Setup](info:setup) you asked an agent to explain the bookmarks repo, and it opened four or five files before it answered. Nobody told it which files. It decided, one step at a time, what to look at next.

That behavior has a simple mechanism, and it's the same in every coding agent: **a language model, a set of tools, and a loop.** Once you can picture the loop, most of what agents do, good and bad, stops being mysterious.

## A model can only write text

A language model takes text in and produces text out. On its own it can't open `Urls.java`, and it can't run `./test.sh`. Everything it "knows" about your project is the text it has been given in this conversation.

So a coding agent is two parts:

- **The model**, which reads the conversation and writes the next message.
- **The harness**, an ordinary program on your machine (or a server) that talks to the model and carries out actions for it.

The harness offers the model a short list of **tools**, each described in plain text: what it does and what arguments it takes. The model can answer in plain text, or it can answer with a **tool call**: a small structured request like "run the tool `read_file` with `path = src/bookmarks/Urls.java`". The harness runs it and sends the result back.

## The tools

Coding agents differ in details, but they all have tools in these groups:

| Tool group | Examples | What it gives the model |
|---|---|---|
| Read | read a file, list a folder | The text of your code |
| Search | find files by name, search contents for a word | A way to find code without reading everything |
| Edit | replace this text with that text, write a new file | Changes to your code |
| Run | run a shell command | Builds, tests, `git`, anything your terminal can do |

Some agents add more: fetching a web page, searching the web, or tools your team adds. The "run" tool is the powerful one. With a shell, the agent can do almost anything you can do at a terminal, which is why [Safety](info:permissions-sandboxes) is a whole chapter.

## The loop

Here's the loop in full:

![The agent loop: the task goes into the context; the model reads the context and either answers or calls a tool; the tool's result is appended to the context; repeat.](the-agent-loop-cycle.svg)

1. Your task goes into the conversation, the **context**.
2. The model reads the whole context and decides the next step.
3. If it answers with a tool call, the harness checks whether it's allowed (and asks you, if it's configured to), then runs it.
4. The result, such as a file's text, a search hit list, or a command's output, is appended to the context.
5. Back to step 2. The loop ends when the model replies without a tool call: that's its final answer.

That's all. There's no separate planning engine or memory module in the basic design. "Planning" is the model writing a plan as text before its tool calls. "Remembering" is the earlier tool results still being in the context.

## One task, step by step

Here's the loop on a real task in the bookmarks repo. The task:

```text
Add a check to UrlsTest that a non-default port is kept for http too, e.g.
http://example.com:8080/. Run the tests.
```

A typical session, written as the steps the harness ran (yours will differ):

```text
1  search   "port" in test/          → UrlsTest.java: 3 matches
2  read     test/bookmarks/UrlsTest.java
3  edit     test/bookmarks/UrlsTest.java
            + Check.equal("http://example.com:8080/", normalize("http://example.com:8080/"),
            +         "non-default http port kept");
4  run      ./test.sh                 → UrlsTest: 15 passed, 0 failed ...
                                        All tests passed.
5  answer   "Added a check for http with port 8080. All tests pass."
```

Read each step as a decision the model made after seeing everything before it:

- **Step 1** is a search, not a read of every file. The model guessed where port tests would be.
- **Step 2** reads the file, because it can't edit text it hasn't seen.
- **Step 3** edits by giving the exact text to insert near the existing port checks.
- **Step 4** runs the tests. This is the most important step. The output is new information the model didn't have: it **observes** whether its change worked.
- **Step 5** has no tool call, so the loop ends.

If step 4 had printed a failure, the output would have gone into the context, and the model's next step would have been another read or edit to fix it. Agents fix many of their own mistakes this way, *when they have a way to see them*.

## Feedback is everything

The quality of an agent's work depends heavily on the feedback the loop can get. Compare two repos:

- **With `./test.sh`**, the agent can make a change, run the tests, see the failure, and try again. Its "done" is backed by something.
- **Without tests**, the agent edits the code and then... can only reread it. Its "done" is a guess that the code looks right.

The same goes for a compiler, a type checker, or a linter ([Types, linters and formatters](info:types-and-linters)): each is a fast, honest signal the loop can use. That's why a repo with one quick command that builds and tests everything is worth more with an agent than without. It's also why you'll tell the agent what that command is in a [context file](info:context-files).

```warn header="Feedback can be gamed"
A test run tells the agent whether the tests pass, not whether the code is right. An agent that can't make a test pass can sometimes make it pass by changing the test. [Why agents go wrong](info:why-agents-go-wrong) shows this happening.
```

## Who decides what

It helps to be precise about who is in charge of each part:

| Decision | Made by |
|---|---|
| What to do next, which file, which command | The model |
| Whether a tool call is allowed to run | The harness, using its permission settings |
| Whether to approve a call the harness asks about | You |
| When the task is "done" | The model, unless a limit or you stop it first |

The model never runs anything itself. Every action goes through the harness, which is why permission settings work: they're enforced by ordinary code, not by asking the model nicely. [Permissions, approvals and sandboxes](info:permissions-sandboxes) builds on this.

## When the loop stops

A loop ends in one of three ways:

1. **The model answers without a tool call.** It thinks the task is done, or it's stuck and asking you something.
2. **A limit is hit.** Harnesses can cap the number of steps, the time, or the money spent.
3. **You interrupt.** Every agent lets you stop it mid-loop. Do it as soon as it heads somewhere you didn't want; every extra step is more to review.

Notice that case 1 is the model's own judgment. "Done" means "the model decided to stop", not "the task is correct".

## The context grows

Every tool result is appended to the context, and the model rereads the whole context at every step. Reading `BookmarkStore.java` adds its 117 lines; a failing build can add hundreds of lines of errors. A long session gets slower, costs more, and eventually runs into the context's size limit. [What the agent sees](info:what-it-sees) is about what happens then.

```smart header="Build one yourself"
Writing a minimal agent loop is a good way to make this concrete: a few dozen lines that send messages to a model API, run the tool calls it returns, and loop. [The agent loop](https://balaji1202.github.io/aiengineering.info/agent-loop.html) on aiengineering.info builds one step by step. It's optional; nothing here depends on it.
```

```smart header="Today's tools"
Claude Code, Codex CLI, Gemini CLI, Aider, and the agents in Cursor and GitHub Copilot all follow this loop. They differ in their tool sets (some edit by search-and-replace, some by whole-file rewrites or patches), in how they show tool calls to you, and in their default permissions. Most show each tool call as it happens, which is the easiest way to watch the loop at work.
```

## Summary

- A coding agent is a **model**, a **harness** that runs tools for it, and a **loop**.
- The tools come in four groups: read, search, edit, and run commands.
- Each step: the model reads the whole context, then answers or calls a tool; the harness runs the tool and appends the result.
- Feedback from tests, compilers, and linters is what lets the agent catch its own mistakes. Without it, "done" is a guess.
- The model chooses; the harness enforces permissions; you approve and can interrupt.
- "Done" means the model decided to stop, not that the work is right.
