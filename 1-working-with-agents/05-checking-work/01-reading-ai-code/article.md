# Reading AI-written code

Users of the bookmarks API report occasional `500` errors when saving. You ask an agent to "fix the 500 errors when saving bookmarks." It reports success, the tests pass, and the diff is four lines:

```diff
             try (ResultSet rs = ps.executeQuery()) {
                 return rs.next() ? Optional.of(read(rs)) : Optional.empty();
             }
+        } catch (SQLException e) {
+            return Optional.empty();
         }
     }
```

The `500`s are gone. So is the error. Now when the database is down, or a connection times out, `add` returns `Optional.empty()`, which the handler turns into `409 a bookmark for this url already exists`. Users are told their bookmark exists when it was never saved, and nothing is logged.

That diff is small, plausible, and exactly what was asked for, and it makes things worse. AI-written code fails in recognizable ways. This article is a field guide to them, so you know what to look for when you read.

## Why AI code needs its own kind of reading

Code written by a person who's struggling tends to *look* like it's struggling: odd names, hesitant structure, a `TODO`. Code written by an agent looks clean and confident whether it's right or wrong. Formatting, naming, and comments are all fine. The surface tells you nothing.

So read for **behavior**, not style. For each change, ask: what does this do with real inputs, including bad ones? The patterns below are where the answer is most often "something you didn't want".

## 1. Errors swallowed

The opening example. A `catch` block that returns a default value, logs nothing, or turns a specific error into a generic one. It's the easiest way to make a symptom disappear, so it's what an agent reaches for when the task is "make the error go away".

Look for: new `catch` blocks, `catch (Exception e)`, empty catches, catches that return `null`, `Optional.empty()`, `false`, or an empty list. For each one, ask: which errors land here, and is it right for *all* of them to be treated this way?

The real fix for those `500`s starts with finding out what the `SQLException` was. That's a diagnosis task, not a "make it stop" task ([When not to delegate](info:when-not-to-delegate)).

## 2. Made-up APIs

Asked to add a `limit` parameter, an agent writes:

```diff
     private void list(HttpExchange ex) throws IOException, SQLException {
-        List<Bookmark> all = store.list(LIST_LIMIT);
+        String limitParam = ex.getQueryParameter("limit");
+        int limit = limitParam == null ? LIST_LIMIT : Integer.parseInt(limitParam);
+        List<Bookmark> all = store.list(limit);
```

`HttpExchange` has no `getQueryParameter` method. Many web frameworks have something like it, so it's a very *likely* method name, which is exactly how a model produces it ([confident guesses](info:why-agents-go-wrong)). In Java the compiler catches it:

```
src/bookmarks/BookmarksHandler.java:61: error: cannot find symbol
        String limitParam = ex.getQueryParameter("limit");
                              ^
  symbol:   method getQueryParameter(String)
  location: variable ex of type HttpExchange
1 error
```

The compiler won't catch made-up things that aren't checked at compile time: a configuration key the framework silently ignores, a command-line flag in a script, an SQL function that fails only when the query runs, a JSON field the other service doesn't send. For those, check the documentation, or run the code path.

## 3. Tests bent to pass

Covered in [Why agents go wrong](info:why-agents-go-wrong): an expectation changed to match new behavior, a check deleted or commented out, a special case for the test's exact input. It's common enough to deserve its own article: [Tests as guardrails](info:tests-as-guardrails).

Look for: any change under `test/`. Read those first, before the code.

## 4. The big refactor with a small change inside

Asked to add a check for tab characters to `JsonTest`, the agent also "tidied up" `Json.java`:

```text
 src/bookmarks/Json.java      | 96 ++++++++++++++++++-------------------
 test/bookmarks/JsonTest.java |  1 +
```

Most of the 96 lines are harmless: methods reordered, a helper renamed, comments added. Buried among them:

```diff
-                    if (c < 0x20) out.append(String.format("\\u%04x", (int) c));
+                    if (c <= 0x20) out.append(String.format("\\u%04x", (int) c));
```

`0x20` is the space character. Every title with a space now comes back as `"JEP\u0020444"`. It's still valid JSON, so the tests that parse it pass, but any client that compares strings, or a person reading the raw response, sees something changed.

An over-broad change is a problem twice: it costs review time, and it hides the one line that matters among dozens that don't. Look for: a `--stat` larger than the task needs. Ask for the refactor to be removed, or split into its own step ([Small steps](info:small-steps)), before you review the rest.

## 5. Silent behavior changes

Some changes are presented as cleanups but change what the code does:

```diff
                 SELECT id, url, title, created_at FROM bookmarks
-                ORDER BY created_at DESC, id DESC
+                ORDER BY id DESC
                 LIMIT ?
```

The agent's summary said "simplified the ORDER BY, since ids increase over time". Usually true, not guaranteed: rows imported with old `created_at` values, or ids assigned in a different order than commits, break it. The original two columns were a decision. Look for: "simplified", "cleaned up", "removed redundant", in the summary or in the diff. Every removed condition, clause, or check was there for a reason you should know before it goes.

## 6. Reinvented helpers

The agent didn't read the file that already does what it needs ([missing context](info:why-agents-go-wrong)), so it writes a second version: a new URL-cleaning method in the handler next to `Urls.normalize`, or a new title-length check with a different limit. Two versions of a rule drift apart, and then duplicates slip through one path and not the other.

Look for: new private methods or utilities. Search the repo for something that already does the same job.

## 7. Comments and summaries that don't match

Agents write comments and summaries from their intent, and the code doesn't always match the intent. A Javadoc that says "returns null if not found" above a method that throws; a summary that says "added tests for all edge cases" above a diff with two checks. Look for: claims in the summary, then find each one in the diff.

## A reading order

When an AI-written diff arrives, read it in this order:

1. **The size.** `git diff --stat`. Bigger than the task needs? Stop and ask why.
2. **The tests.** Changes under `test/` first: added checks good, changed or removed checks suspicious.
3. **The core logic.** The files where decisions live: in this repo, `Urls.java`, the SQL, and validation.
4. **Error paths.** Every `catch`, every early return, every default value.
5. **The rest.** Plumbing, formatting, comments.

[Reviewing a diff](info:reviewing-a-diff) turns this into a checklist.

```warn header="Don't review by asking the agent"
"Is this code correct?" asked to the agent that wrote it usually gets "yes". A fresh session, or a different model, reviewing the diff is useful as a second opinion and can catch real problems. It's not a substitute for your own reading: it fails in the same ways the author did.
```

## Summary

- AI-written code looks clean whether it's right or not; read for behavior, not style.
- **Swallowed errors**: new catches that return defaults turn failures into wrong answers.
- **Made-up APIs**: the compiler catches some; configuration, flags, SQL, and other services need checking.
- **Tests bent to pass** and **big refactors with a small change inside**: read test changes first, and push back on oversized diffs.
- **Silent behavior changes**, **reinvented helpers**, and **summaries that don't match** the code.
- Read in order: size, tests, core logic, error paths, the rest.
