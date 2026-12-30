# Legacy code

The bookmarks API is about to get tags, and the request body will look like this:

```json
{ "url": "https://openjdk.org/jeps/444", "title": "Virtual threads", "tags": ["java", "concurrency"] }
```

The repo's `Json` class can't parse it. Its comment says it reads "one flat object whose values are strings, numbers, booleans or null", and arrays are rejected. So `Json.java` has to change.

Imagine you didn't write `Json.java`, nobody remembers exactly why it behaves as it does, and the API has had clients for a year. That's **legacy code**: code you need to change but don't fully understand, where some unknown part of its current behavior is relied on by someone. Michael Feathers' working definition is shorter: code without tests. In practice, the code an agent wrote last month for a teammate who has since moved on is legacy code too.

The way to change legacy code safely is old and still the best: **first pin down what it does now, then change it**. Agents make the first step much cheaper.

## Characterization tests

A **characterization test** records what the code *actually does*, not what it should do. You feed it inputs and write down the outputs, including the strange ones. It's a snapshot of current behavior, so that when you change the code, any difference you didn't intend shows up as a failing test.

This is different from the tests in [Getting tests written](info:writing-tests). There the question was "what should happen?" Here it's "what happens?", and the answer is allowed to be surprising. Fixing the surprises is a separate step, later, on purpose.

### Ask the agent to explore

Characterizing code is exploratory and tedious, which suits an agent:

```text
I need to extend src/bookmarks/Json.java to accept arrays of strings.
Before any change, I want characterization tests for its current behavior.

1. Write a throwaway program (outside src/ and test/) that runs
   Json.parseObject on a wide range of inputs: valid JSON it should accept,
   valid JSON it rejects, invalid JSON, edge cases (duplicate keys, number
   formats, unicode escapes, whitespace). Print input -> result or exception.
2. Show me the output.
3. Don't change Json.java. Don't fix anything, even if it looks wrong.
   Mark anything surprising.
```

Here's real output from such a probe on the repo's `Json.java`:

```
{"a":1,"a":2}  ->  {a=2}
{"n": 1e3}  ->  {n=1E+3}
{"n": 007}  ->  {n=7}
{"n": 1-2}  ->  IllegalArgumentException: invalid JSON at position 9: bad number
{"n": +5}  ->  IllegalArgumentException: invalid JSON at position 6: unsupported value
{"s":"\ud83d\ude00"}  ->  {s=😀}
{"s":"\u00"}  ->  NumberFormatException: For input string: "00"}" under radix 16
{"s":"\uzzzz"}  ->  NumberFormatException: For input string: "zzzz" under radix 16
{"t": truex}  ->  IllegalArgumentException: invalid JSON at position 11: expected , or }
{"a":1,}  ->  IllegalArgumentException: invalid JSON at position 8: expected "
{"tags": ["java"]}  ->  IllegalArgumentException: invalid JSON at position 9: unsupported value
{ }  ->  {}
```

Several surprises, which is the point of the exercise:

- **Duplicate keys:** the last one wins, silently.
- **Leading zeros:** `007` is accepted as 7, although JSON doesn't allow it.
- **Bad `\u` escapes** throw `NumberFormatException` with a confusing message that includes part of the input (`"00"}"`), instead of the parser's usual "invalid JSON at position N". It's still a subclass of `IllegalArgumentException`, so the API returns a 400, but with that odd message.
- **Arrays** fail with "unsupported value", which is the behavior you're about to change.

None of these is your job right now. Each is a decision for later: fix it, or document it. The job now is to pin them.

### Turn the output into tests

```text
Turn the probe output into checks in a new file test/bookmarks/JsonCharacterizationTest.java,
using Check. One check per line of output. For surprising behavior, put a
comment "// current behavior, not necessarily desired" above the check.
Add it to test.sh. Show me the test run.
```

```java
// current behavior, not necessarily desired
Check.equal(Map.of("a", new BigDecimal("2")), Json.parseObject("{\"a\":1,\"a\":2}"), "duplicate keys: last wins");
// current behavior, not necessarily desired
Check.equal(new BigDecimal("7"), Json.parseObject("{\"n\": 007}").get("n"), "leading zeros accepted");
Check.rejects(() -> Json.parseObject("{\"a\":1,}"), "trailing comma");
Check.rejects(() -> Json.parseObject("{\"tags\": [\"java\"]}"), "arrays rejected");   // about to change
```

Read these as you would any agent-written test, and add one more check: **does every check match the probe output?** An agent turning observations into tests sometimes "corrects" a surprising value to what it thinks the code should return. Then the test fails, or worse, someone fixes the code to match it. Characterization tests describe reality; they should pass on the unchanged code before you change anything.

```warn header="Characterization tests can lock in bugs"
A characterization test that asserts "leading zeros are accepted" will fail when someone fixes leading zeros. That's intended: the failure forces a deliberate decision. But mark such tests clearly (the comment above does that), or a later reader, human or agent, will treat the bug as a requirement.
```

## Now change it

With the current behavior pinned, the change itself is ordinary. Write the tests for the *new* behavior first, as in [Getting tests written](info:writing-tests):

```java
Check.equal(List.of("java", "sql"), Json.parseObject("{\"tags\": [\"java\", \"sql\"]}").get("tags"),
        "array of strings");
Check.equal(List.of(), Json.parseObject("{\"tags\": [ ]}").get("tags"), "empty array");
Check.rejects(() -> Json.parseObject("{\"tags\": [1, 2]}"), "array of numbers");
Check.rejects(() -> Json.parseObject("{\"tags\": [\"a\", [\"b\"]]}"), "nested array");
Check.rejects(() -> Json.parseObject("{\"tags\": [\"a\",]}"), "trailing comma in array");
```

Then brief the change, with the characterization tests as a fence:

```text
Extend Json.parseObject so a value may be an array of strings, returned as
List<String>. Arrays of anything else, nested arrays, and a top-level array
stay rejected.

- The new tests in JsonTest must pass.
- JsonCharacterizationTest must pass unchanged, except the one check marked
  "about to change" (arrays rejected), which you may delete.
- Change nothing else in Json's behavior.
```

When the diff comes back, the characterization tests answer the question you couldn't answer by reading: did anything *else* change? If the duplicate-key or leading-zero checks still pass, they didn't.

The change itself turns out small: one new branch in `value()` and a `stringArray()` method of about fifteen lines that mirrors `object()`. You'll see it in context in [Build it](info:build).

## The general recipe

The same steps work for any legacy code, at any size:

1. **Find the seam.** Identify the narrowest place where you can observe the behavior you'll change: here, `Json.parseObject`. In larger code, this might be an HTTP endpoint or a class you can construct in a test.
2. **Probe.** Have an agent run many inputs through it and record the outputs. Read the output yourself.
3. **Pin.** Turn the observations into characterization tests, marking surprises, and confirm they pass on unchanged code.
4. **Change**, test-first for the new behavior, with "characterization tests pass unchanged" as a constraint.
5. **Decide the surprises later**, one at a time, each as its own small change.

```smart header="Approval tests"
When the output is large (a rendered page, a report, a big JSON document), writing one check per value is impractical. **Approval testing** (also called snapshot testing) stores the whole output in a file and fails when it changes, showing you a diff to approve or reject. It's characterization testing with tool support, and libraries exist for most languages.
```

Understanding is a separate question from safety. Characterization tests let you change code you don't understand without breaking it. They don't make you understand it. If this is code you'll own for years, the agent as a reading partner ([Reading an unfamiliar codebase](info:reading-unfamiliar-code)) is the other half of the job.

## Summary

- Legacy code is code you must change without fully knowing what depends on its behavior, often code without tests.
- Before changing it, write characterization tests that record what it does now, surprises included.
- Agents are good at probing many inputs and turning the output into tests; check that each test matches the observed output and passes on unchanged code.
- Mark tests that pin questionable behavior, so nobody mistakes a bug for a requirement.
- Then change the code test-first, with "characterization tests pass unchanged" in the brief.
- Fix the surprises later, deliberately, one at a time.
