# When it goes wrong

Sooner or later, a change made with an agent's help causes an incident. It will look like any other incident: something breaks, people scramble, it gets fixed. What happens next decides whether the team learns from it or just gets more nervous.

This article is an **incident review** (also called a postmortem) of an invented incident in the bookmarks service. It's written the way a good team writes one: **blameless**, focused on how the system of people, tools and process allowed the failure, rather than on who to blame. Read it as an example of the format, and as a case study of how agent-assisted work fails: rarely through one dramatic mistake, usually through several reasonable steps that each missed something.

To make the incident possible, imagine the bookmarks service a couple of years on. It's the backend of a popular browser extension, runs as three instances behind a load balancer, and its `bookmarks` table has about 30 million rows. *All numbers in this review are invented for the tutorial.*

## The review

*Incident review: Bookmarks API unavailable for 23 minutes during the search release*

**Status:** resolved. **Severity:** high (full outage of reads and writes).

### Summary

The release that added full-text search included a schema change that rewrote the `bookmarks` table. The service runs `schema.sql` at startup, so the first new instance began the rewrite while holding an exclusive lock on the table. Every query from every instance, old and new, queued behind the lock. Health checks failed, the deployment system restarted instances repeatedly, and the API returned errors or timed out for 23 minutes until the rewrite finished.

### Impact

- 23 minutes in which all API requests failed or timed out (about 14:02 to 14:25 UTC).
- Users of the extension couldn't save or load bookmarks. Saves made during the outage were lost unless the user retried; the extension shows an error but doesn't retry automatically.
- No data was corrupted or lost from the database.

### Timeline (UTC)

- **Day before, 16:40.** Pull request "Add tags and full-text search" merged after review. CI green.
- **14:01.** Deployment starts: rolling restart, one instance at a time.
- **14:02.** Instance 1 starts, runs `schema.sql`, reaches `ALTER TABLE bookmarks ADD COLUMN ... search tsvector GENERATED ALWAYS AS (...) STORED`. Postgres begins rewriting the table under an `ACCESS EXCLUSIVE` lock.
- **14:02.** Queries from instances 2 and 3 (still on the old version) start waiting for the lock. Error rate alert fires two minutes later.
- **14:05.** Instance 1 fails its health check (it never finished startup) and is restarted. Its connection is closed, which rolls back the rewrite; the replacement instance starts the rewrite again from the beginning.
- **14:08.** On-call engineer sees `pg_stat_activity` full of sessions waiting on a `relation` lock, all behind one `ALTER TABLE`.
- **14:11.** Deployment paused. Decision: let the rewrite finish rather than cancel it, because cancelling and rolling back would need the same rewrite later. Health-check restarts for instance 1 disabled.
- **14:25.** Rewrite and index build complete. Queries proceed. Error rate back to normal by 14:26.
- **14:40.** Deployment resumed and completed. Search works.

### What happened

The pull request added two statements to `schema.sql`:

```sql
ALTER TABLE bookmarks ADD COLUMN IF NOT EXISTS search tsvector
    GENERATED ALWAYS AS (...) STORED;
CREATE INDEX IF NOT EXISTS bookmarks_search_idx ON bookmarks USING gin (search);
```

Adding a **stored generated column** computes the value for every existing row, so Postgres rewrites the whole table, holding a lock that blocks reads and writes for the duration. On a laptop or in CI the table is nearly empty and this takes milliseconds. On a test copy of similar shape after the incident, the rewrite of 2 million rows took about 12 seconds; at 30 million rows, plus the index build, it took most of the outage. The `CREATE INDEX` without `CONCURRENTLY` also blocks writes while it builds.

Because `schema.sql` runs at every startup, the migration ran inside the deployment, on the first new instance, while old instances were still serving traffic, and health checks then restarted it mid-rewrite.

### How the change was made

The author worked with a coding agent, following the team's usual process: a brief, a plan reviewed before code, small steps, and tests. The relevant facts, from the PR description and the saved plan:

- The brief said: "Add a generated tsvector column for search, in schema.sql. schema.sql must stay safe to run repeatedly." It did not mention table size or how schema changes reach production.
- The agent's plan said: "Use `ADD COLUMN IF NOT EXISTS` and `CREATE INDEX IF NOT EXISTS` so the change is idempotent and safe to run on every startup." The reviewer of the plan agreed. The plan was correct about *idempotent* and wrong about *safe*; nobody separated the two.
- All tests passed. The test database has a few rows.
- The AI review bot commented on four things in the pull request, none about locking.
- The human reviewer checked the SQL for correctness, which it was.

### Contributing factors

There was no single root cause. These factors combined:

1. **Schema changes run at application startup, on every instance.** This design was fine for an empty table and was never revisited as the table grew. It put a long migration inside the deployment, where health checks and restarts interact with it.
2. **No information about data size was available where the change was designed.** The context file, the brief template and the review checklist say nothing about table sizes. The agent, the author and the reviewers all reasoned about the SQL, not about the data it would run on.
3. **"Idempotent" was treated as "safe".** The team's own convention ("schema.sql must be safe to run repeatedly") focused on repeatability. Lock duration wasn't part of the vocabulary of review.
4. **Tests can't see this class of problem.** Nothing in CI runs migrations against a realistically sized table, so the green build said nothing about lock time.
5. **No lock timeout.** The migration could wait for, and hold, locks indefinitely. With a `lock_timeout` and a statement timeout, it would have failed quickly and visibly instead of blocking everything.
6. **Restarts made it worse.** The health check restarted the migrating instance, which rolled back and restarted the rewrite.

### What went well

- The error-rate alert fired within two minutes.
- `pg_stat_activity` made the cause visible quickly, and the on-call engineer knew to look there.
- The decision to let the rewrite finish rather than cancel it was right and well reasoned.

### Action items

| # | Action | Owner | Type |
|---|---|---|---|
| 1 | Move schema changes out of startup into a separate migration step before deploy, with `lock_timeout` and `statement_timeout` set | Platform | Prevent |
| 2 | Add "table sizes and how migrations run" to the context file, and a "data size" field to the brief template | Team lead | Prevent |
| 3 | Add to the review checklist: "For each DDL statement, what does it lock, and for how long on production data?" | Team lead | Detect |
| 4 | A CI job that runs migrations against a table with a few million generated rows and fails if any statement holds an exclusive lock longer than a few seconds | Platform | Detect |
| 5 | Disable health-check restarts while migrations run (moot after #1, kept as a stopgap) | On-call | Mitigate |
| 6 | Extension: retry failed saves with backoff | Extension team | Mitigate |
| 7 | Share this review in the engineering channel, with a short explainer on table-rewriting DDL | Author | Learn |

## What makes it blameless

Read the review again and notice what it doesn't say:

- **No "the author should have known".** Maybe they should have. But writing that down teaches nothing; the next person will also not know something. The review asks instead why the system made it easy to not know: no size information anywhere, no checklist item, tests that can't see it.
- **No "the agent made a mistake".** The agent's reasoning was wrong in a specific, describable way (idempotent is not safe), and so was the human reviewers'. Treating the agent as the culprit would hide that humans approved the same reasoning at two checkpoints. Agents are part of the system, like the CI pipeline or the health checks; a review asks how they were set up and supervised.
- **Facts over opinions.** The review quotes the brief, the plan and the PR. Saved briefs and plans make this possible; it's a good argument for keeping them ([Plan, then execute](info:plan-then-execute)).

Blameless doesn't mean nobody is responsible. The author owns the change ([Ownership](info:ownership)), and here they wrote the review and an action item. It means the review's purpose is learning and improvement, not punishment, because people who expect punishment hide information, and a review without information fixes nothing. John Allspaw's writing on blameless postmortems and Sidney Dekker's work on "human error" (see [Further reading](info:further-reading)) are the classic sources.

## What's specific to agent-assisted incidents

Most of this review would read the same if a human had typed every line. That's the first lesson: agent-caused incidents are mostly ordinary incidents. A few patterns are worth watching for, though:

- **Confident reasoning at checkpoints.** The plan's "safe to run on every startup" sounded authoritative, and reviewers tend to accept confident, well-formatted reasoning. Plans deserve the same skepticism as code. "Why is it safe?" is a good review question.
- **Context the agent couldn't have.** Table size, deployment process, traffic: the agent saw the repo, not production. Each such gap is a candidate for the context file or the brief template, which is exactly where action item 2 puts it.
- **Agent review of agent work.** The review bot and the coding agent shared a blind spot. Don't count an agent review as independent evidence for agent-written code ([AI code review](info:review-bots)).
- **Volume.** Agents make large pull requests cheap. This one changed schema, store, handler and JSON parsing together. A smaller, schema-only pull request would have drawn more attention to the migration.

## Running a review on your team

The format above works for small teams too. A few practical points:

- **Write it within a few days**, while people remember, and save the evidence (logs, the brief, the agent session if your tool keeps it) as soon as the incident is over.
- **Have the people closest to it write the first draft**, including the author of the change if they're willing. They know the most, and writing it is part of owning it.
- **Review it together** in a short meeting focused on contributing factors and action items. The facilitator's job is to keep redirecting "who" questions to "how" questions.
- **Action items have owners and dates**, and someone checks on them. A review whose actions are never done teaches the team that reviews are theater.
- **Share it.** Other teams make the same mistakes. A review that stays private helps one team once.

## Summary

- Incidents from agent-assisted changes are mostly ordinary incidents: several reasonable steps, each missing something.
- A blameless review states facts (timeline, quotes from the brief, plan and PR), lists contributing factors rather than one root cause, and turns them into owned action items.
- Blameless means the purpose is learning; the author still owns the change.
- Watch for agent-specific patterns: confident reasoning accepted at checkpoints, context the agent couldn't see, agent review of agent work, and large pull requests.
- Fix the system: context files, brief templates, review checklists and automated checks are where most action items land.
