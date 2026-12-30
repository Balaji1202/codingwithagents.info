Build the `tsquery` from the user's words yourself, and use `to_tsquery` instead of `websearch_to_tsquery`:

```java
/** "postgres index" -> "postgres:* & index:*": every word, as a prefix, ANDed. */
static String prefixQuery(String query) {
    String words = Arrays.stream(query.split("[^\\p{L}\\p{N}]+"))
            .filter(w -> !w.isEmpty())
            .map(w -> w + ":*")
            .collect(Collectors.joining(" & "));
    if (words.isEmpty()) throw new IllegalArgumentException("q has no words");
    return words;
}
```

In `search`, after the blank check, `query = prefixQuery(query);`, and in the SQL, `to_tsquery('english', ?) AS q`. (Imports: `java.util.Arrays` and `java.util.stream.Collectors`.)

Splitting on anything that isn't a letter or digit matters: it removes every character with a meaning in `to_tsquery` syntax (`&`, `|`, `!`, `:`, parentheses, quotes), so user input can't produce a syntax error or an unintended query. The value is still passed as a parameter, as always.

A test:

```java
Check.equal(List.of(fts, gin), store.search("postgres", null, 10), "prefix: postgres finds PostgreSQL");
```

With this change, the new check passes, and so do most old ones. The exclusion check fails: `index -gin` becomes `index:* & gin:*`, which finds the GIN page instead of excluding it. The phrase check still passes, but only by luck: `"full text"` becomes `full:* & text:*`, which happens to find the same page without checking that the words are adjacent. Both checks describe syntax the new query no longer supports, so they have to be removed or rewritten. That's the cost:

- **No phrases, `-` or `or`.** `websearch_to_tsquery` understood them; the word splitter throws the syntax away. You could parse them yourself, but that's a small query language to maintain.
- **Prefixes can over-match.** `java:*` also matches `javascript`. For a personal bookmark list that's often fine; for some searches it's noise.
- **Ranking is a little different**, since prefix matches count as matches.

Stop words still behave: `to_tsquery('english', 'the:* & index:*')` reduces to `'index':*`, so "the index" works.

Whether it's worth it is a product decision, which is why the original spec chose `websearch_to_tsquery` and documented the limitation. A middle ground some search boxes use: keep `websearch_to_tsquery`, and only if it returns nothing, retry with the prefix query.
