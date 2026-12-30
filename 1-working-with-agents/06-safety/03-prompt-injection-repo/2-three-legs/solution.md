A typical setup after this chapter's earlier tasks:

1. **Private data: narrowed.** The agent uses the `bookmarks_agent` role, `.env` is denied, and the agent starts from a shell with a small environment. Remaining: the source code itself (low value here) and anything else in the home folder if there's no sandbox.
2. **Untrusted content: sometimes present.** Mostly you write the briefs, but the agent may fetch documentation pages or read a library's source. Narrow it by doing research in a separate session, and by summarizing issues yourself.
3. **Sending out: present.** Without a sandbox, any command can reach any host. This is usually the easiest leg to narrow: a sandbox that allows only the model provider (and the package registry when needed), or approvals for every command that uses the network.

A good change for this week is often the third: turn on your agent's sandbox with restricted network access, then run `./test.sh` and a normal task to confirm nothing you need broke. Because the bookmarks build downloads its driver only once and checks its checksum, a restricted network doesn't get in the way after the first build.
