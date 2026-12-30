One good design, as a script, `scripts/start-dev-server.sh`:

```bash
#!/usr/bin/env bash
# Starts the API on a free port in the background and prints the URL.
# Usage: scripts/start-dev-server.sh   (stop it with: kill $(cat out/server.pid))
set -euo pipefail
cd "$(dirname "$0")/.."

./build.sh
port=$(python3 -c 'import socket; s=socket.socket(); s.bind(("127.0.0.1", 0)); print(s.getsockname()[1])')
PORT=$port java -cp "out:lib/*" bookmarks.Main > out/server.log 2>&1 &
echo $! > out/server.pid

for _ in $(seq 1 20); do
    if curl -s -o /dev/null "http://127.0.0.1:$port/bookmarks"; then
        echo "http://127.0.0.1:$port"
        exit 0
    fi
    sleep 0.5
done
echo "server did not start; see out/server.log" >&2
exit 1
```

It asks the OS for a free port (binding to port 0), starts the server with `PORT`, which `Main` already reads, records the process id so the *same* session can stop *its* server, waits until the server answers, and prints the URL. (A tiny race between closing the probe socket and the server binding is acceptable for a dev tool.)

The context-file line:

```markdown
- To try the API, run `scripts/start-dev-server.sh`; it prints the URL to use.
  Stop it with `kill $(cat out/server.pid)`. Never kill processes you didn't start,
  and don't change the default port in Main.java.
```

As an MCP tool, it would be `start_dev_server` with no inputs, description "Build and start the bookmarks API on a free local port; returns its URL. Use it whenever you need to send HTTP requests to the API," plus a `stop_dev_server` tool that stops only the server it started.

What it must never do: kill or reuse a process it didn't start. "Port 8080 is busy" means another session (or you) is using it; taking it over breaks someone else's work. The tool sidesteps the conflict instead of resolving it by force.
