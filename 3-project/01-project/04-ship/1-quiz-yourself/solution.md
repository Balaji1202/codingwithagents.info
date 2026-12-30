1. Run it:

```sql
SELECT to_tsvector('english', 'Use the index, Luke: SQL indexing explained');
```

```
'explain':7 'index':3,6 'luke':4 'sql':5 'use':1
```

Stop words ("the") are dropped, words are lowercased, and the English stemmer reduces "index" and "indexing" (and "indexes") to the same lexeme `index`, which appears at positions 3 and 6. "explained" becomes `explain`. Stemming is what makes "searching" find "search".

2. Matching compares lexemes, not words. If the URL is indexed with `'simple'` (no stemming), it contains `docs`; a query processed with `'english'` looks for `doc`. They never match. You saw this as two failing tests in [Build it](info:build). Using one configuration for both sides keeps the transformations identical.

3. `setweight` labels lexemes `A` (title) or `C` (URL), and `ts_rank` multiplies matches by a weight per label; by default `A` counts much more than `C`. So a title match outranks a URL-only match. The ordering then needs a total order for ties: equal rank falls back to `created_at`, and two bookmarks can share a `created_at` (same transaction, or same microsecond), so `id` makes the order fully determined. Without it, tests and clients can see results in a different order from run to run.

4. `plainto_tsquery` ANDs the words but ignores quotes, `-` and `or`, so users can't express phrases or exclusions; `websearch_to_tsquery` gives the same AND default plus that syntax, safely, without syntax errors on odd input. OR semantics are better when queries are long and natural ("how do I make my postgres queries faster") over long documents, where requiring every word usually finds nothing; there, matching any word and letting ranking sort the results works better. [systemsengineering.info's full-text search](https://balaji1202.github.io/systemsengineering.info/full-text-search.html) calls this the AND trap.

If you needed the article for more than one of these, ask the agent to quiz you on that topic once more in a week, without notes. Spaced recall is what turns a project into something you remember.
