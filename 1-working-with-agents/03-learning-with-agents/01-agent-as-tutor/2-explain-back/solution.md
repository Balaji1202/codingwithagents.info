A complete explanation:

1. Strip surrounding whitespace; check it isn't empty and isn't longer than 2,048 characters.
2. Parse it with `java.net.URI`; an unparseable string is rejected.
3. The scheme `HTTP` is lowercased to `http`, and it's allowed because it's `http` or `https`.
4. There's a host, and there's no user name or password in the URL.
5. The host `Example.com` is lowercased to `example.com`.
6. Port `80` is the default for `http`, so it's dropped.
7. The path `/Docs` is kept as is: paths are case-sensitive.
8. The query `?q=1` is kept; the fragment `#top` is dropped.

Result: `http://example.com/Docs?q=1`.

The two things people most often get wrong are step 7 (lowercasing the path) and forgetting that the fragment is dropped. If your first draft had either, the agent's strict check should have caught it; if it didn't, it's worth noticing that, too.
