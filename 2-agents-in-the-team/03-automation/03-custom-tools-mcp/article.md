deep: true

---

# Giving agents your own tools

This deep dive builds on [Permissions, approvals and sandboxes](info:permissions-sandboxes) and [Project context files](info:context-files), and uses MCP, which [aiengineering.info](https://balaji1202.github.io/aiengineering.info/mcp.html) teaches. It's optional: you can skip it and come back when you notice an agent repeatedly improvising the same command in your project.

While debugging in the bookmarks repo, an agent decides the test data is in a confusing state. It doesn't know how your database is set up, so it improvises: it guesses a `psql` command, finds `psql` isn't installed on your machine, tries `docker exec` with a guessed container name, and finally runs `DROP DATABASE bookmarks` in the right container. That worked. It could as easily have dropped the wrong database, or stopped and asked you three times.

An agent comes with general tools: read files, edit files, run shell commands. Everything specific to your project, it has to work out each time from what it can see. A **project-specific tool** turns that improvisation into one known, safe action: "reset the dev database" with guards built in. This article builds one twice, first as a script, then as a small MCP server, and shows where each fits.

## Level 1: a script and one line in the context file

The simplest project tool is a script in the repo plus a sentence telling the agent it exists. Here's `scripts/reset-dev-db.sh`:

```bash
#!/usr/bin/env bash
# Drops and recreates a local bookmarks database, then loads schema.sql and seed.sql.
# Usage: scripts/reset-dev-db.sh [bookmarks | bookmarks_test...]
set -euo pipefail
cd "$(dirname "$0")/.."

DB=${1:-bookmarks}
CONTAINER=${PG_CONTAINER:-se-postgres}

# Guard 1: only databases this project owns.
if [[ ! "$DB" =~ ^bookmarks(_test[a-z0-9_]*)?$ ]]; then
    echo "refusing: '$DB' is not a bookmarks dev or test database" >&2
    exit 2
fi
# Guard 2: only a container on this machine.
if ! docker inspect "$CONTAINER" >/dev/null 2>&1; then
    echo "refusing: no local container named '$CONTAINER'" >&2
    exit 2
fi

psql() { docker exec -i "$CONTAINER" psql -U postgres -v ON_ERROR_STOP=1 -q "$@"; }

psql -c "DROP DATABASE IF EXISTS $DB WITH (FORCE)"
psql -c "CREATE DATABASE $DB"
psql -d "$DB" < schema.sql
psql -d "$DB" < seed.sql
echo "reset $DB: $(psql -d "$DB" -tA -c 'SELECT count(*) FROM bookmarks') bookmarks"
```

`seed.sql` inserts four sample bookmarks, including one with a mixed-case path, the kind of row that's useful when debugging URL normalization. Running it:

```bash
scripts/reset-dev-db.sh
scripts/reset-dev-db.sh bookmarks_test
scripts/reset-dev-db.sh postgres
```

```
reset bookmarks: 4 bookmarks
reset bookmarks_test: 4 bookmarks
refusing: 'postgres' is not a bookmarks dev or test database
```

Two things make this a good tool rather than just a script:

- **It encodes knowledge the agent doesn't have:** the container name, that `psql` runs inside it, the schema and seed files, the order.
- **It has guards.** It refuses any database name that isn't one of the project's, and any container that doesn't exist locally. The agent can call it freely; the worst it can do is reset dev data, which is what it's for.

Then tell the agent about it, in the context file ([Project context files](info:context-files)):

```markdown
## Database
- To reset the dev or test database to a known state, run
  `scripts/reset-dev-db.sh` (dev) or `scripts/reset-dev-db.sh bookmarks_test`.
  Never run DROP, TRUNCATE or DELETE yourself.
```

That's often all you need. Scripts work with every agent tool, are easy to review, and humans use them too.

```smart header="Allow the script, not the shell"
Most agent tools let you approve specific commands without approving everything. Allowing `scripts/reset-dev-db.sh` while still requiring approval for other shell commands gives the agent the action you designed and nothing broader. [Permissions, approvals and sandboxes](info:permissions-sandboxes) covers how.
```

## Level 2: an MCP server

The **Model Context Protocol** (MCP) is a standard way for an AI application to discover and call tools that live in a separate program, called an MCP server. [aiengineering.info's MCP article](https://balaji1202.github.io/aiengineering.info/mcp.html) explains the protocol, and [Building an MCP server](https://balaji1202.github.io/aiengineering.info/mcp-server.html) builds one step by step. Here we only need the idea: the server declares tools with names, descriptions and typed inputs; the agent sees them next to its built-in tools and can call them.

Why wrap a script in a server, when a script already works?

- **The agent finds it without being told.** An MCP tool's description is in the agent's tool list every session, rather than depending on a line in the context file that the agent may or may not act on.
- **Typed inputs.** The server validates arguments before anything runs. A misspelled database name is rejected with a clear message, not passed to a shell.
- **Structured results** the agent can read reliably, instead of parsing terminal output.
- **Per-tool permissions.** Many agent tools let you allow or deny each MCP tool separately, which is cleaner than matching shell command patterns.
- **One server, many agents.** Any agent tool that speaks MCP can use the same server.

The costs: another program to maintain, a runtime (here Node), and a bit of setup per developer. For one script, the context-file line is usually enough. When you have several project tools, or tools that need typed inputs, a server starts to pay off.

### The server

Here's `tools/mcp/bookmarks-dev.ts`. It's TypeScript because the official MCP SDK used by aiengineering.info is TypeScript; servers can be written in many languages, including Java. It has its own `package.json` in `tools/mcp/` with `@modelcontextprotocol/server`, `pg` and `zod`.

```ts
// An MCP server that gives a coding agent two project-specific tools:
// reset the local dev database, and look up rows in it.
import { execFile } from "node:child_process";
import { promisify } from "node:util";
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import pg from "pg";
import * as z from "zod";

const run = promisify(execFile);
const REPO = new URL("../..", import.meta.url).pathname;   // this file lives in tools/mcp/
const MAX_ROWS = 50;

export function createServer(): McpServer {
  const server = new McpServer({ name: "bookmarks-dev", version: "1.0.0" });

  server.registerTool(
    "reset_dev_database",
    {
      title: "Reset dev database",
      description:
        "Drop and recreate a LOCAL bookmarks database, then load schema.sql and seed.sql " +
        "(4 sample bookmarks). Use it when the dev or test data is in a confusing state, " +
        "or before reproducing a bug from a known starting point. Deletes all data in that database.",
      inputSchema: z.object({
        database: z.enum(["bookmarks", "bookmarks_test"]).describe("Which local database to reset"),
      }),
      annotations: { destructiveHint: true, idempotentHint: true },
    },
    async ({ database }) => {
      try {
        const { stdout } = await run("scripts/reset-dev-db.sh", [database], { cwd: REPO, timeout: 60_000 });
        return { content: [{ type: "text", text: stdout.trim() }] };
      } catch (err) {
        const stderr = (err as { stderr?: string }).stderr ?? String(err);
        return { isError: true, content: [{ type: "text", text: `Reset failed: ${stderr.trim()}` }] };
      }
    },
  );

  server.registerTool(
    "find_dev_bookmarks",
    {
      title: "Find bookmarks in the dev database",
      description:
        "Look up rows in the LOCAL bookmarks dev database, newest first, to see what the data " +
        "really looks like (including normalized_url) instead of guessing. Read-only.",
      inputSchema: z.object({
        urlContains: z.string().max(200).optional().describe("Only rows whose url contains this text"),
        limit: z.number().int().min(1).max(MAX_ROWS).default(10),
      }),
      annotations: { readOnlyHint: true },
    },
    async ({ urlContains, limit }) => {
      const client = new pg.Client({
        host: "127.0.0.1",
        port: Number(process.env.PGPORT ?? 5432),
        user: "postgres",
        password: process.env.PGPASSWORD,
        database: "bookmarks",
      });
      try {
        await client.connect();
        await client.query("BEGIN READ ONLY");
        const result = await client.query(
          `SELECT id, url, normalized_url, title, created_at FROM bookmarks
           WHERE $1::text IS NULL OR url ILIKE '%' || $1 || '%'
           ORDER BY created_at DESC, id DESC LIMIT $2`,
          [urlContains ?? null, limit],
        );
        return { content: [{ type: "text", text: JSON.stringify(result.rows, null, 2) }] };
      } catch (err) {
        return { isError: true, content: [{ type: "text", text: `Query failed: ${(err as Error).message}` }] };
      } finally {
        await client.end().catch(() => {});
      }
    },
  );

  return server;
}

if (import.meta.main) {
  serveStdio(createServer);
  console.error("bookmarks-dev MCP server running on stdio");   // stderr, never stdout
}
```

The parts that matter for a coding agent:

- **`reset_dev_database` reuses the script.** The guards live in one place, and humans and agents run the same code. The server adds a typed input: only `bookmarks` or `bookmarks_test` can even be requested.
- **Descriptions say when to use the tool**, not only what it does, and say plainly that the reset deletes data. The agent reads them to decide whether to call the tool.
- **Errors are results, not crashes.** A failed reset returns `isError: true` with the script's message ("refusing: no local container named 'se-postgres'"), which the agent can act on, for example by telling you the container isn't running.
- **`find_dev_bookmarks` is narrow.** It answers one kind of question ("what's in the table for this URL?") with a parameterized query, a row limit and a read-only transaction.

The annotations (`destructiveHint`, `readOnlyHint`) tell the agent tool how to treat each tool, for example whether to ask before calling it. They're hints. Whether a call needs your approval is decided by your tool's permission settings, so set those too.

### Trying it

Like any stdio MCP server, it can be tested by piping in one JSON-RPC request. Here's the read-only tool, called with a filter (the `_meta` fields follow the protocol version the SDK implements; [Building an MCP server](https://balaji1202.github.io/aiengineering.info/mcp-server.html) explains them). The `sleep` keeps stdin open while the query runs; see the warning below.

```bash
(echo '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"find_dev_bookmarks","arguments":{"urlContains":"postgresql","limit":5},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'; sleep 3) \
  | node tools/mcp/bookmarks-dev.ts
```

The result's text content, unescaped:

```json
[
  {
    "id": "2",
    "url": "https://www.postgresql.org/docs/current/gin.html",
    "normalized_url": "https://www.postgresql.org/docs/current/gin.html",
    "title": "GIN indexes",
    "created_at": "2026-12-30T06:44:58.328Z"
  }
]
```

(`id` comes back as a string because `pg` returns Postgres `bigint` values as strings, to avoid losing precision in JavaScript numbers.)

```warn header="Keep stdin open for async tools"
When you pipe a single request with a plain `echo`, stdin closes immediately and the server may exit before an async handler (a database query, a script) finishes, so you see no output at all. That's why the command above adds `sleep 3`. A real MCP client keeps the connection open, so this only affects quick tests like this one.
```

## Why not a general SQL tool?

The obvious first version of the read-only tool is "run any SQL the agent writes, inside `BEGIN READ ONLY`". It's flexible, and it looks safe. An early version of this server did exactly that:

```ts
await client.query("BEGIN READ ONLY");
const result = await client.query(sql);   // sql comes from the agent
```

A plain `DELETE FROM bookmarks` is rejected, as hoped:

```text
Query failed: cannot execute DELETE in a read-only transaction
```

But the Postgres client sends a query string without parameters as-is, and Postgres runs every statement in it. So this input:

```sql
COMMIT; DELETE FROM bookmarks WHERE id = 4
```

ends the read-only transaction, then deletes a row in autocommit mode. Running it against the dev database, the tool reported an error (the client returned an array of results, which the code didn't expect):

```text
Query failed: Cannot read properties of undefined (reading 'slice')
```

and the table went from four rows to three. The tool said it failed; the delete had succeeded.

Nobody needs to be malicious for this to matter. An agent "cleaning up" test data, or one following instructions it read in an issue ([Prompt injection through the repo](info:prompt-injection-repo)), only needs to send one string with two statements. The lesson is the same one [aiengineering.info's least privilege](https://balaji1202.github.io/aiengineering.info/least-privilege.html) teaches for any agent: **the limit is what the tool can do, not what it's meant to do.** If you want a general query tool, connect as a database role that can only `SELECT`, so the database itself enforces the limit. Otherwise, prefer narrow tools with parameters, like `find_dev_bookmarks`.

## Connecting it to an agent

MCP servers are registered per project or per user, depending on the tool. For a project tool, per-project configuration checked into the repo means every developer's agent gets the same tools.

```smart header="Today's tools"
Claude Code reads project MCP servers from a `.mcp.json` file in the repo root, with a top-level `mcpServers` object keyed by server name; for a local server, each entry has a `command` and `args`, here `"command": "node", "args": ["tools/mcp/bookmarks-dev.ts"]`. You can also add one from the command line with `claude mcp add`, choosing project scope. Cursor, VS Code with GitHub Copilot, Codex CLI and other agents support MCP servers too, each with its own configuration file; the server itself doesn't change. When a project server is first used, most tools ask each developer to approve it, which is a good moment to read what it does.
```

## Designing tools for coding agents

The same principles as for any agent tool ([tool design](https://balaji1202.github.io/aiengineering.info/tool-design.html) in aiengineering.info), with a coding-agent slant:

- **Wrap what the agent keeps improvising.** Watch your sessions. If the agent repeatedly works out how to run one test class, reset data, or start the server on a free port, that's a tool waiting to be written.
- **Narrow beats general.** "Reset the dev database" and "find bookmarks by URL" are safer and easier for the agent to use correctly than "run SQL" or "run any docker command".
- **Separate reading from changing.** Read-only tools can usually be allowed without approval; changing tools get guards and, where it matters, your approval.
- **Guard inside the tool.** The script refuses non-project databases no matter who calls it. Don't rely on the description to keep the agent away from danger.
- **Return what the agent needs to act.** Short results, clear errors with a next step, and limits on size so a big table doesn't flood the context.
- **Version it with the code.** Tools live in the repo, change in pull requests, and are reviewed like any other code. Treat third-party MCP servers like dependencies ([Dependencies](info:dependencies)): read what they do before you install them, because they run with your permissions.

## Summary

- A project-specific tool turns something the agent would improvise into one known, guarded action.
- Start with a script and a line in the context file; it works with every agent and with humans.
- Move to an MCP server when you want discoverability, typed inputs, structured results and per-tool permissions, or several tools across agent products.
- Put guards in the tool itself, write descriptions that say when to use it, and return errors the agent can act on.
- Prefer narrow, parameterized tools to general ones: a "read-only" SQL tool that accepts any string can be escaped with one extra statement.
- Keep tools in the repo, reviewed like code, and treat third-party servers like dependencies.
