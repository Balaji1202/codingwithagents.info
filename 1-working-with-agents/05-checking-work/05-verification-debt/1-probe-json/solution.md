1. `{url=b}`: `LinkedHashMap.put` replaces the value, so the **last** duplicate wins, silently.
2. An `IllegalArgumentException` ("invalid JSON at position ...: expected \""): after the comma, the loop expects another key and finds `}`. So the API answers `400`. Good: trailing commas aren't valid JSON.
3. A `BigDecimal` equal to `1E+2`. The number scanner accepts `e` and `E`, and `BigDecimal` parses exponents. `new BigDecimal("1e2")` equals `new BigDecimal("1E+2")` because they have the same value and scale.
4. Yes: `\u` followed by four hex digits is decoded into one `char`, giving `Café`.
5. It's accepted: `parseObject` skips trailing whitespace, including newlines, before checking for leftover text.

Checks worth keeping (in `JsonTest`):

```java
Check.equal("b", Json.parseObject("{\"url\":\"a\",\"url\":\"b\"}").get("url"), "duplicate keys: last wins");
Check.rejects(() -> Json.parseObject("{\"url\":\"a\",}"), "trailing comma");
Check.equal("Café", Json.parseObject("{\"t\":\"Caf\\u00e9\"}").get("t"), "unicode escape");
Check.equal(1, Json.parseObject("{\"t\":\"x\"}\n").size(), "trailing newline accepted");
```

If any of your written answers was wrong, that's the debt made visible: you'd have answered a client's question incorrectly. For question 1, also decide whether "last wins" is what you want. Rejecting duplicate keys with a `400` is the stricter choice; if you choose it, change the first check to `Check.rejects(...)`, see it fail, then change `object()`.
