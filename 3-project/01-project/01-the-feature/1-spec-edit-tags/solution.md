One good spec:

```markdown
# Edit a bookmark's tags

## Behavior
- PUT /bookmarks/{id}/tags with body {"tags": ["java", "jdbc"]} replaces the
  bookmark's tags with exactly this list. An empty list removes all tags.
- Same tag rules as POST /bookmarks (Tags.normalize). Invalid: 400.
- Unknown id: 404. Body that isn't {"tags": [...]}: 400.
- Response: 200 with the full bookmark, tags sorted.
- The replacement is atomic: a failure leaves the old tags in place.

## Examples
PUT /bookmarks/3/tags {"tags": ["Postgres", "GIN"]}
-> 200 {"id":3, ..., "tags":["gin","postgres"], ...}
PUT /bookmarks/3/tags {"tags": []}          -> 200 {..., "tags":[], ...}
PUT /bookmarks/999/tags {"tags": ["x"]}     -> 404 {"error":"not found"}
PUT /bookmarks/3/tags {"tags": "java"}      -> 400 {"error":"tags must be an array of strings"}

## Out of scope
Adding or removing single tags (PATCH semantics), renaming a tag everywhere,
editing the title or URL.

## Done when
- The examples work against a running server.
- Tests: replace, clear, invalid tag leaves old tags unchanged, unknown id,
  wrong body shape, tags visible in GET and in search's tag filter afterwards.
- ./test.sh passes; no existing test assertions changed; no new dependencies.
```

Core vs. scaffolding:

- **Core:** the replace semantics and atomicity (delete old tags and insert new ones in one transaction, with validation *before* deleting anything). That's where a subtle mistake loses a user's tags.
- **Small core:** choosing `PUT` with replace semantics over `PATCH` add/remove. A design decision, made in the spec.
- **Scaffolding:** routing `/bookmarks/{id}/tags`, parsing the body, the response.

Why it's good: "replace" is defined precisely (including the empty list), the failure case "invalid tag leaves old tags unchanged" makes atomicity testable, and the out-of-scope list prevents the natural scope creep toward per-tag add and remove.
