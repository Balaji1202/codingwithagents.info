> ### Duplicate bookmarks for mixed-case hosts for 7 days
>
> **Summary.** A refactoring change to `Urls.normalize` removed host lowercasing. For seven days, URLs differing only in host case (`Example.com/docs` and `example.com/docs`) were saved as separate bookmarks instead of being rejected as duplicates. About 1,200 duplicate rows were created (invented number). No data was lost; duplicates were merged by a script on day 8.
>
> **Contributing factors**
>
> 1. **A refactor carried a behavior change.** The task was briefed as "clean up `Urls.normalize`", which doesn't state what must stay the same. The resulting diff mixed reorganization with a removed step ([Refactors](info:refactors)).
> 2. **The test suite didn't cover the rule directly.** `UrlsTest` checked host lowercasing only together with scheme lowercasing in one case; that case was edited in the same pull request to match the new output. A changed test in a "cleanup" PR wasn't flagged.
> 3. **The diff was hard to review.** 300 lines of moved code with one removed line inside; the review tooling showed it as a full rewrite of the method.
> 4. **`Urls.normalize` is a careful area, but nothing said so.** It decides whether users can save links, yet had no designated reviewer and no extra process.
> 5. **No signal in production.** Nothing monitors duplicate saves or the rate of 409 responses, so the change in behavior wasn't visible until a user reported it.
>
> **Action items**
>
> | Action | Type |
> |---|---|
> | Brief template: refactors must state "no behavior change" and the checks that prove it (empty diff under `test/`) | Prevent |
> | CI step that flags pull requests labeled as refactors which modify existing tests | Detect |
> | Add explicit tests: host case-insensitive, path case-sensitive, one rule per check | Prevent |
> | Mark `Urls.normalize` as a careful area in CONTRIBUTING.md with a named reviewer | Prevent |
> | Dashboard and alert on the daily 409 rate; a sharp drop after a deploy means duplicates are slipping through | Detect |

What changed from the draft:

- **No names as causes.** "Priya didn't check" and "Tom missed it" became the conditions that made checking hard: a vague brief, a test that was edited, an unreadable diff, no careful-area process.
- **Several factors, not one root cause.** Any one of them, fixed, would probably have stopped this.
- **Actions that change the system.** "Be more careful" isn't an action; nobody can check whether it was done. Each new action is a concrete change to a template, a check, a test, a document or a dashboard, which someone can own and finish.

Priya still owns the change, and she might well be the person who writes this review. Blameless means the review is about how to make the next mistake less likely, not about who made this one.
