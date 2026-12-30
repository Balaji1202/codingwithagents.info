importance: 3

---

# A stricter verify

The `verify` function in this article accepts a characterization test with a single trivial check. Extend it so a result also fails if the new test file has fewer than five `Check.` calls, or if it contains `Check.isTrue(true`.

Then test your `verify` on a hand-made bad result before trusting it.
