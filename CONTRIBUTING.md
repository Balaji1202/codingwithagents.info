# Contributing

Thanks for helping. Every improvement, however small, makes the tutorial better for the next reader.

## Ways to help

- **Fix mistakes**: typos, wrong output, outdated tool behavior. Coding agents change every few months, so "this no longer works this way" reports are especially valuable.
- **Improve explanations**: if something confused you, it will confuse others.
- **Add tasks**: exercises with solutions are the most valuable part of each article.
- **Write new articles**: open an issue first describing the topic and where it fits, so we can agree on scope.

## Workflow

1. Fork the repository and create a branch.
2. Make your change.
3. Run `python3 tools/build.py` and check your page in the preview (see the README). The build must pass.
4. Run any code you added or changed against the practice repository. Every example should compile, and should run and print what the article shows.
5. Open a pull request with a short description of what you changed and why. If an agent helped you write it, that's fine; you are still the author, and you're expected to have checked every line.

## File format

### Parts and sections

Each part (top-level folder) and each section has an `index.md` whose first line is its title:

```markdown
# Giving the agent work
```

A part's `index.md` may also have a short introduction paragraph after the title.

### Articles

An article is a folder named `NN-slug` containing `article.md`. The number sets the order within the section; the slug must be unique across the whole tutorial.

`article.md` starts with the title as a level-1 heading. Use `##` and `###` for headings inside the article.

A **deep dive** is an optional article that readers can skip. It starts with metadata and a `---` line:

```markdown
deep: true

---

# Choosing a model and effort
```

Its first paragraph says what it builds on and that it can be skipped. No other article may depend on a deep dive.

### Tasks

A task is a folder inside the article folder, named `N-task-name`, with two files.

`task.md` starts with metadata, a `---` line, then the task:

```markdown
importance: 5

---

# Brief the limit parameter

The bookmarks API returns the newest 50 bookmarks...
```

`importance` goes from 1 to 5 and says how much the task matters for understanding the article.

`solution.md` contains the solution, without a title. Many tasks here are open-ended (write a brief, review a diff, run a session): the solution shows one good answer and explains what makes it good.

### Links between articles

Link to another article by its slug, with the `info:` prefix:

```markdown
See [Learning vs. delivering](info:the-rule) and [its summary](info:the-rule#summary).
```

Don't link with file paths or `.html` names: `info:` links keep working when articles move.

The sibling tutorials are linked with full URLs, as optional "go deeper" reading: an article must make sense without following the link. Topics they teach in depth get a short recap here and a link, rather than a second full treatment: how to *build* an agent, prompt injection, least privilege and sandboxing are in [aiengineering.info](https://balaji1202.github.io/aiengineering.info/); Java, JDBC and testing are in [java.info](https://balaji1202.github.io/java.info/). Give a one- or two-sentence recap, link, and then add what's new for someone *working with* a coding agent.

```markdown
The loop itself is covered in [The agent loop](https://balaji1202.github.io/aiengineering.info/agent-loop.html).
```

### Code

Use fenced code blocks with a language: `java`, `sql`, `bash`, `json`, `diff`, `markdown`, `text`. Show output in a block without a language, or in a comment after the line.

Briefs, plans and agent transcripts are shown as `text` or `markdown` blocks. Changes are shown as `diff` blocks, so the reader practices reading diffs the way they'll review them.

When an example shows what an agent said or did, it's an example: agents don't answer the same way twice. Say so, and never present an invented transcript as a measured result.

### Callouts

For a side note or a warning, use a `smart` or `warn` block, with an optional header:

````markdown
```smart header="Today's tools"
Claude Code reads `CLAUDE.md`; Codex CLI, Cursor and others read `AGENTS.md`.
```

```warn
Never paste a production secret into an agent session.
```
````

### Diagrams

Diagrams are hand-written SVG files in the article folder, named `<slug>-<what>.svg` (unique across the site) and referenced by file name: `![The agent loop](the-agent-loop-cycle.svg)`. Use a `viewBox`, `font-family="system-ui, sans-serif"`, no background, `#888` for lines and text, and one accent color, `#a3266b`.

## The tool-neutral rule

This tutorial must still be right in five years, when today's agents have been renamed, merged, or replaced.

- **Teach the lasting idea first.** "An agent is a model in a loop with tools" is lasting. "Press Shift+Tab to enter plan mode" is not.
- **Put current tools in a "Today's tools" callout** (`smart header="Today's tools"`) or a short "Today's tools" section at the end of the article, never in the core explanation.
- **Name more than one tool** where it's fair: Claude Code, Codex CLI, Cursor, GitHub Copilot, Aider, Gemini CLI, and others. Never write as if one product is the only way.
- **Don't state flags, menu paths, settings keys, or prices** unless you checked them against the tool's current documentation, and say when you checked. Describing them in general terms ("most agents have a setting that lists commands they may run without asking") ages much better.

## Writing style

The tutorial starts from zero on coding agents and stands on its own. The reader can program; the practice repository uses basic Java and SQL. They may never have reviewed someone else's pull request. Part 2 assumes they can build and test a small service.

- **No appeals to assumed background.** Don't write "as a frontend developer" or "like a component's state". Either an earlier article covers an idea (link it), or the article explains it from basic understanding. Openings use a concrete, self-contained situation, usually the bookmarks repo.
- **One idea at a time.** Introduce a concept, show a small example, then explain it. Don't use a concept before the article that introduces it; if you must, link forward to it.
- **Short sentences, plain words.** Prefer "use" to "utilize".
- **Examples over prose.** A brief and the diff it produced beat a paragraph about briefs. Use the bookmarks repository, not `foo` and `bar`.
- **Weak version, strong version.** Show both, and say what changed.
- **Explain why, not only how.** Say what problem a practice solves and what it costs.
- **Point out traps.** Common mistakes deserve a `warn` callout.
- **Honest about agents.** No productivity percentages, no "studies show". Agents are fallible collaborators: show what they get wrong as concretely as what they get right.
- **End with a summary.** A `## Summary` section with a few bullet points closes each article.
- **Neutral and timeless.** Avoid "recently", "new" and "currently" unless tied to a date or version. Pin versions of tools and images (`postgres:18`).
- **American English spelling**, sentence-case headings, and the Oxford comma.

## Code style for examples

- Java 25 or later, in the bookmarks practice repository: the JDK's `com.sun.net.httpserver`, plain JDBC, PostgreSQL 18 in Docker. No frameworks; add a library only when the article is about it.
- 4-space indentation. Read passwords and keys from the environment, never from source code.
- Keep examples as short as possible but complete enough to compile. When an example is a fragment, the surrounding code should be obvious.

## Code of conduct

Be kind and assume good intent. Review comments are about the text, not the person. Newcomers are especially welcome as contributors: if something about working with agents was hard for you to learn, your perspective is exactly what an article needs.
