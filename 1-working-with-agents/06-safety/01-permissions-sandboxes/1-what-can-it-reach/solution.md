A typical developer machine turns up something like:

```text
~/.ssh: id_ed25519, id_ed25519.pub, known_hosts, config
~/.aws: credentials, config
~/.config: gh (GitHub CLI login), gcloud, ...
git remote: origin  git@github.com:you/bookmarks.git (push access)
docker: se-postgres, plus containers from other projects
env: PGPASSWORD, GITHUB_TOKEN, OPENAI_API_KEY, AWS_PROFILE, ...
```

Not needed for any bookmarks task: the SSH private key, the cloud credentials, the GitHub CLI login and `GITHUB_TOKEN`, push access, other projects' containers, and API keys for other services.

The three most worth putting out of reach usually are:

1. **Cloud credentials** (`~/.aws`, `gcloud`): they reach real infrastructure and real bills.
2. **Git push credentials and tokens** (`~/.ssh`, `gh`, `GITHUB_TOKEN`): they can publish code and rewrite shared history.
3. **Tokens in environment variables**: every command inherits them, and a single `env` puts them all into the context.

Notice the last one. Starting the agent from a shell with a minimal environment, rather than your everyday shell with every token exported, is one of the cheapest improvements you can make.
