importance: 4

---

# What can it reach?

Make an inventory of what a command run from your bookmarks repo could reach on your machine. Without an agent, check:

```bash
ls ~/.ssh ~/.aws ~/.config 2>/dev/null
git remote -v
docker ps --format '{{.Names}}'
env | cut -d= -f1 | sort
```

Write down each item an agent session could reach but the bookmarks tasks don't need. Mark the three you'd most want to put out of reach.
