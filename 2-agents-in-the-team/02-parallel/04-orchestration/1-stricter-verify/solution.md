Add a third check to `verify`, after the scope check and before the build:

```bash
    # 3. Cheap quality checks on the test file itself.
    local file="$dir/$test" checks
    checks=$(grep -c 'Check\.' "$file")
    [ "$checks" -ge 6 ] || { echo "only $((checks - 1)) checks"; return 1; }
    ! grep -q 'Check\.isTrue(true' "$file" || { echo "contains Check.isTrue(true"; return 1; }
```

`grep -c` counts lines that mention `Check.`, and every file has one extra for `Check.done(...)`, hence `-ge 6` for five real checks. (A check split over two lines still counts once, because only its first line contains `Check.`.)

To test it, make a bad result by hand in a scratch worktree:

```bash
git worktree add ../bookmarks-char-Urls -b char-Urls
cat > ../bookmarks-char-Urls/test/bookmarks/UrlsCharacterizationTest.java <<'JAVA'
package bookmarks;
public final class UrlsCharacterizationTest {
    public static void main(String[] args) {
        Check.isTrue(true, "placeholder");
        Check.done("UrlsCharacterizationTest");
    }
}
JAVA
```

Then call only the verify loop (comment out the fan-out loop, or put `verify` in its own script) and expect `FAIL Urls: only 1 checks`. Remove the worktree and branch afterwards.

Testing the checker is the step people skip. A `verify` with a typo in a path passes everything, and you'd only find out when reviewing results by hand, which is the work it was meant to save. Checks like these are crude, which is fine: they're there to catch the cheapest failures so your sample review can focus on the rest.
