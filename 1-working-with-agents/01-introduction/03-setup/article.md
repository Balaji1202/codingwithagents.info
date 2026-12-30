# Setup

Before you can practice with an agent, you need something to practice on. A to-do app is too small to go wrong in interesting ways, and a codebase at work is the wrong place to experiment. So in this article you create a small, real service, the **bookmarks API**, that every later article and task uses. Then you pick an agent and give it a careful first configuration.

You'll set up four things:

1. Java 25 and a PostgreSQL 18 database in Docker.
2. The bookmarks repo, with its tests passing.
3. A coding agent.
4. A cautious configuration for that agent.

You don't need to understand every line of the code yet. Reading an unfamiliar codebase with an agent is the subject of [its own article](info:reading-unfamiliar-code), and this repo is what you'll practice on.

## Java and PostgreSQL

Check that you have Java 25 or later:

```bash
java -version
```

```
openjdk version "25.0.5.1" 2026-11-17 LTS
```

If not, follow [Installing the JDK](https://balaji1202.github.io/java.info/install-jdk.html). You also need Docker or a compatible runtime; [Docker](https://balaji1202.github.io/java.info/docker.html) on java.info explains the basics.

PostgreSQL runs in a Docker container named `se-postgres`. (It's the same container [systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/setup.html) uses, so if you already have it running, skip to creating the databases.)

Make a folder for the repo, and put the database password in a `.env` file that never goes into git:

```bash
mkdir -p ~/bookmarks && cd ~/bookmarks
git init
echo 'PGPASSWORD=pick-a-local-password' > .env
set -a; source .env; set +a
```

`set -a` exports every variable the file defines, so the programs you start from this shell can read `PGPASSWORD`. Run that last line in each new terminal.

Start PostgreSQL, reachable only from your machine:

```bash
docker run -d --name se-postgres \
  -e POSTGRES_PASSWORD="$PGPASSWORD" \
  -p 127.0.0.1:5432:5432 \
  -v se-pgdata:/var/lib/postgresql \
  postgres:18
```

Create two databases: one for the running API, and one the tests are allowed to wipe:

```bash
docker exec se-postgres psql -U postgres -c 'CREATE DATABASE bookmarks' -c 'CREATE DATABASE bookmarks_test'
```

```
CREATE DATABASE
CREATE DATABASE
```

```warn header="Tests get their own database"
The store test deletes every row before it runs. Pointing it at the `bookmarks` database would wipe the bookmarks you saved by hand. Keeping test data separate is also one of the first things you'll tell an agent, because agents run tests constantly.
```

## The bookmarks API

The API does four things:

| Method | Path | Result |
|---|---|---|
| POST | `/bookmarks` | `201` with the saved bookmark; `400` if invalid; `409` if the URL is already saved |
| GET | `/bookmarks` | `200`, the newest 50 |
| GET | `/bookmarks/{id}` | `200`, or `404` |
| DELETE | `/bookmarks/{id}` | `204`, or `404` |

"Already saved" is the interesting part. `https://Example.com:443/docs#intro` and `https://example.com/docs` are the same page, so the API **normalizes** each URL before comparing: lowercase scheme and host, drop the default port, drop the `#fragment`. The normalized URL has a `UNIQUE` constraint in the database.

It uses only the JDK and the PostgreSQL JDBC driver: `com.sun.net.httpserver` for HTTP and plain JDBC for SQL. There's no framework and no build tool, so every line that runs is in front of you. If JDBC is new, [JDBC](https://balaji1202.github.io/java.info/jdbc.html) on java.info explains it.

The repo looks like this:

```
bookmarks/
  .env                    your password (not committed)
  .env.example
  .gitignore
  README.md
  schema.sql              the table
  build.sh                compile; download the JDBC driver once
  test.sh                 build, then run every test
  run.sh                  build, then start the API on :8080
  src/bookmarks/
    Main.java             configuration and startup
    BookmarksHandler.java routing and status codes
    BookmarkStore.java    all the SQL
    Urls.java             URL normalization
    Json.java             just enough JSON
    Bookmark.java         the record
  test/bookmarks/
    Check.java            a tiny assertion helper
    UrlsTest.java
    JsonTest.java
    BookmarkStoreTest.java
```

Create each file with the contents below. (Copying is fine. Asking an agent to type them in from this page is also fine, but then compare the result with the page: it's a good first lesson in agents "improving" things nobody asked them to.)

### Configuration and scripts

`.gitignore`:

```
.env
out/
lib/
```

`.env.example`, so others know which variables to set:

```bash
# Copy to .env and change the password. .env is in .gitignore.
PGPASSWORD=pick-a-local-password
```

`schema.sql`:

```sql
CREATE TABLE IF NOT EXISTS bookmarks (
    id             bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    url            text        NOT NULL,
    normalized_url text        NOT NULL UNIQUE,
    title          text        NOT NULL,
    created_at     timestamptz NOT NULL DEFAULT now()
);
```

`build.sh` compiles everything into `out/`. The first time, it downloads the JDBC driver from Maven Central and checks its SHA-256 checksum, so a tampered download fails the build:

```bash
#!/usr/bin/env bash
# Compiles src/ and test/ into out/. Downloads the PostgreSQL JDBC driver once.
set -euo pipefail
cd "$(dirname "$0")"

DRIVER=lib/postgresql-42.7.15.jar
SHA256=9776fca62dfc84f312d5c1aff9791f6f3cf56d518a8eca4a3a8dca7a95ef8881

if [ ! -f "$DRIVER" ]; then
    mkdir -p lib
    curl -fsSL -o "$DRIVER.part" \
        https://repo1.maven.org/maven2/org/postgresql/postgresql/42.7.15/postgresql-42.7.15.jar
    echo "$SHA256  $DRIVER.part" | shasum -a 256 -c - >/dev/null
    mv "$DRIVER.part" "$DRIVER"
fi

rm -rf out
javac --release 25 -d out -cp "lib/*" $(find src test -name '*.java')
```

`test.sh` runs each test class; any failure stops it with a non-zero exit status, which is what an agent (and CI) will look at:

```bash
#!/usr/bin/env bash
# Builds, then runs every test class. Exits non-zero if any check fails.
set -euo pipefail
cd "$(dirname "$0")"
./build.sh
for t in UrlsTest JsonTest BookmarkStoreTest; do
    java -cp "out:lib/*" "bookmarks.$t"
done
echo "All tests passed."
```

`run.sh`:

```bash
#!/usr/bin/env bash
# Builds, then starts the API on http://127.0.0.1:8080
set -euo pipefail
cd "$(dirname "$0")"
./build.sh
exec java -cp "out:lib/*" bookmarks.Main
```

Make the scripts executable:

```bash
chmod +x build.sh test.sh run.sh
```

### The application

`src/bookmarks/Main.java` reads configuration from the environment, creates the table if needed, and starts the server on virtual threads:

```java
package bookmarks;

import com.sun.net.httpserver.HttpServer;
import java.net.InetSocketAddress;
import java.util.concurrent.Executors;

/** Starts the bookmarks API. Configuration comes from the environment. */
public final class Main {

    public static void main(String[] args) throws Exception {
        String dbUrl = env("BOOKMARKS_DB_URL", "jdbc:postgresql://localhost:5432/bookmarks");
        String dbUser = env("PGUSER", "postgres");
        String dbPassword = System.getenv("PGPASSWORD");
        if (dbPassword == null) {
            System.err.println("PGPASSWORD is not set. Run: set -a; source .env; set +a");
            System.exit(1);
        }
        int port = Integer.parseInt(env("PORT", "8080"));

        BookmarkStore store = new BookmarkStore(dbUrl, dbUser, dbPassword);
        store.createSchema();

        HttpServer server = HttpServer.create(new InetSocketAddress("127.0.0.1", port), 0);
        server.createContext("/bookmarks", new BookmarksHandler(store));
        server.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        server.start();
        System.out.println("Bookmarks API on http://127.0.0.1:" + port);
    }

    private static String env(String name, String fallback) {
        String value = System.getenv(name);
        return value == null || value.isBlank() ? fallback : value;
    }
}
```

`src/bookmarks/BookmarksHandler.java` turns requests into calls on the store, and errors into status codes. Invalid input throws `IllegalArgumentException`, which becomes a `400`:

```java
package bookmarks;

import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpHandler;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.sql.SQLException;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/** Routes /bookmarks and /bookmarks/{id}. */
final class BookmarksHandler implements HttpHandler {

    private static final Pattern ONE = Pattern.compile("/bookmarks/(\\d{1,18})");
    private static final int MAX_BODY_BYTES = 16 * 1024;
    private static final int LIST_LIMIT = 50;

    private final BookmarkStore store;

    BookmarksHandler(BookmarkStore store) {
        this.store = store;
    }

    @Override
    public void handle(HttpExchange ex) throws IOException {
        try {
            String path = ex.getRequestURI().getPath();
            String method = ex.getRequestMethod();
            Matcher one = ONE.matcher(path);

            if (path.equals("/bookmarks")) {
                switch (method) {
                    case "GET" -> list(ex);
                    case "POST" -> create(ex);
                    default -> send(ex, 405, error("method not allowed"));
                }
            } else if (one.matches()) {
                long id = Long.parseLong(one.group(1));
                switch (method) {
                    case "GET" -> get(ex, id);
                    case "DELETE" -> delete(ex, id);
                    default -> send(ex, 405, error("method not allowed"));
                }
            } else {
                send(ex, 404, error("not found"));
            }
        } catch (IllegalArgumentException e) {
            send(ex, 400, error(e.getMessage()));
        } catch (SQLException e) {
            System.err.println("database error: " + e);
            send(ex, 500, error("internal error"));
        } finally {
            ex.close();
        }
    }

    private void list(HttpExchange ex) throws IOException, SQLException {
        List<Bookmark> all = store.list(LIST_LIMIT);
        StringBuilder body = new StringBuilder("[");
        for (int i = 0; i < all.size(); i++) {
            if (i > 0) body.append(',');
            body.append(all.get(i).toJson());
        }
        send(ex, 200, body.append(']').toString());
    }

    private void create(HttpExchange ex) throws IOException, SQLException {
        byte[] raw = ex.getRequestBody().readNBytes(MAX_BODY_BYTES + 1);
        if (raw.length > MAX_BODY_BYTES) {
            send(ex, 413, error("body too large"));
            return;
        }
        Map<String, Object> body = Json.parseObject(new String(raw, StandardCharsets.UTF_8));
        if (!(body.get("url") instanceof String url)) {
            throw new IllegalArgumentException("url must be a string");
        }
        if (!(body.get("title") instanceof String title)) {
            throw new IllegalArgumentException("title must be a string");
        }

        Optional<Bookmark> saved = store.add(url, title);
        if (saved.isPresent()) {
            send(ex, 201, saved.get().toJson());
        } else {
            send(ex, 409, error("a bookmark for this url already exists"));
        }
    }

    private void get(HttpExchange ex, long id) throws IOException, SQLException {
        Optional<Bookmark> found = store.find(id);
        if (found.isPresent()) {
            send(ex, 200, found.get().toJson());
        } else {
            send(ex, 404, error("not found"));
        }
    }

    private void delete(HttpExchange ex, long id) throws IOException, SQLException {
        if (store.delete(id)) {
            ex.sendResponseHeaders(204, -1);
        } else {
            send(ex, 404, error("not found"));
        }
    }

    private static String error(String message) {
        return "{\"error\":" + Json.quote(message) + "}";
    }

    private static void send(HttpExchange ex, int status, String json) throws IOException {
        byte[] bytes = json.getBytes(StandardCharsets.UTF_8);
        ex.getResponseHeaders().set("Content-Type", "application/json");
        ex.sendResponseHeaders(status, bytes.length);
        ex.getResponseBody().write(bytes);
    }
}
```

`src/bookmarks/BookmarkStore.java` holds every SQL statement. The duplicate rule is one line of SQL: `ON CONFLICT (normalized_url) DO NOTHING` inserts nothing if the normalized URL exists, so `RETURNING` returns no row:

```java
package bookmarks;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

/** Reads and writes bookmarks in PostgreSQL. */
public final class BookmarkStore {

    static final int MAX_TITLE_LENGTH = 300;

    private final String jdbcUrl;
    private final String user;
    private final String password;

    public BookmarkStore(String jdbcUrl, String user, String password) {
        this.jdbcUrl = jdbcUrl;
        this.user = user;
        this.password = password;
    }

    Connection connect() throws SQLException {
        return DriverManager.getConnection(jdbcUrl, user, password);
    }

    /** Runs schema.sql. Safe to run more than once. */
    public void createSchema() throws SQLException, IOException {
        String sql = Files.readString(Path.of("schema.sql"));
        try (Connection c = connect(); Statement s = c.createStatement()) {
            s.execute(sql);
        }
    }

    /**
     * Saves a new bookmark.
     *
     * @return the saved bookmark, or empty if one with the same normalized URL exists
     * @throws IllegalArgumentException if the URL or title is invalid
     */
    public Optional<Bookmark> add(String url, String title) throws SQLException {
        String normalized = Urls.normalize(url);
        if (title == null || title.isBlank()) {
            throw new IllegalArgumentException("title is required");
        }
        if (title.length() > MAX_TITLE_LENGTH) {
            throw new IllegalArgumentException("title is longer than " + MAX_TITLE_LENGTH + " characters");
        }

        String sql = """
                INSERT INTO bookmarks (url, normalized_url, title)
                VALUES (?, ?, ?)
                ON CONFLICT (normalized_url) DO NOTHING
                RETURNING id, url, title, created_at
                """;
        try (Connection c = connect(); PreparedStatement ps = c.prepareStatement(sql)) {
            ps.setString(1, url.strip());
            ps.setString(2, normalized);
            ps.setString(3, title.strip());
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? Optional.of(read(rs)) : Optional.empty();
            }
        }
    }

    public Optional<Bookmark> find(long id) throws SQLException {
        String sql = "SELECT id, url, title, created_at FROM bookmarks WHERE id = ?";
        try (Connection c = connect(); PreparedStatement ps = c.prepareStatement(sql)) {
            ps.setLong(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? Optional.of(read(rs)) : Optional.empty();
            }
        }
    }

    /** Newest first. */
    public List<Bookmark> list(int limit) throws SQLException {
        String sql = """
                SELECT id, url, title, created_at FROM bookmarks
                ORDER BY created_at DESC, id DESC
                LIMIT ?
                """;
        try (Connection c = connect(); PreparedStatement ps = c.prepareStatement(sql)) {
            ps.setInt(1, limit);
            try (ResultSet rs = ps.executeQuery()) {
                List<Bookmark> result = new ArrayList<>();
                while (rs.next()) result.add(read(rs));
                return result;
            }
        }
    }

    /** @return true if a bookmark was deleted */
    public boolean delete(long id) throws SQLException {
        try (Connection c = connect();
             PreparedStatement ps = c.prepareStatement("DELETE FROM bookmarks WHERE id = ?")) {
            ps.setLong(1, id);
            return ps.executeUpdate() == 1;
        }
    }

    private static Bookmark read(ResultSet rs) throws SQLException {
        return new Bookmark(
                rs.getLong("id"),
                rs.getString("url"),
                rs.getString("title"),
                rs.getTimestamp("created_at").toInstant());
    }
}
```

`src/bookmarks/Urls.java` is the URL normalization:

```java
package bookmarks;

import java.net.URI;
import java.net.URISyntaxException;
import java.util.Locale;

/** Turns the URL a user typed into the form we compare for duplicates. */
public final class Urls {

    static final int MAX_LENGTH = 2048;

    private Urls() {}

    /**
     * Returns the normalized form of {@code input}:
     * scheme and host in lowercase, default port removed,
     * empty path replaced by "/", fragment removed.
     *
     * @throws IllegalArgumentException if the input isn't an absolute http(s) URL
     */
    public static String normalize(String input) {
        if (input == null || input.isBlank()) {
            throw new IllegalArgumentException("url is required");
        }
        String trimmed = input.strip();
        if (trimmed.length() > MAX_LENGTH) {
            throw new IllegalArgumentException("url is longer than " + MAX_LENGTH + " characters");
        }

        URI uri;
        try {
            uri = new URI(trimmed);
        } catch (URISyntaxException e) {
            throw new IllegalArgumentException("url is not valid: " + e.getReason());
        }

        String scheme = uri.getScheme() == null ? "" : uri.getScheme().toLowerCase(Locale.ROOT);
        if (!scheme.equals("http") && !scheme.equals("https")) {
            throw new IllegalArgumentException("url must start with http:// or https://");
        }
        if (uri.getHost() == null) {
            throw new IllegalArgumentException("url has no host");
        }
        if (uri.getRawUserInfo() != null) {
            throw new IllegalArgumentException("url must not contain a user name or password");
        }

        String host = uri.getHost().toLowerCase(Locale.ROOT);
        int port = uri.getPort();
        boolean defaultPort = port == -1
                || (scheme.equals("http") && port == 80)
                || (scheme.equals("https") && port == 443);

        String path = uri.getRawPath() == null || uri.getRawPath().isEmpty() ? "/" : uri.getRawPath();
        String query = uri.getRawQuery() == null ? "" : "?" + uri.getRawQuery();

        return scheme + "://" + host + (defaultPort ? "" : ":" + port) + path + query;
    }
}
```

`src/bookmarks/Json.java` is a deliberately small JSON reader and writer, so the project needs no JSON library:

```java
package bookmarks;

import java.math.BigDecimal;
import java.util.LinkedHashMap;
import java.util.Map;

/**
 * Just enough JSON for this API: writing strings, and reading one flat object
 * whose values are strings, numbers, booleans or null. Nested objects and
 * arrays are rejected.
 */
public final class Json {

    private final String text;
    private int pos;

    private Json(String text) {
        this.text = text;
    }

    public static String quote(String s) {
        StringBuilder out = new StringBuilder("\"");
        for (char c : s.toCharArray()) {
            switch (c) {
                case '"' -> out.append("\\\"");
                case '\\' -> out.append("\\\\");
                case '\n' -> out.append("\\n");
                case '\r' -> out.append("\\r");
                case '\t' -> out.append("\\t");
                default -> {
                    if (c < 0x20) out.append(String.format("\\u%04x", (int) c));
                    else out.append(c);
                }
            }
        }
        return out.append('"').toString();
    }

    /** @throws IllegalArgumentException if the text isn't one flat JSON object */
    public static Map<String, Object> parseObject(String text) {
        Json p = new Json(text);
        Map<String, Object> result = p.object();
        p.skipSpace();
        if (p.pos != text.length()) throw p.error("unexpected text after the object");
        return result;
    }

    private Map<String, Object> object() {
        Map<String, Object> result = new LinkedHashMap<>();
        expect('{');
        skipSpace();
        if (peek() == '}') { pos++; return result; }
        while (true) {
            skipSpace();
            String key = string();
            skipSpace();
            expect(':');
            skipSpace();
            result.put(key, value());
            skipSpace();
            char c = next();
            if (c == '}') return result;
            if (c != ',') throw error("expected , or }");
        }
    }

    private Object value() {
        char c = peek();
        if (c == '"') return string();
        if (c == '-' || Character.isDigit(c)) return number();
        if (text.startsWith("true", pos)) { pos += 4; return Boolean.TRUE; }
        if (text.startsWith("false", pos)) { pos += 5; return Boolean.FALSE; }
        if (text.startsWith("null", pos)) { pos += 4; return null; }
        throw error("unsupported value");
    }

    private String string() {
        expect('"');
        StringBuilder out = new StringBuilder();
        while (true) {
            char c = next();
            if (c == '"') return out.toString();
            if (c != '\\') { out.append(c); continue; }
            char e = next();
            switch (e) {
                case '"', '\\', '/' -> out.append(e);
                case 'b' -> out.append('\b');
                case 'f' -> out.append('\f');
                case 'n' -> out.append('\n');
                case 'r' -> out.append('\r');
                case 't' -> out.append('\t');
                case 'u' -> {
                    if (pos + 4 > text.length()) throw error("bad \\u escape");
                    out.append((char) Integer.parseInt(text.substring(pos, pos + 4), 16));
                    pos += 4;
                }
                default -> throw error("bad escape");
            }
        }
    }

    private BigDecimal number() {
        int start = pos;
        while (pos < text.length() && "+-0123456789.eE".indexOf(text.charAt(pos)) >= 0) pos++;
        try {
            return new BigDecimal(text.substring(start, pos));
        } catch (NumberFormatException e) {
            throw error("bad number");
        }
    }

    private void skipSpace() {
        while (pos < text.length() && Character.isWhitespace(text.charAt(pos))) pos++;
    }

    private char peek() {
        if (pos >= text.length()) throw error("unexpected end of input");
        return text.charAt(pos);
    }

    private char next() {
        char c = peek();
        pos++;
        return c;
    }

    private void expect(char c) {
        if (next() != c) throw error("expected " + c);
    }

    private IllegalArgumentException error(String message) {
        return new IllegalArgumentException("invalid JSON at position " + pos + ": " + message);
    }
}
```

`src/bookmarks/Bookmark.java`:

```java
package bookmarks;

import java.time.Instant;

/** One saved link. */
public record Bookmark(long id, String url, String title, Instant createdAt) {

    public String toJson() {
        return "{\"id\":" + id
                + ",\"url\":" + Json.quote(url)
                + ",\"title\":" + Json.quote(title)
                + ",\"createdAt\":" + Json.quote(createdAt.toString()) + "}";
    }
}
```

### The tests

The tests are plain classes with a `main` method, run by `test.sh`. A tiny helper counts passes and failures and exits with status 1 if anything failed. (Real projects usually use JUnit, which [Testing with JUnit](https://balaji1202.github.io/java.info/testing-junit.html) covers; here the goal is no dependencies.)

`test/bookmarks/Check.java`:

```java
package bookmarks;

import java.util.Objects;

/** A tiny assertion helper, so the tests need nothing but the JDK. */
final class Check {

    private static int passed;
    private static int failed;

    private Check() {}

    static void equal(Object expected, Object actual, String name) {
        if (Objects.equals(expected, actual)) {
            passed++;
        } else {
            failed++;
            System.out.println("FAIL " + name + "\n  expected: " + expected + "\n  actual:   " + actual);
        }
    }

    static void isTrue(boolean condition, String name) {
        equal(true, condition, name);
    }

    static void rejects(Runnable code, String name) {
        try {
            code.run();
            failed++;
            System.out.println("FAIL " + name + "\n  expected IllegalArgumentException, nothing was thrown");
        } catch (IllegalArgumentException e) {
            passed++;
        }
    }

    /** Prints the result and exits with status 1 if anything failed. */
    static void done(String suite) {
        System.out.println(suite + ": " + passed + " passed, " + failed + " failed");
        if (failed > 0) System.exit(1);
    }
}
```

`test/bookmarks/UrlsTest.java`:

```java
package bookmarks;

import static bookmarks.Urls.normalize;

public final class UrlsTest {

    public static void main(String[] args) {
        Check.equal("https://example.com/", normalize("https://example.com"), "empty path becomes /");
        Check.equal("https://example.com/Docs", normalize("HTTPS://Example.COM/Docs"),
                "scheme and host lowercased, path kept");
        Check.equal("http://example.com/", normalize("http://example.com:80/"), "default http port removed");
        Check.equal("https://example.com/", normalize("https://example.com:443/"), "default https port removed");
        Check.equal("https://example.com:8443/", normalize("https://example.com:8443/"), "other ports kept");
        Check.equal("https://example.com/a?b=1", normalize("https://example.com/a?b=1#top"), "fragment removed");
        Check.equal("https://example.com/", normalize("  https://example.com/  "), "surrounding spaces ignored");

        Check.rejects(() -> normalize(""), "empty");
        Check.rejects(() -> normalize("example.com"), "no scheme");
        Check.rejects(() -> normalize("ftp://example.com/"), "not http(s)");
        Check.rejects(() -> normalize("https:///path"), "no host");
        Check.rejects(() -> normalize("https://exa mple.com/"), "space in host");
        Check.rejects(() -> normalize("https://bob:secret@example.com/"), "user info");
        Check.rejects(() -> normalize("https://example.com/" + "a".repeat(Urls.MAX_LENGTH)), "too long");

        Check.done("UrlsTest");
    }
}
```

`test/bookmarks/JsonTest.java`:

```java
package bookmarks;

import java.math.BigDecimal;
import java.util.Map;

public final class JsonTest {

    public static void main(String[] args) {
        Map<String, Object> m = Json.parseObject("""
                { "url": "https://example.com/", "title": "Say \\"hi\\"\\n", "n": 3, "ok": true, "x": null }
                """);
        Check.equal("https://example.com/", m.get("url"), "string value");
        Check.equal("Say \"hi\"\n", m.get("title"), "escapes decoded");
        Check.equal(new BigDecimal("3"), m.get("n"), "number value");
        Check.equal(Boolean.TRUE, m.get("ok"), "boolean value");
        Check.isTrue(m.containsKey("x") && m.get("x") == null, "null value");
        Check.equal(0, Json.parseObject("{}").size(), "empty object");

        Check.equal("\"a\\\"b\\\\c\\n\"", Json.quote("a\"b\\c\n"), "quote escapes");

        Check.rejects(() -> Json.parseObject(""), "empty input");
        Check.rejects(() -> Json.parseObject("[1, 2]"), "array");
        Check.rejects(() -> Json.parseObject("{\"a\": {\"b\": 1}}"), "nested object");
        Check.rejects(() -> Json.parseObject("{\"a\": 1} extra"), "trailing text");
        Check.rejects(() -> Json.parseObject("{\"a\": \"unterminated}"), "unterminated string");

        Check.done("JsonTest");
    }
}
```

`test/bookmarks/BookmarkStoreTest.java` runs against `bookmarks_test`:

```java
package bookmarks;

import java.sql.Connection;
import java.sql.Statement;
import java.util.List;
import java.util.Optional;

/** Runs against the bookmarks_test database. It deletes everything in it first. */
public final class BookmarkStoreTest {

    public static void main(String[] args) throws Exception {
        String url = System.getenv().getOrDefault("BOOKMARKS_TEST_DB_URL",
                "jdbc:postgresql://localhost:5432/bookmarks_test");
        BookmarkStore store = new BookmarkStore(url,
                System.getenv().getOrDefault("PGUSER", "postgres"), System.getenv("PGPASSWORD"));
        store.createSchema();
        try (Connection c = store.connect(); Statement s = c.createStatement()) {
            s.execute("TRUNCATE bookmarks RESTART IDENTITY");
        }

        Bookmark first = store.add("https://Example.com/docs", "Example docs").orElseThrow();
        Check.equal("https://Example.com/docs", first.url(), "keeps the url as typed");
        Check.equal("Example docs", first.title(), "keeps the title");
        Check.equal(Optional.of(first), store.find(first.id()), "find by id");

        Optional<Bookmark> duplicate = store.add("https://example.com:443/docs#intro", "Same page");
        Check.isTrue(duplicate.isEmpty(), "same normalized url is a duplicate");

        Bookmark second = store.add("https://example.org/", "Another").orElseThrow();
        List<Bookmark> all = store.list(10);
        Check.equal(List.of(second, first), all, "list is newest first");
        Check.equal(1, store.list(1).size(), "list respects the limit");

        Check.rejects(() -> addUnchecked(store, "https://example.net/", " "), "blank title");
        Check.rejects(() -> addUnchecked(store, "not a url", "Title"), "invalid url");

        Check.isTrue(store.delete(first.id()), "delete existing");
        Check.isTrue(!store.delete(first.id()), "delete missing");
        Check.isTrue(store.find(first.id()).isEmpty(), "deleted bookmark is gone");

        Check.done("BookmarkStoreTest");
    }

    private static void addUnchecked(BookmarkStore store, String url, String title) {
        try {
            store.add(url, title);
        } catch (java.sql.SQLException e) {
            throw new RuntimeException(e);
        }
    }
}
```

And a short `README.md`:

```markdown
# bookmarks

A small bookmarks API: Java 25, the JDK's HTTP server, JDBC, and PostgreSQL 18.
It's the practice repo for codingwithagents.info.

    ./test.sh    build and run all tests (needs PostgreSQL, see below)
    ./run.sh     start the API on http://127.0.0.1:8080

PostgreSQL runs in the `se-postgres` container on 127.0.0.1:5432, with two
databases: `bookmarks` and `bookmarks_test`. Put `PGPASSWORD` in `.env`
(see `.env.example`) and load it with `set -a; source .env; set +a`.

| Method | Path | Result |
|---|---|---|
| POST | /bookmarks | 201 with the bookmark; 400 invalid; 409 duplicate URL |
| GET | /bookmarks | 200, the newest 50 |
| GET | /bookmarks/{id} | 200 or 404 |
| DELETE | /bookmarks/{id} | 204 or 404 |
```

## Run it

Run the tests:

```bash
./test.sh
```

```
UrlsTest: 14 passed, 0 failed
JsonTest: 12 passed, 0 failed
BookmarkStoreTest: 11 passed, 0 failed
All tests passed.
```

If `BookmarkStoreTest` fails with `password authentication failed`, your shell doesn't have `PGPASSWORD`: run `set -a; source .env; set +a`. If it says `Connection refused`, the container isn't running: `docker start se-postgres`.

Start the API in one terminal:

```bash
./run.sh
```

```
Bookmarks API on http://127.0.0.1:8080
```

and try it from another:

```bash
curl -i -X POST localhost:8080/bookmarks \
  -d '{"url": "https://openjdk.org/jeps/444", "title": "JEP 444: Virtual Threads"}'
```

```
HTTP/1.1 201 Created
Content-type: application/json

{"id":1,"url":"https://openjdk.org/jeps/444","title":"JEP 444: Virtual Threads","createdAt":"2026-12-30T06:25:10.768148Z"}
```

The same page with different spelling is a duplicate:

```bash
curl -i -X POST localhost:8080/bookmarks \
  -d '{"url": "HTTPS://OpenJDK.org/jeps/444#motivation", "title": "Virtual threads again"}'
```

```
HTTP/1.1 409 Conflict
Content-type: application/json

{"error":"a bookmark for this url already exists"}
```

Commit the starting point, so you can always get back to it:

```bash
git add .
git commit -m "Bookmarks API: starting point"
```

```smart header="A quirk to remember"
After a `409`, the next new bookmark gets id 3, not 2. `ON CONFLICT DO NOTHING` still takes a number from the identity sequence before it finds the conflict. It's harmless, and it makes a good question to ask an agent later: confident wrong answers about it are common.
```

## Choose an agent

You need a coding agent that can do three things in this folder: read and search files, edit them, and run commands such as `./test.sh`. Every serious coding agent can. Some run in the terminal, some inside an editor, some in a web page connected to a copy of your repo. For this tutorial a terminal or editor agent that works on your local folder is simplest, because you'll watch it run commands.

```smart header="Today's tools"
At the time of writing, popular choices include Claude Code and OpenAI's Codex CLI (terminal agents, also with editor integrations), Cursor and Windsurf (editors with built-in agents), GitHub Copilot's agent mode in VS Code and other editors, Gemini CLI, and Aider (open source, works with many model providers). Most need a paid plan or an API key. Pick one; switching later is easy, and nothing on this site depends on the choice.
```

## A cautious configuration

An agent runs commands **as you**. Whatever your user account can do (read your SSH keys, push to GitHub, delete files, call cloud APIs with your saved credentials), a command the agent runs can do too. [Permissions, approvals and sandboxes](info:permissions-sandboxes) covers this properly. For now, start with a cautious setup:

- **Ask before edits and commands.** Start in the mode where the agent asks before it changes a file or runs a command. It's slower, and it shows you what agents actually do. Loosen it once you know.
- **Allow the safe, frequent commands.** Let it run `./build.sh`, `./test.sh`, `git status`, `git diff`, and `git log` without asking. You'll approve those a hundred times otherwise, and you'll start approving everything without reading.
- **Keep it in the repo folder.** Start the agent from `~/bookmarks`, and don't give it access to other folders.
- **Keep secrets out.** Tell it not to read `.env`; many agents let you deny reading specific files. [Secrets](info:secrets) explains why.
- **No pushing.** Pushing, publishing, and anything that leaves your machine stay your job.
- **Commit before each session.** Then `git diff` shows exactly what the agent changed, and `git restore .` undoes it.

Written as a policy, independent of any tool:

```text
Allowed without asking:  ./build.sh, ./test.sh, git status, git diff, git log
Ask first:               any other command, any file edit
Never:                   read .env, git push, commands outside ~/bookmarks
```

```smart header="Today's tools"
Most agents can express this policy. Claude Code has permission rules in a settings file (allow and deny lists for tools and commands) and modes that range from "ask for everything" to "accept edits". Codex CLI has approval modes and runs commands in an operating-system sandbox by default. Cursor and Copilot have settings for which terminal commands run automatically. Names and defaults change, so look up your tool's current documentation for "permissions" or "approvals".
```

## A first, read-only session

Open your agent in `~/bookmarks` and give it a task that changes nothing:

```text
Read this repository and explain what it does in five bullet points. Then tell
me how a POST /bookmarks request flows through the code, file by file. Don't
change anything.
```

A typical answer (yours will be worded differently):

```text
- A small bookmarks REST API in Java 25 using the JDK's HttpServer and JDBC.
- Bookmarks are stored in PostgreSQL; schema.sql defines one table with a
  UNIQUE normalized_url column.
- URLs are normalized (lowercase scheme/host, default port and fragment
  removed) so duplicates are detected.
- Tests are plain main-method classes run by test.sh, with a Check helper.
- No framework or build tool; build.sh compiles with javac.

POST /bookmarks: Main registers BookmarksHandler for /bookmarks → handle()
matches the path and method → create() reads at most 16 KiB, parses it with
Json.parseObject, checks url and title are strings → BookmarkStore.add()
normalizes the URL with Urls.normalize, validates the title, and runs INSERT
... ON CONFLICT DO NOTHING RETURNING → 201 with the JSON, or 409 if no row
came back.
```

Watch what it did to get there: which files it opened, what it searched for, whether it ran anything. That's [the agent loop](info:the-agent-loop), the subject of the next chapter. Then check its answer against the code: is every claim true? Here it is. It won't always be.

## Summary

- The practice repo is a bookmarks API: Java 25, `com.sun.net.httpserver`, JDBC, PostgreSQL 18 in the `se-postgres` container, about 600 lines.
- `./test.sh` builds and runs every test; tests use their own `bookmarks_test` database.
- Keep `PGPASSWORD` in `.env`, out of git and out of the agent's reach.
- Any coding agent that can read, edit, and run commands works.
- Start cautious: ask before edits and commands, allow the safe frequent ones, no secrets, no pushing, commit before each session.
