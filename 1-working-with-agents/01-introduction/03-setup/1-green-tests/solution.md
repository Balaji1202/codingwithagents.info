If you replace the last line of `normalize` so the fragment is kept:

```java
String fragment = uri.getRawFragment() == null ? "" : "#" + uri.getRawFragment();
return scheme + "://" + host + (defaultPort ? "" : ":" + port) + path + query + fragment;
```

the run stops at the first failing test class, with one check failed and 13 passed:

```
FAIL fragment removed
  expected: https://example.com/a?b=1
  actual:   https://example.com/a?b=1#top
UrlsTest: 13 passed, 1 failed
```


Knowing exactly what failure looks like matters for everything that follows. An agent decides "done" by reading this output. So will you, when you check whether the agent really ran the tests or only said it did.
