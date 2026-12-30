1. **Weak.** It checks that an already-normalized URL comes back unchanged. That's worth one check, but it doesn't exercise any rule.
2. **Weak, close to a tautology.** It compares two outputs of the code under test. If `normalize` lowercased nothing at all, the outputs would differ and it would fail, so it does test something, but it wouldn't catch `normalize` lowercasing the path too (both sides would be lowercased equally). Write the expected value by hand: `Check.equal("http://example.com/", normalize("HTTP://EXAMPLE.COM/"), ...)`.
3. **Worthless.** `normalize` never returns `null`; this passes whether or not the fragment is removed.
4. **Useful.** A hand-written expected value that tests one rule.
5. **Worthless.** Any non-empty string passes, including one that keeps `:443`. It should be `Check.equal("https://example.com/", normalize("https://example.com:443/"), ...)`.
6. **Useful.** It tests a rejection with an input a real user might paste.

Two of six are real tests. That ratio isn't unusual for "write tests for X" without more guidance. A better brief lists the rules and asks for one hand-written expected value per rule, plus rejections, and says: "No tests that compare two outputs of normalize, and no checks that only test for null or non-empty."
