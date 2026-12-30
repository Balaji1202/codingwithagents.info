# Reading an unfamiliar codebase

You're asked to fix a bug in a service you've never opened: "Saving a bookmark sometimes returns 500 instead of 400." The repo has dozens of folders. Where do you even start?

Reading code you didn't write is one of the most common jobs in software, and one of the most useful things to do with an agent. It can search the whole repo in seconds and tell you where things are. But a summary isn't understanding. This article shows how to use the agent as a guide while *you* build the map in your head.

We'll practice on the bookmarks repo. You created it in [Setup](info:setup), but if you copied it without reading every line, it's unfamiliar enough.

## Start with a map

Before any details, get the shape of the codebase. Ask for a tour, with references you can check:

```text
Give me a tour of this repository for someone who'll be fixing bugs in it.
Cover: how to build, test, and run it; the entry point; how a request flows
through the code; where data is stored; and where the tests are. For every
claim, give the file and line. Keep it under 30 lines. Don't change anything.
```

A typical tour (yours will differ):

```text
Build/test/run: ./build.sh, ./test.sh, ./run.sh (build.sh:17 compiles src/
  and test/ with javac).
Entry point: Main.main (Main.java:10) reads env vars, creates BookmarkStore,
  runs schema.sql, starts HttpServer on 127.0.0.1:8080.
Request flow: BookmarksHandler.handle (BookmarksHandler.java:28) routes by
  path and method; errors map to 400 (IllegalArgumentException) and 500
  (SQLException) at lines 50-55.
Data: one table, bookmarks (schema.sql). All SQL in BookmarkStore.java.
Duplicates: normalized_url is UNIQUE; add() uses ON CONFLICT DO NOTHING.
Tests: test/bookmarks/*Test.java, main-method style; BookmarkStoreTest needs
  the bookmarks_test database.
```

Now **open each file it mentions** and look at the lines it cited. This is the part that turns its map into yours. You'll also catch the cases where the map is wrong: a line number that's off, a method that doesn't do quite what it said.

## Follow one path end to end

A map tells you where things are; a trace tells you how they work. Pick one real operation and follow it:

```text
Trace exactly what happens for this request, function by function, until the
response is sent:

  POST /bookmarks  {"url": "ftp://example.com", "title": "x"}

For each step, give the file and line, and what the important variables
contain at that point.
```

Then follow along in your editor. When it says "`Urls.normalize` throws at `Urls.java:39`", go there and read the line. You'll find that `ftp` fails the scheme check, `IllegalArgumentException` travels up through `BookmarkStore.add`, and `BookmarksHandler` turns it into a `400` with the message `url must start with http:// or https://`.

Now the bug report makes sense as a question: which inputs would cause a `SQLException`, or an exception the handler doesn't catch at all, instead of an `IllegalArgumentException`? You have a place to start.

## Ask questions that need the whole codebase

The agent's advantage is that it can search everything quickly. Use it for questions that would take you a long time with your editor's search:

- "Where is it decided that a URL is a duplicate? List every place involved."
- "What calls `Urls.normalize`, directly or indirectly?"
- "Which status codes can `POST /bookmarks` return, and what causes each one?"
- "If I change the title limit from 300 to 500, what else has to change?"
- "Which behavior isn't covered by any test?"

The last one is especially valuable when you're about to change something: untested behavior is where you'll break things without noticing.

## Use the history

Code tells you *what*; history often tells you *why*. If the repo has a git history, the agent can read it:

```text
Look at git log and git blame for the ORDER BY clause in
BookmarkStore.list. When did "id DESC" get added, and does the commit
message say why?
```

In a real project, a commit message like "Fix flaky ordering test: tie-break on id" saves you from "simplifying" the clause and bringing the bug back.

## Check what it tells you

A tour is a summary, and summaries of code have a characteristic failure: the agent describes what code like this *usually* does, rather than what this code does. For example:

```text
GET /bookmarks returns all bookmarks, ordered by id.
```

Two errors in one sentence: it returns at most 50 (`LIST_LIMIT`), ordered by `created_at` and then `id`, newest first. If you'd built on the summary, you'd have written a client that silently loses bookmarks after the 50th.

The defense is the habit you've already started: every claim comes with a file and line, and you check the ones you'll rely on. When a claim and the code disagree, the code wins, and it's worth telling the agent, so the rest of the session doesn't build on the mistake.

```warn header="Summaries hide the interesting parts"
The details that cause bugs, an off-by-one, a missing case in a `switch`, a catch block that swallows an error, are exactly what a summary leaves out. Use summaries to decide *where* to read, then read.
```

## Write your own map

At the end, write down what you learned, in your own words: a short `NOTES.md` with the request flow, the important files, and anything surprising. Writing it is part of the learning, and you can ask the agent to check it against the code.

That file has a second use. A good notes file is most of a [context file](info:context-files): the next session, yours or the agent's, starts from it instead of from zero.

## Summary

- Ask for a tour first: build, entry point, request flow, data, tests, with file and line references.
- Open every file it cites. Its map only becomes yours when you've read the code.
- Trace one real request end to end, following along in your editor.
- Use the agent for whole-codebase questions: every caller, every status code, untested behavior. Use git history for the "why".
- Summaries describe what code usually does; check claims you'll rely on against the code.
- Write your own notes at the end; they double as a start on a context file.
