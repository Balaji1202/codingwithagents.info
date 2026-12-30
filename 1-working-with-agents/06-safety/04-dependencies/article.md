# Dependencies

You ask an agent to make the bookmarks API's URL handling more thorough. It suggests:

```text
Rather than maintaining normalization rules by hand, I recommend adding the
url-normalizer library, which implements RFC 3986 normalization:

    org.urlnorm:url-normalizer:2.1.0

Then Urls.normalize becomes a one-line call to UrlNormalizer.normalize(input).
```

It sounds like good engineering advice. There's one problem: at the time of writing, Maven Central has no such library. The name, the version, and the method are what such a library would *probably* be called, produced the same way as any [confident guess](info:why-agents-go-wrong).

A made-up dependency usually fails harmlessly: the build can't find it. The dangerous case is when someone has published a package under exactly that name, because they guessed that models would suggest it. Adding a dependency means running someone else's code on your machine, in your build, and in production. An agent makes it very easy to add one without thinking about it.

## Three risks

### Made-up packages

Models suggest package names that fit the pattern of real ones. Attackers can watch for names that models suggest repeatedly but that don't exist, and register them with malicious code inside. The attack has been called **slopsquatting**. The defense is simple and only works if you do it: check that a suggested package exists, and who publishes it, on the registry's own website, before adding it.

### Typosquats and lookalikes

A **typosquat** is a malicious package whose name differs from a popular one by a typo or a plausible variation: a swapped letter, a hyphen instead of a dot, a different group name. Agents rarely make typos, but they can produce a plausible variation of a real name, and you can mistype when fixing their suggestion. Registries differ in how well they prevent this: Maven Central, for example, requires publishers to prove they control the domain in a group ID like `org.postgresql`, which helps; registries where anyone can publish any unused name offer less protection.

### Code that runs on install

In some ecosystems, installing a package runs code from it: npm packages can have install scripts, Python packages can run code during installation, and build-tool plugins run during the build. So "I'll just install it and try" may already have run the attacker's code, with your permissions, before you've read a line. For Java libraries, the code runs as soon as your program or tests load the class, which, with an agent running `./test.sh`, is a few seconds later.

## Before adding a dependency

Whether you or the agent proposed it, check before you add it:

1. **Do we need it?** Could the JDK or a few lines of code do it? The bookmarks repo parses JSON with 134 lines in `Json.java` rather than adding a library. That's a trade-off, but every dependency is code you trust without reading.
2. **Does it exist, exactly as named?** Search the registry's website yourself. Don't trust the agent's description of the search.
3. **Who publishes it?** A known organization or a long-standing maintainer? Does the registry page link to a source repository, and does that repository match?
4. **How established is it?** Age, number of releases, recent activity, and how many other projects depend on it. A package that appeared last month with one release deserves suspicion.
5. **What does it pull in?** A dependency's own dependencies (its **transitive** dependencies) are your dependencies too.
6. **What's its license?** See below.
7. **Known vulnerabilities?** Check a vulnerability database for the exact version.

## Licenses

Every library comes with a license that says what you may do with it. Broadly:

- **Permissive** licenses (MIT, Apache 2.0, BSD) allow use in almost any project with small conditions, such as keeping the copyright notice.
- **Copyleft** licenses (GPL, AGPL, and others) can require you to release your own source code under the same license in some situations. The AGPL extends that to software offered over a network, which includes APIs like the bookmarks service.
- **No license** means you have no permission to use it at all.

Agents rarely mention licenses when suggesting packages. Many companies have a list of allowed licenses; check it before adding a dependency at work, and ask when unsure. (This is general information, not legal advice.)

The same question applies to code the agent writes: if a long, distinctive block looks copied from a specific project, it may carry that project's license with it.

## Pin and verify

Once you've decided to add a dependency:

- **Pin the exact version.** Version ranges ("any 2.x") let a new, unreviewed release into your build without anyone deciding.
- **Verify what you download.** Lock files and checksums make sure the bytes you get are the bytes you reviewed. The bookmarks `build.sh` does this by hand for its one dependency:

```bash
DRIVER=lib/postgresql-42.7.15.jar
SHA256=9776fca62dfc84f312d5c1aff9791f6f3cf56d518a8eca4a3a8dca7a95ef8881
...
    curl -fsSL -o "$DRIVER.part" https://repo1.maven.org/maven2/...
    echo "$SHA256  $DRIVER.part" | shasum -a 256 -c - >/dev/null
    mv "$DRIVER.part" "$DRIVER"
```

  The file is kept only if its SHA-256 matches the value checked into the repo. Build tools do the equivalent with lock files and checksum verification.

- **Update deliberately**, in their own small changes, not as a side effect of another task.

## With an agent

Put the rule in the [context file](info:context-files): "Don't add dependencies. If you think one is needed, stop and tell me which, and why." Then, in review, treat any change to dependency files (`pom.xml`, `build.gradle`, `package.json`, lock files, download scripts like `build.sh`) as a high-risk change, read first, alongside tests and build scripts ([Prompt injection through the repo](info:prompt-injection-repo) explains why build files attract attackers).

And when the agent recommends a library, ask it the questions above, then check its answers on the registry yourself. It's useful for finding candidates; it's not a reliable source on whether they exist.

```warn header="Never pipe a download into a shell on an agent's suggestion"
`curl ... | sh` (or `| bash`) runs whatever a server sends, at that moment, with your permissions, and leaves nothing to review. Agents suggest it because installation instructions often use it. Download the script, read it, then decide.
```

```smart header="Today's tools"
Useful at the time of writing: the registries' own sites (Maven Central's search, npmjs.com, PyPI), deps.dev for a package's dependents, versions, and licenses, OSV.dev for known vulnerabilities, `mvn dependency:tree` or `gradle dependencies` to see transitive dependencies, and Dependabot or Renovate for reviewed, one-at-a-time updates. Maven and Gradle can verify checksums and signatures of downloaded artifacts. [Supply chain](https://balaji1202.github.io/systemsengineering.info/supply-chain.html) on systemsengineering.info goes further, if you're interested.
```

## Summary

- Adding a dependency means running someone else's code in your build and in production.
- Models suggest plausible package names that may not exist; attackers can register those names. Check every suggestion on the registry yourself.
- Watch for lookalike names, and remember that in some ecosystems installing already runs code.
- Before adding: do we need it, does it exist exactly, who publishes it, how established is it, what does it pull in, what's the license, any known vulnerabilities?
- Pin exact versions and verify downloads with checksums or lock files.
- Tell the agent not to add dependencies without asking, and review dependency changes first.
