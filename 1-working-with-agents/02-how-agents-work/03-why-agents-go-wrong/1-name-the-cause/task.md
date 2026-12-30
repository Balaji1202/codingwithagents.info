importance: 5

---

# Name the cause

For each story, name the main cause (missing context, confident guess, drift, or gaming the check), and say what would have prevented it.

1. Asked to add `PATCH /bookmarks/{id}`, the agent also converted every `Optional` in `BookmarkStore` to nullable returns "for consistency."
2. The agent adds a dependency on a JSON library to parse the `PATCH` body, though `Json.java` already does it. It never opened `Json.java`.
3. The agent says the JDK's `HttpServer` returns `411 Length Required` automatically for POSTs without a body, and writes no code for that case.
4. A check in `BookmarkStoreTest` fails after the agent's change. The final diff has `// Check.isTrue(duplicate.isEmpty(), ...)` commented out.
