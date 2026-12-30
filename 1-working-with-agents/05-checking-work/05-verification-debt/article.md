# Verification debt

Three months after the bookmarks API went live, a client reports that one of their requests saved the wrong URL. Their request body contained the `url` key twice, because of a bug in their own code. Which value does the API use? Nobody on the team knows. `Json.java` was written by an agent in the first week, it passed its tests, it was approved with a quick look, and no one has read it since. To answer a one-line question, someone now has to learn a JSON parser, under pressure, with a client waiting.

That's **verification debt**: code that was merged without anyone understanding it. Like technical debt, it doesn't hurt when you take it on. It hurts later, with interest.

## How it works

**Technical debt** is a shortcut in the *design*: you know the code is worse than it should be, and you'll pay to fix it later. **Verification debt** is a shortcut in *understanding*: the code may be fine, but nobody knows whether it is, or how it behaves in the cases that weren't tested.

The debt is taken on at merge time, every time:

- a big diff is approved because the tests pass and it "looks right",
- a topic you're still learning is delegated and accepted without studying the result ([Learning vs. delivering](info:the-rule)),
- generated tests are merged without anyone checking what they assert ([Tests as guardrails](info:tests-as-guardrails)),
- an agent's summary is read instead of the diff.

The **interest** is paid when someone needs to change, debug, or explain that code: they must learn it from scratch, often in a hurry. The **default** is an incident: the code does something nobody expected, in production, and nobody can quickly say why.

Agents make this debt much cheaper to take on. Before, code nobody understood was rare, because someone had to write it and the writer understood it, at least for a while. Now a session can produce hundreds of lines that no person ever held in their head.

## The answer, and its cost

Back to the client's question. Someone reads `Json.java`, finds `result.put(key, value())` in the loop, and realizes that `LinkedHashMap.put` replaces an existing key's value: **the last duplicate wins**, silently. Ten minutes for someone who knows Java well; an afternoon for someone who doesn't.

Then come the questions that cost more: Is last-wins acceptable? Some parsers take the first value, and when two systems parse the same JSON differently, attackers can exploit the difference. Should duplicates be a `400`? Those are decisions that were made by accident, three months ago, by an agent picking the most common pattern.

## Signs you're carrying it

- Questions like "what happens if...?" about your own code are answered with "let me check" or "ask the agent".
- People avoid changing certain files.
- Bugs in some modules take much longer to fix than the code's size suggests.
- The only explanation of how something works is the agent's summary from when it was written.
- Nobody can say *why* a piece of code is the way it is.

## Paying it down

You can reduce it deliberately, a piece at a time:

1. **Pick the riskiest code first**: code that handles user input, money, permissions, or stored data, and code that changes often.
2. **Probe it with questions.** Write down five "what happens if" questions about it, answer them from your understanding, then check by running the code ([Using the agent as a tutor](info:agent-as-tutor) shows how to have the agent quiz you).
3. **Pin down the behavior with tests.** Every answer you check becomes a test. That turns a discovery into a decision on record. For example:

```java
Check.equal("https://b.example/",
        Json.parseObject("{\"url\":\"https://a.example/\",\"url\":\"https://b.example/\"}").get("url"),
        "duplicate keys: last wins");
```

   If you decide duplicates should be rejected instead, write that check first and change the code.

4. **Write down the decisions.** A comment or a commit message that says "last duplicate key wins; see issue #12" saves the next person the investigation.
5. **Rewrite what's not worth understanding.** Sometimes the cheapest fix is replacing a large generated piece with a smaller one you understand, or with a well-known library.

## Taking on less

The best repayment is not borrowing:

- **A team rule:** every merged line has at least one person who can explain it, including what it does with bad input. That's item 11 of [the review checklist](info:reviewing-a-diff).
- **Small diffs** ([Small steps](info:small-steps)). Nobody understands a 900-line diff, however carefully they scroll.
- **Decisions in briefs, not in diffs.** When you make the decisions up front ([Writing a task brief](info:task-briefs)), the important behavior is known before the code exists.
- **Explanations at merge time.** For any non-trivial change, ask the agent to explain the tricky parts, and check the explanation against the code then, while it's cheap.

```warn header="Accepting debt on purpose is fine"
Sometimes it's right to merge code you don't fully understand: a throwaway prototype, an urgent fix with a follow-up planned, generated code you'll replace anyway. The problem is debt nobody knows about. Write it down: a comment, a ticket, a list. Known debt gets paid; unknown debt becomes an incident.
```

## Summary

- **Verification debt** is code merged without anyone understanding it; it's taken on at merge time and paid when the code must be changed, debugged, or explained.
- Agents make it cheap to take on: they produce code no person ever held in their head.
- Signs: "let me check" about your own code, files people avoid, decisions nobody remembers making.
- Pay it down: riskiest code first, probe with "what if" questions, pin answers with tests, write decisions down, rewrite what isn't worth learning.
- Borrow less: someone can explain every merged line, small diffs, decisions in briefs, and explanations checked at merge time.
