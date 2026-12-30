# AI code review

A pull request to the bookmarks repo adds `PATCH /bookmarks/{id}` so users can fix a title. Two minutes after it's opened, the review bot from [Agents in CI](info:agents-in-ci) has posted six comments. One finds a real bug. Two are reasonable suggestions. Three are noise. And the most important problem with the change isn't mentioned at all.

That's a typical result, and it's the whole subject of this article: an AI reviewer is a useful **first reader**, good at some kinds of problems and blind to others. Knowing which is which decides whether it saves your team time or trains everyone to ignore it.

## The pull request

Here's the core of the change:

```java
// BookmarkStore.java
public Optional<Bookmark> updateTitle(long id, String title) throws SQLException {
    String sql = "UPDATE bookmarks SET title = ? WHERE id = ? RETURNING id, url, title, created_at";
    try (Connection c = connect(); PreparedStatement ps = c.prepareStatement(sql)) {
        ps.setString(1, title.strip());
        ps.setLong(2, id);
        try (ResultSet rs = ps.executeQuery()) {
            return rs.next() ? Optional.of(read(rs)) : Optional.empty();
        }
    }
}
```

```java
// BookmarksHandler.java, in the /bookmarks/{id} branch
case "PATCH" -> patch(ex, id);
...
private void patch(HttpExchange ex, long id) throws IOException, SQLException {
    Map<String, Object> body = Json.parseObject(new String(ex.getRequestBody().readAllBytes(), UTF_8));
    String title = (String) body.get("title");
    Optional<Bookmark> updated = store.updateTitle(id, title);
    if (updated.isPresent()) send(ex, 200, updated.get().toJson());
    else send(ex, 404, error("not found"));
}
```

And a test that updates a title and reads it back.

## What the bot said

The bot's six comments, condensed, with a verdict on each:

```text
1. [must-fix] BookmarkStore.updateTitle: no validation. add() rejects blank
   titles and titles over MAX_TITLE_LENGTH (300); updateTitle accepts both.
   -> Real bug. A blank title can now be saved through PATCH.

2. [must-fix] BookmarksHandler.patch: (String) body.get("title") throws
   ClassCastException for {"title": 5}, and title.strip() throws
   NullPointerException if "title" is missing. Both become 500s.
   -> Real bug, and one people often miss.

3. [should-fix] patch reads the body with readAllBytes(); create() caps the
   body at MAX_BODY_BYTES. Use the same limit.
   -> Good catch: inconsistency with existing code.

4. [should-fix] Consider extracting the title validation into a shared method
   used by add() and updateTitle().
   -> Reasonable, and it would have prevented comment 1.

5. [nit] Consider using a DTO class for the request body.
   -> Noise. The repo deliberately has no DTO layer.

6. [should-fix] SQL injection risk in updateTitle.
   -> Wrong. The query uses PreparedStatement parameters.
```

Four useful comments out of six is a good result. Notice what *kind* of problems they are: missing validation compared with a similar method, unchecked casts, an inconsistency with code a few lines away. Local problems, visible in the diff and the files around it, of a type that appears in millions of code reviews.

## What it missed

Now the comments nobody wrote:

- **Is a title edit even the right feature?** The issue that prompted it said "I saved the wrong link and the title is ugly". Maybe users need to edit the URL, or delete and re-save is fine. The bot reviews the code it was given, not the decision to write it.
- **The JSON is inconsistent with the rest of the API.** The other endpoints return 409 for duplicates and 400 with `{"error": ...}` for invalid input; the new endpoint's error behavior depends on comments 1 and 2 being fixed in the same style. A reviewer who knows the API's conventions checks the whole contract, not each line.
- **Concurrency.** Two `PATCH` requests at once: last write wins. Probably fine for bookmarks, but it's a decision, and for a field like a balance it would be a bug.
- **What happens in production.** An `UPDATE` on a table with a generated search column (after [the project](info:the-feature) adds one) recomputes it. On this table it doesn't matter; on a large table with expensive generated columns or triggers, a reviewer with production knowledge would ask.

The pattern: the bot catches what's visible in the code; it misses what depends on **intent** (why this change), **conventions** that aren't written down, **context outside the diff** (other services, data sizes, traffic), and **trade-offs** that are really decisions.

## Why some comments are wrong

Comment 6 claims SQL injection in code that uses parameters correctly. False positives like this have common causes:

- **Pattern-matching.** "SQL string near user input" looks like injection often enough that a reviewer model flags it without checking how the input reaches the query.
- **No ability to run anything.** A bot that can't run the code can't check whether its suspicion is real.
- **Pressure to find something.** A reviewer asked to "find problems" tends to find some. A brief that explicitly allows "no findings" and asks for evidence reduces this.

False positives aren't harmless. Each one costs the author time, and a reviewer whose comments are wrong a third of the time teaches people to skim all of them, including the real bugs.

## Making a review bot useful

You can't make an AI reviewer see intent. You can make it more precise and less noisy.

**Give it your checklist.** A generic "review this code" gets generic comments. Point it at the team's review checklist ([Reviewing a diff](info:reviewing-a-diff)) and the context file, so it knows your conventions: "no DTO layer", "every endpoint returns `{"error": ...}` on 4xx".

**Ask for evidence and severity.** "For each finding, quote the line and explain the input that triggers it." Comment 6 would have had trouble producing that input.

**Cap the number of comments.** Ten good findings beat thirty mixed ones. Ask for the most important first, and fewer when there's less to say.

**Tell it what not to comment on.** Formatting (the formatter handles it), naming preferences, suggestions to add abstractions. Your linters and formatters are cheaper and deterministic for those ([Types, linters and formatters](info:types-and-linters)).

**Measure.** For a few weeks, have authors react to each bot comment with "useful" or "not useful" (an emoji is enough). Then look at the ratio by category. If "should-fix" comments are mostly noise, drop them from the brief. That's a simple, honest measurement; [Measuring productivity honestly](info:measuring-productivity) covers why you'd want more than one number.

```smart header="Today's tools"
GitHub Copilot code review, review features built into GitLab and other platforms, `anthropics/claude-code-action` and Claude Code's code review features, and dedicated review products such as CodeRabbit all fall into this category. They differ in how much repository context they read beyond the diff, whether they can run code, and how they're configured (often through a rules or instructions file in the repo). Evaluate them on your own past pull requests, ideally ones where you know a bug slipped through.
```

## The bot is a reviewer, not the review

With a useful bot in place, a quiet failure mode appears: humans review less. The bot left comments, the author fixed them, the human reviewer sees a clean conversation and approves. The bot's blind spots (intent, conventions, context, trade-offs) are now nobody's job.

So be explicit about the division of labor:

- **The bot reads first** and catches local, mechanical problems. The author fixes or answers each comment.
- **A human reviews second**, and focuses on what the bot can't see: is this the right change, does it fit how the system works, what happens in production, what would I do differently.
- **The human's approval is what counts.** A pull request with zero bot comments still gets a full human review.

```warn header="Agent writes, agent reviews"
When an agent wrote the code and an agent reviews it, the two share blind spots: the same habits, the same gaps in knowledge, sometimes the same model. A clean agent review of agent-written code is weaker evidence than it looks. That's when the human review matters most, and it's a good reason to use a different brief, a different tool, or at least a fresh context for the reviewer ([Subagents](info:subagents)).
```

## Summary

- An AI reviewer is a useful first reader: good at local problems visible in the diff (missing validation, unchecked input, inconsistencies with nearby code).
- It misses intent, unwritten conventions, context outside the diff and trade-offs that are decisions.
- It produces false positives from pattern-matching; noisy comments train people to ignore real ones.
- Make it useful with your checklist, evidence per finding, severity, a cap on comments, exclusions, and a measured usefulness ratio.
- Keep the human review, focused on what the bot can't see; the human approval is the one that counts.
