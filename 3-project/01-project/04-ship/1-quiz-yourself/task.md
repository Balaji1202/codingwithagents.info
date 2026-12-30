importance: 5

---

# Answer the quiz

Answer the four questions from "And what did you learn?" without notes, then check each answer by running a query in `psql` against your bookmarks database.

1. What does `to_tsvector('english', 'Use the index, Luke: SQL indexing explained')` return, and why are "index" and "indexing" one lexeme?
2. Why must the document and the query use the same text-search configuration?
3. What do weights `A` and `C` do in `ts_rank`, and why does the order need `id` after `created_at`?
4. Why would `plainto_tsquery` have been a worse choice than `websearch_to_tsquery` here, and when would OR semantics be better?
