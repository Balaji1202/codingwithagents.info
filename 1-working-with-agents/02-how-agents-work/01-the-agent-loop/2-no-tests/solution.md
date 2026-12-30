Without tests, a likely loop is: search for `normalize`, read `Urls.java`, edit it, perhaps run `./build.sh` (if a build exists) to check it compiles, then answer "Done: trailing slashes are now removed except for the root."

The compile step is the only feedback. It catches typos and type errors, not wrong behavior. Nothing checked `https://example.com/` (should stay as is), `https://example.com/docs/` (should lose the slash), or `https://example.com/docs/?a=1` (the slash is before the query). You'd have to try those yourself, after the agent had already declared victory.

The cheap fix is a handful of checks the agent can run: the `UrlsTest` class with its `Check` helper, and a command that runs it. Even better, write those checks *before* the change, so the loop can run them and see red, then green. [Tests as guardrails](info:tests-as-guardrails) is about exactly that.
