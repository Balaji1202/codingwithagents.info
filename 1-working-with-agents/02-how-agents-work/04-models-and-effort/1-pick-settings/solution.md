1. **Smaller, low.** A mechanical move with an exact check: it compiles and the tests pass.
2. **Larger, high.** An intermittent failure needs hypotheses. (A plausible one: two inserts in the same microsecond get the same `created_at`; the `id DESC` tie-breaker should handle it, so the cause is elsewhere, and finding it takes reasoning, not typing.)
3. **Larger, high.** Planning touches several files and decisions: a join table or an array column, how to query by tag, what the endpoints look like. A better plan saves more time than the setting costs.
4. **Either, low to medium.** Small and well-defined, but "without the query string" needs a moment's care with `URI`. A fast setting is fine if you review it.

There's no single right answer; what matters is the reasoning: judgment-heavy tasks get the strong setting, mechanical ones the fast one.
