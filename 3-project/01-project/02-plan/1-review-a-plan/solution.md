Changes before approving:

1. **Step 1 is missing the transaction and the validation order.** As written, a failure after the `DELETE` (an invalid tag, a lost connection) leaves the bookmark with no tags, violating "a failure leaves the old tags in place". Require: validate with `Tags.normalize` first, then delete and insert in one transaction. Also: what happens for an unknown id? The plan should return empty so the handler can send 404.
2. **PATCH is scope creep.** The spec lists single-tag add and remove as out of scope. Remove it.
3. **"I'll update the existing tests that check tags" is a red flag.** Replacing tags shouldn't change any existing behavior, so no existing assertion should need to change. If one does, the agent should stop and explain. Also, the test list from the spec's "done when" should be in the plan explicitly, including "invalid tag leaves old tags unchanged".
4. **The refactor doesn't belong here.** It may be a good idea, but it's a design change mixed into a feature, and it would make the diff much harder to review ([Refactors](info:refactors)). Separate pull request, separate decision.

A message back:

```text
Changes:
1. setTags: validate first, then DELETE + INSERT in one transaction; return
   empty for an unknown id. Add a test that an invalid tag leaves old tags.
2. Drop PATCH; it's out of scope.
3. No existing test assertions should change. If one seems to need it, stop
   and tell me why. List the new tests from the spec's "done when".
4. No refactor of BookmarksHandler in this change.
Update the plan; still no code.
```
