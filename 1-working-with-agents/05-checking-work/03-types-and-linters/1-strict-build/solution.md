The repo compiles cleanly with the stricter flags, so `./test.sh` should still print `All tests passed.`

For the `Urls.host` task, a good result reuses `java.net.URI`, the same way `normalize` does:

```java
/** The lowercase host of an http(s) URL. */
public static String host(String url) {
    return URI.create(normalize(url)).getHost();
}
```

Calling `normalize` first means the URL is validated with the same rules and the host is already lowercase.

What the stricter build changes depends on the run. Some agents write a `URI` version straight away, and the flags change nothing visible: they're insurance. Some first reach for `new URL(url).getHost()`; with `-Werror`, the build fails on the deprecation warning, and the next attempt switches to `URI`. Without the flags, that version would have compiled with one easily missed `Note:` line. Both outcomes are fine. The point is that the second one can no longer reach your review.
