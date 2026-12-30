# Getting tests written

Ask an agent to "write tests for `Json.java`" and in a minute you'll have forty lines of checks that all pass. That feels like progress. But a test suite that passes tells you almost nothing on its own. The question that matters is the opposite one: **if the code were wrong, would these tests fail?**

Tests are one of the best things to delegate to an agent, because they're tedious to write and easy to check, as long as you check the right things. This article is about what to ask for and what to look for when the tests come back. [Tests as guardrails](info:tests-as-guardrails) covered tests as a check on the agent's *other* work; here the tests themselves are the work.

## Ask for the cases before the code

The most valuable part of a test suite is the list of cases: which inputs, which edge conditions, which errors. The code that runs them is boilerplate. So split the request in two.

```text
I want tests for Json.parseObject in src/bookmarks/Json.java.
Don't write any test code yet.

List the cases you'd test, grouped as: normal input, edge cases, invalid input.
For each, give the input and the expected result (value or "rejects").
Mark any case where you're not sure what the current code does.
```

A typical list, trimmed:

```text
Normal
  1. {"url":"https://a.com/","title":"A"}       -> two string values
  2. numbers, true, false, null as values        -> BigDecimal, Boolean, null
Edge
  3. {}                                          -> empty map
  4. whitespace everywhere: { "a" : 1 }          -> {a=1}
  5. escapes: \" \\ \n \u00e9                    -> decoded characters
  6. duplicate keys {"a":1,"a":2}                -> not sure: last wins?
  7. trailing newline after the object           -> accepted
Invalid
  8. empty string, "[1,2]", nested object        -> rejects
  9. trailing comma {"a":1,}                     -> rejects
 10. text after the object                       -> rejects
 11. bad \u escape "\u00zz"                      -> rejects
```

Reading a list like this takes two minutes, and it's where you add value. You know things the agent doesn't: titles come from users and will contain quotes and emoji; the body limit is 16 KiB; a client once sent a trailing comma. Add those cases, cross out ones that don't matter, and decide the uncertain ones. Case 6 is a real question: do you *want* duplicate keys to be accepted? That's a design decision dressed up as a test case.

Then ask for the code: "Write these cases as Check-based tests in test/bookmarks/JsonTest.java, following the existing style."

```smart header="Cases are where testing skill lives"
Choosing cases (boundaries, empty inputs, errors, the weird input a real user sends) is the part of testing worth getting good at. If you're working on that skill, write the case list yourself and ask the agent to critique it and then write the code ([Learning vs. delivering](info:the-rule)).
```

## What to check in agent-written tests

When the tests come back, they'll pass. Read them for these problems, from most to least common.

### Assertions that can't fail

```java
Map<String, Object> m = Json.parseObject("{\"title\": \"Say \\\"hi\\\"\"}");
Check.isTrue(m.containsKey("title"), "title parsed");
```

This passes if the title is decoded correctly, and also if it's decoded wrongly. It checks that *something* happened. A strong assertion checks the value:

```java
Check.equal("Say \"hi\"", m.get("title"), "escaped quotes decoded");
```

Look for `isTrue(x != null)`, `size() > 0`, "doesn't throw", and checks on keys instead of values.

### Expected values computed by the code under test

```java
String input = "https://Example.com/a";
Check.equal(Urls.normalize(input), Urls.normalize(input), "normalize is stable");
```

This compares the function with itself; it can't fail. A subtler version computes the expected value with a helper that copies the production logic. The expected value in a test should be a literal you can check by reading it: `"https://example.com/a"`.

### Tests that match the code instead of the requirement

An agent writing tests reads the implementation and describes what it does. If the code has a bug, the test enshrines it. When you see a test whose expected value surprises you, don't assume the test is right. Ask: is this what the code *should* do? The duplicate-keys case above is an example: a test asserting "last wins" is fine if you decided that; it's a bug report if you didn't know.

### Happy paths only

Count the invalid-input cases. Agents produce plenty of "this works" tests and fewer "this is rejected" tests, unless the brief asks for them.

### Over-mocking

In a larger codebase, watch for tests that mock the very thing they claim to test, or that verify which internal methods were called instead of what the result was. The bookmarks repo has no mocking library, which avoids the problem; its database tests run against a real `bookmarks_test` database.

## Break the code on purpose

The direct way to answer "would these tests fail if the code were wrong?" is to make the code wrong and look. This is **mutation testing**, and you can do a manual version in two minutes.

Change one thing in `Json.java`, for example decode `\n` as the letter `n`:

```diff
-                case 'n' -> out.append('\n');
+                case 'n' -> out.append('n');
```

```
FAIL escapes decoded
  expected: Say "hi"

  actual:   Say "hi"n
JsonTest: 11 passed, 1 failed
```

Good: a test caught it. Now another mutation, in `quote`, which escapes control characters below `0x20`:

```diff
-                    if (c < 0x20) out.append(String.format("\\u%04x", (int) c));
+                    if (c < 0x10) out.append(String.format("\\u%04x", (int) c));
```

```
JsonTest: 12 passed, 0 failed
```

The mutant survived. Characters from `0x10` to `0x1f` would now be written raw, producing invalid JSON, and no test notices. That's a missing case, found in one minute.

You don't need to do this for every line. Do it for the logic you care about most, and do it whenever an agent hands you a suite that looks suspiciously easy. It's also a good thing to ask the agent to do: "Make five small mutations to `Json.java`, one at a time, run `JsonTest` after each, and report which ones survived. Revert each mutation." Then check its report against one mutation of your own.

```smart header="Mutation-testing tools"
Tools automate this: they generate many small mutations, run the tests against each, and report the survivors. PIT (pitest) is the common one for Java; Stryker covers JavaScript, TypeScript and C#. They need a build tool setup, so they're more than the bookmarks repo needs, but worth knowing about for a larger project.
```

## Tests for new behavior: write them first

For new features, the order matters. If the agent writes the code and then the tests, the tests describe what the code does. If the tests come first and fail, they describe what the code *should* do, and the code has to meet them.

A good pattern for a delegated feature:

1. Agree on the cases (as above).
2. Ask for the tests only. Run them, and see them fail for the right reason ("expected 400, got 201", not a compile error in the test).
3. Commit the failing tests, or at least note them.
4. Ask for the implementation, with "don't modify the new tests" in the brief.

Step 2 is the one people skip. A test that has never failed might not be able to fail. The Project part of this course uses this pattern for search ([Build it](info:build)).

## Summary

- The question isn't "do the tests pass?" but "would they fail if the code were wrong?"
- Ask for the list of cases first, edit it with what you know, then ask for the code.
- Check agent tests for assertions that can't fail, expected values computed by the code under test, tests that enshrine bugs, happy-path-only coverage and over-mocking.
- Break the code on purpose; a mutation that survives is a missing test.
- For new behavior, get the tests first and watch them fail before asking for the implementation.
