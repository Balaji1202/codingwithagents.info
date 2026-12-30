# Learning vs. delivering

If you always drive with turn-by-turn directions, you can get anywhere in a new city, and after a year you still can't find your way without them. If you drive without them for a few weeks, you get lost a few times, and then you know the city.

Code works the same way. Writing it yourself, getting it wrong, and fixing it is how a topic sticks. Letting an agent write it gets you there faster today, and teaches you less. That's a real trade-off, and it's worth seeing clearly. When you work with a coding agent, you're usually doing one of two things:

- **Learning** a topic you don't know well yet.
- **Delivering** work in a topic you already know.

The same agent is useful in both, but in different ways. This article shows the difference, the trade-offs of each, and how to tell which one you're doing. How you use it is up to you: plenty of people learn well by reading agent-written code and asking questions about it. The point is to choose on purpose rather than by default.

## Two ways to work

| | Learning | Delivering |
|---|---|---|
| When | The topic is new to you | You know the topic well |
| Who writes the core logic | Often you | The agent |
| What the agent does | Explains, quizzes, reviews your code, writes the chores | Writes the change from your brief |
| What you do | Write, get stuck, ask, rewrite | Brief, review the diff, run it |
| You gain | Skill that stays with you | A correct change, quickly |
| It costs | Time on the day | Little learning; review effort |

A common pattern, and the one this site's examples use, is: **while you're learning a topic, write the core logic yourself and let the agent explain, quiz, review, and scaffold; once you know it, delegate and review.** It isn't the only way to learn, but it keeps two things that are easy to lose: your own skill, and your ability to judge the agent's work.

## What "core logic" means

**Core logic** is the part of the code where the decisions of the topic live. It's the part you'd need to understand to debug it, and the part a reviewer would ask you about.

In the bookmarks practice repo you'll create in [Setup](info:setup), the API saves links and refuses duplicates. Here's how its files divide up if backend work is what you're learning:

| File | What it does | Core logic? |
|---|---|---|
| `Urls.java` | Decides when two URLs are "the same" (`HTTPS://Example.com:443/` vs `https://example.com/`) | **Yes**: every rule in it is a decision |
| `BookmarkStore.java` | The SQL: insert, the duplicate check with `ON CONFLICT`, ordering, deletes | **Yes** |
| `schema.sql` | The table, the `UNIQUE` constraint | **Yes** |
| validation in `add()` | Title required, max length | **Yes**, small but a decision |
| `BookmarksHandler.java` | Routing, status codes | Partly: the status codes are decisions, the plumbing isn't |
| `Json.java` | A tiny JSON parser | No: necessary, but not the topic |
| `build.sh`, `test.sh`, `Check.java` | Scripts and a test helper | No: scaffolding |

"Core" is relative to what you're learning, not a property of the file. If HTTP were your topic this month, the handler would be core and the SQL might be something you delegate.

## Which one am I doing?

Three questions about the topic a task touches:

1. **Could I write this myself**, given time and the documentation?
2. **Would I catch a subtle bug** in it during review?
3. **Could I debug it** alone when it fails?

If all three answers are "yes", you're delivering, and delegating costs you little. If any is "no", that part of the task is learning territory. You can still delegate it; just know that you're trading the learning for speed, and that your review of it will be weaker.

Most real tasks are mixed. "Add `PATCH /bookmarks/{id}` to rename a bookmark" has a routing part you may know well and an SQL `UPDATE` you may not. You can split it: delegate the routing, write the `UPDATE` and its error cases yourself.

```smart header="Question 2 is the one people answer too generously"
Reading code and finding it plausible isn't the same as being able to spot what's wrong with it. A quick check: could you predict what this code does with a strange input, such as an empty string, a duplicate, or two requests at once? If not, your review won't catch much.
```

## Using the agent while you learn

Here are prompts for one learning task: making `Urls.normalize` drop tracking parameters such as `utm_source`, so `https://example.com/a?utm_source=news` counts as a duplicate of `https://example.com/a`.

**Explain** before you start:

```text
I'm going to change Urls.normalize to drop utm_* query parameters. I'll write
the code myself. First: what's the difference between URI.getQuery() and
URI.getRawQuery(), and which should I use here? Don't write the implementation.
```

**Ask for edge cases**, not code:

```text
List the edge cases I should test for dropping utm_ parameters. Just the
inputs and what you'd expect, no Java.
```

**Review** what you wrote, without a rewrite:

```text
Here's my withoutTracking method. Review it like a senior engineer would.
Point out bugs and unclear parts, but don't rewrite it; tell me where to look.
```

**Quiz** yourself afterwards:

```text
Ask me three questions about how my normalize method behaves on tricky
inputs. Wait for my answer to each before telling me if I'm right.
```

**Scaffold** the parts that aren't the lesson:

```text
Add a new test class, UrlsTrackingTest, to test.sh. Don't touch Urls.java.
```

Notice phrases like "I'll write the code myself" and "don't rewrite it". Agents lean toward the most visibly helpful action, which is writing the code. If you want something else, say so, or put it in a [project context file](info:context-files) once.

### Weak and strong

The same learning task, started two ways.

Weak:

```text
Make normalize strip utm params.
```

The agent writes the method and the tests in a minute. They're probably fine. If URL parsing was what you wanted to learn, you've skipped the part that teaches it.

Strong:

```text
I'm learning how URLs are parsed in Java. I'll make normalize strip utm_*
parameters myself. First explain how a query string is structured and what
URI gives me to work with. Then wait while I write it, and review my version.
```

What changed: you said what you're trying to learn, who writes the code, and what you want first. The agent's speed goes into teaching you instead of replacing the exercise.

Another way that works for some people: let the agent write it, then close the diff and rewrite it from memory, or explain each line back to the agent and have it correct you. [Using the agent as a tutor](info:agent-as-tutor) has more of these.

## Delegating what you know

Say you've written query-parameter handling several times. The task is "let clients ask for fewer bookmarks with `GET /bookmarks?limit=10`." You brief the agent with the goal, constraints, and how you'll know it's done:

```text
Add an optional limit query parameter to GET /bookmarks.
- Default 50, allowed 1 to 100. Anything else: 400 with an error message.
- Parse it in BookmarksHandler; BookmarkStore.list already takes a limit.
- Add test checks for the parsing. Don't change other endpoints.
Done when ./test.sh passes and you've shown me the diff.
```

Then you read every line of the diff, run the tests, and try `?limit=0` and `?limit=abc` yourself. [Writing a task brief](info:task-briefs) and [Reviewing a diff](info:reviewing-a-diff) cover both halves.

Delegating isn't trusting. It's fast *because* you know what right looks like, so checking is quick.

## The trade-offs, plainly

Writing the core yourself while learning:

- **Gains**: deeper understanding, better reviews of agent code later, independence when the agent is wrong or unavailable.
- **Costs**: slower on the day; more frustration; sometimes you'll write a worse version than the agent would have.

Delegating while learning:

- **Gains**: the feature ships sooner; you see one working version you can study.
- **Costs**: understanding is shallower unless you work for it afterwards; your review misses more; you own code you may not be able to fix alone ([Verification debt](info:verification-debt)).

Neither is wrong. A deadline may justify delegating something you don't know yet. Just make it a decision, and if you do, come back to the code before it's a week old and make sure you understand it.

```warn header="Review is limited by understanding"
Whatever you choose, an agent's change in a topic you don't know is the hardest kind to review. If you couldn't have written the SQL, you're unlikely to notice that it's missing a `WHERE` clause. Ask the agent to explain the risky parts, and lean on tests you understand.
```

## Moving a topic over

A topic moves from learning to delivering when you pass the three questions without hesitating. For most people that takes writing the core of it several times, not once. A good sign: the agent's diff looks *boring*, because you predicted what it would write and you can see at once where it differs.

Topics move back, too. Something you knew last year may have changed, or you may have forgotten it. Switching to learning for an afternoon is a sign of judgment.

## Summary

- Work with an agent is usually either **learning** (a topic you don't know yet) or **delivering** (a topic you know).
- A pattern that works well: while learning, write the core logic yourself and use the agent to explain, quiz, review, and scaffold; once you know the topic, delegate and review.
- **Core logic** is where the topic's decisions live. In the bookmarks repo: URL normalization, the duplicate rule, validation, and the SQL.
- Three questions tell you which you're doing: could I write it, would I catch a subtle bug, could I debug it alone?
- Delegating something you're still learning trades understanding for speed, and makes review harder. That can be the right call; make it on purpose.
