# Writing a task brief

Here's a task given to an agent in the bookmarks repo:

```text
Add a limit to the list endpoint.
```

It's a reasonable request, and the agent will do *something* reasonable. Here's what one session produced:

```diff
     private void list(HttpExchange ex) throws IOException, SQLException {
-        List<Bookmark> all = store.list(LIST_LIMIT);
+        String query = ex.getRequestURI().getQuery();
+        int limit = LIST_LIMIT;
+        if (query != null && query.startsWith("limit=")) {
+            limit = Integer.parseInt(query.substring(6));
+        }
+        List<Bookmark> all = store.list(limit);
```

It compiles, the tests pass, and `?limit=2` works. It also returns `500` for `?limit=-1`, ignores `?q=x&limit=1`, accepts `?limit=1000000`, and has no test. The agent didn't know any of that mattered, because nobody said so.

A **task brief** is the message that starts the work. It's the cheapest point to prevent mistakes: a sentence in the brief costs seconds; the same fix after review costs a whole loop. This article shows what goes in one.

## The four parts

A good brief answers four questions:

1. **Goal**: what should be true when it's done, and why.
2. **Context**: what the agent needs to know that it can't easily find, and where to look.
3. **Constraints**: what it must not do, and the decisions you've already made.
4. **Done when**: how you, and the agent, will check it's finished.

Here's the same task as a brief:

```text
Goal: let API clients ask for fewer bookmarks: GET /bookmarks?limit=10.
Clients on slow connections want smaller pages.

Context:
- Routing and status codes are in BookmarksHandler.java; list() calls
  store.list(LIST_LIMIT). BookmarkStore.list already takes a limit.
- Invalid input should throw IllegalArgumentException; handle() turns that
  into a 400.

Constraints:
- limit is optional. Default 50. Allowed: 1 to 100. Anything else, including
  non-numbers and an empty value, is a 400 with a clear message.
- The query string may have other parameters, in any order.
- Change only BookmarksHandler.java, plus tests and test.sh. No new
  dependencies.

Done when:
- A new test class covers: no query, other parameters only, a valid limit,
  limit among other parameters, 0, 101, negative, not a number, empty.
- ./test.sh passes, and you've shown me the full diff.
```

And the result:

```diff
     private void list(HttpExchange ex) throws IOException, SQLException {
-        List<Bookmark> all = store.list(LIST_LIMIT);
+        List<Bookmark> all = store.list(parseLimit(ex.getRequestURI().getRawQuery()));
@@ -106,6 +107,30 @@ final class BookmarksHandler implements HttpHandler {
+    /** Reads ?limit=N; returns the default when absent. */
+    static int parseLimit(String rawQuery) {
+        if (rawQuery == null) {
+            return LIST_LIMIT;
+        }
+        for (String param : rawQuery.split("&")) {
+            String[] pair = param.split("=", 2);
+            if (!pair[0].equals("limit")) {
+                continue;
+            }
+            int limit;
+            try {
+                limit = Integer.parseInt(pair.length == 2 ? pair[1] : "");
+            } catch (NumberFormatException e) {
+                throw new IllegalArgumentException("limit must be a whole number");
+            }
+            if (limit < 1 || limit > MAX_LIMIT) {
+                throw new IllegalArgumentException("limit must be between 1 and " + MAX_LIMIT);
+            }
+            return limit;
+        }
+        return LIST_LIMIT;
+    }
```

plus a `MAX_LIMIT = 100` constant, a `LimitTest` class with nine checks, and one line in `test.sh`. (One session's output; yours will differ in the details.) Every problem with the first version was prevented by a line in the brief. Let's go through the parts.

## Goal: the what and the why

The goal says what should be true afterwards, not how to get there. Add the reason in a few words. "Clients on slow connections want smaller pages" helps the agent make sensible small decisions you didn't spell out, such as keeping the default unchanged so existing clients aren't affected.

Weak goals describe activity: "work on the list endpoint", "improve validation". The agent can't tell when it's done, so it keeps going.

## Context: save it the search

The agent can find most things by searching, but every search costs steps and context, and it may find the wrong thing ([What the agent sees](info:what-it-sees)). Point at the files that matter, and give the facts that aren't obvious from the code: "invalid input throws `IllegalArgumentException`, which becomes a 400" saves it from inventing a new error-handling path.

Don't paste whole files into the brief. The agent can read them. Give directions, not the territory.

## Constraints: the decisions you've made

Constraints are where most of the value is, because they're what the agent can't guess:

- **Decisions.** "1 to 100", "empty value is a 400". These are product decisions ([When not to delegate](info:when-not-to-delegate)); make them yourself and write them down.
- **Scope.** "Change only `BookmarksHandler.java`, plus tests." This one sentence prevents most [drift](info:why-agents-go-wrong).
- **Rules.** "No new dependencies." Rules that apply to every task belong in the [context file](info:context-files) instead, so you don't repeat them.

If you don't know a decision yet, say so: "I haven't decided the maximum. Ask me before choosing one." That's better than a silent guess.

## Done when: a check, not a feeling

"Done when" turns "I think it's finished" into something the loop can verify. The best checks are commands with output ([The agent loop](info:the-agent-loop)): `./test.sh` passes, `curl` returns `400` for `?limit=0`. Listing the test cases you expect is even better: it's a specification the agent can't quietly skip.

Always include "show me the diff". You'll read it anyway; asking for it means the agent ends by summarizing what it changed, which you can check against the diff.

## Let it ask

For bigger or vaguer tasks, end the brief with:

```text
Before you start, ask me about anything unclear or any decision I haven't made.
```

Agents tend to proceed on assumptions rather than ask. Inviting questions changes that, and the questions themselves often show you a decision you'd missed.

## How long should a brief be?

As long as the task needs, and no longer. A rename needs one line. The brief above, for a small feature with real decisions in it, is about 20 lines and took a few minutes to write. A change across several files deserves a [plan](info:plan-then-execute) first.

```warn header="A long brief isn't a good brief"
Pasting a whole design document, every file, and every rule you can think of buries the important lines. The agent gives them less weight, and so do you when you review. Keep only what changes what the agent will do.
```

```smart header="Templates"
You'll write many briefs. A template with the four headings saves time and reminds you of the constraints part. [Brief and context-file templates](info:brief-templates) has a few to copy.
```

## Summary

- A **brief** has four parts: goal (and why), context (where to look), constraints (decisions, scope, rules), and done when (a check).
- Constraints carry the most value: decisions you've made, "change only X", and rules.
- "Done when" should be a command or a list of test cases, plus "show me the diff".
- For vague tasks, invite questions before the agent starts.
- Keep briefs as short as the task allows; long isn't thorough.
