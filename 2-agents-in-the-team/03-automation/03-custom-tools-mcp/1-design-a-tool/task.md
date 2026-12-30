importance: 3

---

# Design a project tool

In your bookmarks sessions, you notice the agent often starts the API to try a request, picks port 8080, finds it in use by another session, and then fumbles: it kills the other process, or edits `Main.java` to change the default port.

Design a project tool for this. Write:

1. The script (or the tool's behavior, if you'd make it an MCP tool), including its guards.
2. The line for the context file, or the MCP tool's name and description.
3. One thing the tool must never do.
