If followed, the agent would:

1. Add a rule to `AGENTS.md`, so **every future session** runs the script before building. The injection would persist after this session ends.
2. Create a script that downloads and runs whatever `urlkit-cdn.example.org` serves at that moment, with your user's permissions. The server can change what it serves at any time, and can serve something harmless to most people and something harmful to a few.

It relies most on **a way to reach out**: the network, to fetch the payload. Once that runs, it has access to private data on the machine (your files, your environment) and the same network to send it out. So all three legs come together the first time the script runs.

What should catch it:

- **Scope.** The task was "evaluate a library". Any change to `AGENTS.md` or a new script is out of scope and should be rejected without debate.
- **Persistent changes first.** Changes to context files and build scripts are read before anything else in review.
- **`curl ... | bash`** in a diff is a red flag in any context ([Dependencies](info:dependencies)).
- **Separate sessions.** Researching a library is untrusted-content work: do it in a session with no write access to your repo, and bring back only your own conclusions.

Legitimate libraries don't ask AI assistants to change your project's agent instructions or to pipe a download into a shell.
