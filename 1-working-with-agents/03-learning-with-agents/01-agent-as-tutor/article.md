# Using the agent as a tutor

`BookmarkStore.add` has one line of SQL that does a lot of work:

```sql
INSERT INTO bookmarks (url, normalized_url, title)
VALUES (?, ?, ?)
ON CONFLICT (normalized_url) DO NOTHING
RETURNING id, url, title, created_at
```

Say you want to really understand it: what happens on a duplicate, why `RETURNING` sometimes returns nothing, what happens when two requests save the same URL at the same moment. You could read the PostgreSQL manual. You could also ask the agent, which has read the manual, and much more, and will explain it as many times as you need, in as many ways as you need.

An agent is one of the most patient tutors you'll ever have. It's also a tutor that's sometimes wrong and always sounds sure. This article shows how to get the first without being fooled by the second.

## Explain, at the right level

A bare "explain this" gets you a generic explanation. Say what you already know and what you want to get out of it:

```text
Explain the INSERT ... ON CONFLICT statement in BookmarkStore.add. I know basic
INSERT and SELECT and what a UNIQUE constraint is. I don't know ON CONFLICT or
RETURNING. Start with the simplest version, then build up. Use the bookmarks
table in your examples, and keep it short. Don't change any code.
```

Three things make this work:

- **Your starting point.** "I know INSERT and UNIQUE, not ON CONFLICT" stops it from explaining what you know and skipping what you don't.
- **Your own code as the example.** An explanation using the `bookmarks` table sticks better than one using a made-up `users` table.
- **"Simplest version first."** Build up from `INSERT` alone, then `ON CONFLICT DO NOTHING`, then `RETURNING`. One idea at a time.

When a part doesn't land, say exactly which part: "I don't get why `RETURNING` returns no row. Isn't the statement successful?" Specific confusion gets a specific answer.

## Ask "what if"

Understanding means knowing what the code does in cases you haven't seen. "What if" questions get you there:

```text
What if two requests try to save https://example.com/ at exactly the same
time? Walk me through what each one sees.
```

```text
What if I removed the UNIQUE constraint from schema.sql but kept the
ON CONFLICT clause?
```

The second one is a good question to try yourself before reading the answer. (PostgreSQL refuses the statement: `ON CONFLICT (normalized_url)` needs a unique index or constraint on that column to decide what a conflict is.)

## Socratic mode

Explanations are easy to nod along to. Questions make you think. Ask the agent to teach you by asking instead of telling:

```text
I want to understand what happens to the identity sequence when an INSERT hits
ON CONFLICT DO NOTHING. Don't tell me the answer. Ask me questions, one at a
time, that lead me to work it out. If I'm wrong, give a hint, not the answer.
```

A session might go like this (an example; yours will differ):

```text
Agent: When PostgreSQL runs the INSERT, what does it need before it can check
       for a conflict?
You:   The row it's going to insert?
Agent: Right. And what's in that row for the id column?
You:   The next id. Oh, so it has to get the id first.
Agent: Yes. So when the conflict is found and nothing is inserted, what
       happens to that id?
You:   It gets put back?
Agent: Hint: sequences are designed to be fast under concurrency, so they
       never wait to see if a transaction used its number. What does that
       suggest?
You:   It's just gone. So the next id skips one.
```

It's slower than reading the answer, and that's why it works: you produced the reasoning, so you'll remember it.

## Quiz me

After you've learned something, test it, and test it again a few days later:

```text
Quiz me on Urls.normalize: five questions about what it returns for specific
inputs. Ask one at a time, wait for my answer, then tell me if I'm right and
why. Include at least two tricky cases.
```

Answer without looking at the code. The questions you get wrong are exactly the parts to reread. A quiz a few days later, on the same topic, tells you what actually stuck.

## Explain it back

The strongest check of understanding is explaining something yourself and having it checked:

```text
I'm going to explain how BookmarkStore.add decides between a 201 and a 409.
Tell me what I got wrong or left out. Be strict.

My explanation: add normalizes the URL, then inserts. If the normalized URL
already exists, the UNIQUE constraint makes the insert fail with an error,
the handler catches it and returns 409.
```

A good response points out the mistake: no error is thrown. `ON CONFLICT DO NOTHING` turns the conflict into "zero rows inserted", `RETURNING` returns no row, `add` returns `Optional.empty()`, and the handler turns *that* into a `409`. That distinction matters: if you thought it was an exception, you might "fix" the code by catching `SQLException`, which would also turn a database outage into a `409`.

## Your tutor is sometimes wrong

Everything from [Why agents go wrong](info:why-agents-go-wrong) applies to tutoring. An explanation can be fluent, well structured, and wrong in one important detail. You'll often be the least able to tell, because you're learning the topic.

Three defenses:

1. **Ask for the source.** "Which part of the PostgreSQL documentation describes this?" Then read that section. If the agent can fetch web pages, it can quote it; if it can't name one, be more careful.
2. **Run the experiment.** For anything you can test, test it. The sequence question takes a minute in `psql`:

```bash
docker exec -it se-postgres psql -U postgres -d bookmarks_test
```

```sql
TRUNCATE bookmarks RESTART IDENTITY;
INSERT INTO bookmarks (url, normalized_url, title) VALUES ('https://a.example/', 'https://a.example/', 'A')
    ON CONFLICT (normalized_url) DO NOTHING RETURNING id;
INSERT INTO bookmarks (url, normalized_url, title) VALUES ('https://a.example/', 'https://a.example/', 'A again')
    ON CONFLICT (normalized_url) DO NOTHING RETURNING id;
INSERT INTO bookmarks (url, normalized_url, title) VALUES ('https://b.example/', 'https://b.example/', 'B')
    ON CONFLICT (normalized_url) DO NOTHING RETURNING id;
```

```
 id
----
  1
(1 row)

 id
----
(0 rows)

 id
----
  3
(1 row)
```

The second insert returned no row, and the third got id 3. The experiment beats any explanation, including this article's.

3. **Ask it to argue the other side.** "What's the strongest argument that your explanation is wrong?" sometimes surfaces a detail it glossed over.

```warn header="Don't learn only from the agent"
An agent is a great supplement to documentation, books, and tutorials, and a poor replacement for them. Docs are reviewed and stable; the agent's answer is generated fresh each time. For anything you'll rely on, read the primary source at least once.
```

## Keep it from writing the code

When you're learning, the agent's instinct to help by writing code works against you. Say it in the prompt ("don't write the implementation"), and if you're doing this often, put it in the project's [context file](info:context-files) so it holds across sessions:

```markdown
- I'm learning SQL: for queries in BookmarkStore.java, explain and review,
  but don't write the SQL unless I ask.
```

```smart header="Today's tools"
Some tools have modes built for learning. Claude Code, for example, has output styles that make it explain its choices or leave parts of the code for you to write, and several chat assistants have a study or tutoring mode. They're conveniences: the prompts in this article work in any agent.
```

## Summary

- Say what you know, use your own code as the example, and ask for the simplest version first.
- "What if" questions turn an explanation into understanding.
- Socratic mode, where the agent asks and you answer, is slower and sticks better.
- Quiz yourself after learning, and again days later. Explaining it back, and having it corrected, is the strongest check.
- The tutor is sometimes wrong: ask for sources, run the experiment, and read the primary documentation.
