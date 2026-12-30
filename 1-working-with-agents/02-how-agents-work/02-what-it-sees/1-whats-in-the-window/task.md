importance: 4

---

# What's in the window?

In the bookmarks repo, measure how big the code is:

```bash
wc -c src/bookmarks/*.java test/bookmarks/*.java *.sh schema.sql
```

Using roughly four characters per token, estimate how many tokens the whole repo would take in the context. Then run `./test.sh` with one check deliberately failing, and estimate the size of that output.

Which is the bigger risk to a long session in this repo: reading the code, or command output? What would change in a repo with 2,000 files?
