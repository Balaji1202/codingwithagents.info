# codingwithagents.info

A free, open-source tutorial on **AI coding agents as engineering collaborators**: how they work, how to learn with them without losing your own skill, how to give them work, how to check what they did, and how to keep your machine, your repository, and your codebase safe.

It starts from zero on agents. You need to be able to program; the practice repository uses basic Java and SQL, and every line of it is shown. Part 2 assumes you can build and test a small service.

Every example uses that one practice repository: a small **bookmarks API** in Java 25 with the JDK's HTTP server, JDBC, and PostgreSQL 18, which you create in the setup article and change in almost every task.

A distinction runs through the tutorial: using an agent while you're **learning** a topic is different from using it to **deliver** work in a topic you already know, and each has trade-offs. The tutorial shows both and leaves the choice to you. Agents are fallible collaborators, and the tutorial is honest about it: it makes no productivity claims, and it shows the ways agents go wrong as real diffs.

It's organized in four parts:

1. **Working with agents**: how coding agents work, learning with them, giving them work, checking their work, and safety.
2. **Agents in a team**: refactors, debugging, migrations and legacy code; parallel agents and worktrees; agents in CI and code review; team conventions, honest measurement, and ownership.
3. **Project**: one feature, tags and full-text search for the bookmarks API, built with an agent from plan to pull request.
4. **Reference**: a glossary, brief and context-file templates, and further reading.

Every article is short, builds on the previous ones, and ends with a summary. Most end with tasks, things you do with the practice repository and an agent, each with an example solution.

The tutorial teaches ideas that outlast any one product. Current tools (Claude Code, Codex CLI, Cursor, GitHub Copilot, Aider, and others) appear only in clearly marked "Today's tools" notes, so the articles stay correct when the tools change.

It has sibling tutorials by the same author, each standing on its own: [java.info](https://balaji1202.github.io/java.info/), [systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/), [aiengineering.info](https://balaji1202.github.io/aiengineering.info/) (which teaches how to *build* agents), and [career.info](https://balaji1202.github.io/career.info/). Articles link to them as optional "go deeper" reading; you never need them to follow this one. The structure is modeled on [javascript.info](https://javascript.info) ([source](https://github.com/javascript-tutorial/en.javascript.info)).

## What you need

- Java 25 or later.
- Docker, for PostgreSQL.
- A coding agent of your choice. Any agent that can read files, edit them, and run commands in your terminal or editor works.

## Repository layout

```
1-working-with-agents/          Part 1
  index.md                      part title and introduction
  04-giving-work/               a section
    index.md                    section title
    01-task-briefs/             an article; its slug is "task-briefs"
      article.md                the article
      1-brief-a-limit/          a task
        task.md
        solution.md
2-agents-in-the-team/           Part 2
3-project/                      Part 3
4-reference/                    Part 4
tools/                          site builder
```

The numbers in folder names set the order. The part after the number is the article's **slug**, used in links: `[Writing a task brief](info:task-briefs)`.

## Previewing locally

You need Python 3.10+.

```bash
pip install -r tools/requirements.txt
python3 tools/build.py
python3 -m http.server -d build
```

Then open http://localhost:8000. The build fails if two articles share a slug or an `info:` link points to an article that doesn't exist.

## Publishing

The site is built and deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`. Pull requests run the same build as a check.

## Contributing

Fixes, better examples, and new tasks are very welcome, especially "this tool no longer works this way" reports. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first: it explains the file format, the writing style, and the tool-neutral rule.

## License

See [LICENSE.md](LICENSE.md).
