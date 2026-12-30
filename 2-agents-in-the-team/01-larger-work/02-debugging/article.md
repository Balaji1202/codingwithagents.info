# Debugging

A user of the bookmarks API writes in: "I saved a YouTube video from a newsletter link, then tried to save a second video from the same newsletter, and got *a bookmark for this url already exists*. They're different videos."

The tempting move is to paste that message into an agent and say "fix it". Sometimes that works. Often it produces a confident change that makes the symptom go away for this one URL and leaves the cause in place, or a fix for a bug that isn't the one the user hit. Debugging with an agent works much better when you keep the classic order of debugging and give the agent a job at each step:

1. **Reproduce** the bug, reliably, with something you can run.
2. **Hypothesize**: list the possible causes, and how to test each.
3. **Narrow down** with experiments, logs, or `git bisect`.
4. **Fix** the cause, and keep the reproduction as a test.

## Reproduce first

Nothing else is worth doing until you can make the bug happen on demand. A reproduction turns a story ("it says already exists") into a fact you can check after every change.

Start the API ([Setup](info:setup)) and try the user's two links:

```bash
curl -s -i -X POST localhost:8080/bookmarks \
  -d '{"url":"https://www.youtube.com/watch?v=aqz-KE-bpKQ&utm_source=newsletter","title":"Big Buck Bunny"}'
curl -s -i -X POST localhost:8080/bookmarks \
  -d '{"url":"https://www.youtube.com/watch?v=dQw4w9WgXcQ&utm_source=newsletter","title":"Another video"}'
```

```
HTTP/1.1 201 Created
{"id":1,"url":"https://www.youtube.com/watch?v=aqz-KE-bpKQ&utm_source=newsletter","title":"Big Buck Bunny",...}

HTTP/1.1 409 Conflict
{"error":"a bookmark for this url already exists"}
```

Reproduced. Now make it smaller. A 409 means the two URLs normalized to the same string, so the HTTP server and the database probably don't matter. A tiny program that calls `Urls.normalize` directly is a faster, sharper reproduction. Save it outside the repo as `Repro.java`:

```java
import bookmarks.Urls;

void main() {
    String a = Urls.normalize("https://www.youtube.com/watch?v=aqz-KE-bpKQ&utm_source=newsletter");
    String b = Urls.normalize("https://www.youtube.com/watch?v=dQw4w9WgXcQ&utm_source=newsletter");
    IO.println(a);
    IO.println(b);
    if (a.equals(b)) System.exit(1);   // bug present
}
```

```bash
./build.sh && java -cp out ../Repro.java
```

```
https://www.youtube.com/watch
https://www.youtube.com/watch
```

Both URLs lost their whole query string. That's already most of the diagnosis, and it took two minutes.

This is a good step to hand to an agent, too. "Reproduce this bug report with the smallest program or test you can, and show me the output. Don't fix anything yet." Agents are quick at writing reproductions. The "don't fix anything yet" matters: without it, many agents jump straight to a change.

```warn header="A fix without a reproduction is a guess"
If an agent says "I found and fixed the issue" and there's no command you can run that failed before and passes now, you don't know that anything was fixed. Ask for the reproduction first, run it yourself, and only then look at fixes.
```

## Hypotheses, not answers

With a reproduction in hand, ask for **hypotheses**, not a fix:

```text
Here is a reproduction (Repro.java and its output). normalize() drops the
whole query string for these URLs, but tests say query strings are kept.

List the plausible causes, most likely first. For each, say what evidence
would confirm or rule it out, and how to get that evidence. Don't change code.
```

A typical answer:

```text
1. A recent change strips query strings in some cases. Check git log -p on
   Urls.java for changes to the query handling.
2. URI.getRawQuery() returns null for these URLs, e.g. because of the
   "-" or "&" characters. Print uri.getRawQuery() for both inputs.
3. Something in the tracking-parameter handling: both URLs contain utm_source.
   Try the same URLs without &utm_source=newsletter.
```

Asking this way has two benefits. You get several leads instead of the agent's first idea. And you stay in charge of the reasoning: you can see which hypothesis fits the evidence, which is the part of debugging that builds skill. If you're using this bug to get better at debugging, try writing your own list before you read the agent's ([Learning vs. delivering](info:the-rule)).

Hypothesis 3 is cheap to test. Remove `&utm_source=newsletter` from both URLs and the reproduction passes. So the query is dropped only when a tracking parameter is present.

## Narrowing down with git bisect

When a bug is new ("this worked last month"), you don't need to understand the code to find where it came from. `git bisect` does a binary search through history: you give it a commit where the bug was absent and one where it's present, and it checks out commits in between until it finds the first bad one.

It needs a test that says good or bad. Wrap the reproduction in a script, outside the repo so every checked-out commit uses the same version:

```bash
#!/usr/bin/env bash
# ../repro.sh: exit 0 if the bug is absent, 1 if present, 125 if this commit can't be built.
./build.sh >/dev/null 2>&1 || exit 125
java -cp out ../Repro.java
```

Exit code 125 tells `git bisect` to skip a commit that doesn't build, rather than call it bad. Then:

```bash
git bisect start HEAD 6040200      # bad commit first, then a known good one
git bisect run ../repro.sh
```

```
Bisecting: 2 revisions left to test after this (roughly 1 step)
[69f94419b90f38d9e5c6e1a829a91b7ef4d6dd02] Return the newest 100 bookmarks
running '../repro.sh'
https://www.youtube.com/watch?v=aqz-KE-bpKQ&utm_source=newsletter
https://www.youtube.com/watch?v=dQw4w9WgXcQ&utm_source=newsletter
Bisecting: 0 revisions left to test after this (roughly 1 step)
[025ca0b5c4496f6e5776c36233386e52fd08f3d4] Log the path on database errors
running '../repro.sh'
https://www.youtube.com/watch
https://www.youtube.com/watch
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[8253cf2fdc3746830a6bb7df8e6ba569d68625ae] Ignore utm tracking parameters when checking duplicates
running '../repro.sh'
https://www.youtube.com/watch
https://www.youtube.com/watch
8253cf2fdc3746830a6bb7df8e6ba569d68625ae is the first 'bad' commit
commit 8253cf2fdc3746830a6bb7df8e6ba569d68625ae

    Ignore utm tracking parameters when checking duplicates

 src/bookmarks/Urls.java      | 4 ++++
 test/bookmarks/UrlsTest.java | 2 ++
 2 files changed, 6 insertions(+)
```

```bash
git bisect reset                   # back to where you started
```

Three builds, and the culprit is a four-line change. With a thousand commits between good and bad, it would take about ten. Here's the change:

```java
String query = uri.getRawQuery() == null ? "" : "?" + uri.getRawQuery();
// Links from newsletters carry utm_* tracking parameters; ignore them for duplicates.
if (query.contains("utm_")) {
    query = "";
}
```

The intent was good: `?utm_source=newsletter` shouldn't make a link look new. The code drops the *whole* query if any tracking parameter is present, so `?v=aqz-KE-bpKQ` goes too. The test that came with the change only checked a URL whose sole parameter was `utm_source`, so it passed.

```smart header="Bisect is a good agent task"
Running `git bisect` is tedious and mechanical, which makes it ideal to delegate: "Write a script that exits 0 when this bug is absent and 1 when present, then run git bisect between v1.2 and HEAD and tell me the first bad commit." Check the script before you trust the result: a script that always exits 1 will "find" a culprit every time.
```

## Fix the cause, keep the reproduction

Now you know the cause, the fix is small. First turn the reproduction into a test that fails:

```java
Check.equal("https://youtube.com/watch?v=abc", normalize("https://youtube.com/watch?v=abc&utm_source=news"),
        "other params kept when tracking params are dropped");
```

Then change the code so it removes only the tracking parameters:

```java
String query = withoutTracking(uri.getRawQuery());
...

/** Drops utm_* parameters, which newsletters add; keeps every other parameter in order. */
private static String withoutTracking(String rawQuery) {
    if (rawQuery == null) return "";
    String kept = Arrays.stream(rawQuery.split("&"))
            .filter(param -> !param.startsWith("utm_"))
            .collect(Collectors.joining("&"));
    return kept.isEmpty() ? "" : "?" + kept;
}
```

```
UrlsTest: 16 passed, 0 failed
JsonTest: 12 passed, 0 failed
BookmarkStoreTest: 11 passed, 0 failed
All tests passed.
```

The repro script now exits 0, and the new test stays in the suite so the bug can't quietly come back.

Who writes the fix? `Urls.java` is the repo's core logic, and the context file from [Project context files](info:context-files) says the agent should explain and review there rather than write. That's a choice for this repo. In code you're not learning, asking the agent for the fix is fine, with the failing test as the "done when".

## How agents go wrong when debugging

Agents have characteristic failure modes in debugging, all versions of the problems in [Why agents go wrong](info:why-agents-go-wrong):

- **Fixing the symptom.** Asked to "fix the 409 for these URLs", an agent may special-case `youtube.com`, or catch the 409 and retry. The symptom disappears; the cause stays. A reproduction plus "explain the cause before changing code" prevents most of this.
- **Declaring victory without running anything.** "This should fix it" is not "I ran the reproduction and it passes." Ask for the command and its output.
- **Changing the test.** If the new test fails and the agent "fixes" the assertion, you've lost the reproduction. The context file's "never edit a test to make it pass" rule exists for this.
- **Hypothesis lock-in.** Once an agent has committed to an explanation, it tends to read new evidence as support for it. If two attempts based on the same theory have failed, start a fresh session with the reproduction and the evidence so far, and ask for new hypotheses ([What the agent sees](info:what-it-sees) explains why a clean context helps).

## Summary

- Debug in order: reproduce, hypothesize, narrow down, fix the cause, keep the reproduction as a test.
- Make the reproduction small and runnable; it's the only proof a fix works.
- Ask agents for reproductions and ranked hypotheses with ways to test them, not for a fix.
- `git bisect run` with a script that exits 0, 1 or 125 finds the commit that introduced a bug in a few steps, and is a good task to delegate.
- Watch for symptom fixes, unverified "fixed it" claims, edited tests, and an agent stuck on one theory.
