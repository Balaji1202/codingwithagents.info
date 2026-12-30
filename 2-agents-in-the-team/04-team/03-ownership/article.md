# Ownership

A week after the pagination change ships, a user reports that scrolling through their bookmarks shows one link twice and skips another. The pull request was yours. An agent wrote most of it, a review bot approved it, and a teammate skimmed it on a busy afternoon.

Whose bug is it? Yours. Not because anyone wants to blame you, but because someone has to be able to answer for the change: explain it, fix it, and know what else it might have affected. When you open a pull request, you're saying "I stand behind this." An agent can't stand behind anything. It won't be on call, it won't remember the change next week, and it can't be asked why.

This article is about what owning agent-written code means in practice, and the habits that make it possible.

## What ownership means

Owning a change means you can do four things:

1. **Explain it.** What it does, why it's built this way, and what the alternatives were. In your own words, without reopening the agent session.
2. **Vouch for it.** You've run it, checked it against the requirement, and you'd be surprised if it broke.
3. **Support it.** When it breaks at 3 a.m., you (or whoever's on call) can find the problem, because the code makes sense to a person who knows the system.
4. **Answer for it.** In review, in an incident review, to a user: "I made that change, here's what happened."

None of these depends on who typed the code. They depend on whether you understood it before it shipped. That's why [Verification debt](info:verification-debt), code nobody understood, is an ownership problem: a team can't support what no one on it understands.

## The test: could you have written it?

A practical test before you open a pull request: **could you have written this code yourself, given time?** Not "did you", but "could you". If yes, you can review it properly: you know what good looks like, you'll spot the strange parts, and you can explain it.

If no, because the change uses a library, an algorithm or a part of the system you don't understand, you have three honest options:

- **Learn enough first.** Use the agent as a tutor on the parts you don't know ([The agent as tutor](info:agent-as-tutor)), until you could explain the change to a colleague. Often an hour.
- **Find an owner who can.** Ask someone who knows the area to review it closely, and say why: "I don't know keyset pagination well; please check the cursor logic." That's not weakness, it's accurate information for your reviewer.
- **Make the change smaller.** Ship the part you understand, and leave the rest for when you or someone else does.

What isn't an option is shipping it and hoping review catches the problems. Review is a second line, not a substitute for the first.

```warn header="'The agent wrote it' isn't an answer"
In review or in an incident, "I don't know, the agent wrote that part" tells everyone the change had no owner. If you hear yourself about to say it, the useful version is: "I didn't understand that part well enough when I shipped it. Here's what I've learned since, and here's what I'd do differently." The second is ownership; the first is a gap in it.
```

## Ownership is not doing everything yourself

Owning a change doesn't mean writing it by hand or distrusting every line. An engineer who owns a service still delegates: to libraries, to frameworks, to colleagues, and to agents. What they keep is **judgment and accountability**:

- They decide *what* to build and what "done" means (the brief).
- They decide the *design* when there's a real choice ([Refactors](info:refactors)).
- They *verify* the result in proportion to its risk: a quick read for a rename, a careful review and a test plan for a change to how duplicates are detected.
- They stay *reachable* for the change after it ships.

The amount of verification is a judgment call, and it's where experience shows. A typo fix in a README needs a glance. A change to `Urls.normalize`, which decides whether users can save a link at all, needs you to think through the cases. The agent doesn't know the difference unless you tell it, and the review bot doesn't either.

## After it ships

Ownership doesn't end at merge. For anything with real risk:

- **Watch it go out.** Check the logs or the metrics after deployment. For the bookmarks API, a jump in 409 responses after a normalization change is the first sign of trouble, and you know to look because you know what changed.
- **Be findable.** The pull request description says what changed and why, in words a future reader can use. "Agent-generated changes to handler" isn't findable; "Paginate GET /bookmarks with a (created_at, id) cursor" is.
- **Close the loop on bugs.** When a bug turns up in your change, fix the cause, add the test that would have caught it, and if the cause was a gap in how you worked (no tie-breaker test, an unchecked assumption), change the habit or the brief template. [When it goes wrong](info:when-it-goes-wrong) shows how a team does this.

For the pagination bug at the start: owning it means reproducing it, finding that the page filter compared ids while the sort used timestamps, fixing it with a cursor that matches the sort order, adding a test with tied timestamps, and telling the user it's fixed. And then asking what would have caught it earlier: the review bot had actually flagged the mismatch, and the comment was dismissed as noise. That's a useful thing to learn about your review habits.

## Ownership on a team

A team can make ownership easier or harder:

- **Every change has a named author who answers for it**, whatever tools were used ([Team conventions](info:team-conventions)).
- **Code areas have owners** who review changes in them. Agents make it easy for anyone to change anything; area owners keep the system coherent.
- **Incident reviews are blameless** ([When it goes wrong](info:when-it-goes-wrong)). Accountability means answering for a change and improving the system, not being punished. If owning up to a mistake is punished, people stop owning up, and the team stops learning.
- **Time for understanding is legitimate work.** If an engineer spends an afternoon learning how full-text ranking works before shipping a search change, that's part of the job, not a delay.

## Summary

- Opening a pull request means "I stand behind this"; an agent can't, so the author owns the change.
- Ownership means you can explain, vouch for, support and answer for the change, which depends on understanding, not on who typed it.
- Before shipping, ask: could I have written this? If not, learn enough, find a knowledgeable reviewer, or ship a smaller change.
- Owning isn't doing everything yourself: keep the judgment (what, design, how much to verify) and delegate the rest.
- After shipping, watch it go out, make it findable, and close the loop on bugs by changing the habit that let them through.
