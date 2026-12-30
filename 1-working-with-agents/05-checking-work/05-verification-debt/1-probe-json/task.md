importance: 4

---

# Probe Json.java

Treat `Json.java` in your bookmarks repo as code nobody understood. Without running anything, write your answers to these questions, from reading the code:

1. What does `parseObject` return for `{"url": "a", "url": "b"}`?
2. What happens with a trailing comma: `{"url": "a",}`?
3. What does it return for `{"n": 1e2}`?
4. Is `{"title": "Caf\u00e9"}` (with a `\u` escape in the JSON text) decoded correctly?
5. What happens with `{"title": "x"}` followed by a newline?

Then check each answer by adding a check to `JsonTest` and running it. Keep the checks that pin down behavior you want.
