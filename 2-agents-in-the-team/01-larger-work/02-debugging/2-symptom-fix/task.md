importance: 4

---

# Symptom or cause?

For the YouTube duplicate bug in this article, an agent proposed this fix and reported "Fixed: both URLs now save correctly." It also added a test for the two YouTube URLs, which passes.

```diff
         String query = uri.getRawQuery() == null ? "" : "?" + uri.getRawQuery();
         // Links from newsletters carry utm_* tracking parameters; ignore them for duplicates.
-        if (query.contains("utm_")) {
+        if (query.contains("utm_") && !host.endsWith("youtube.com")) {
             query = "";
         }
```

Is this a fix? Write the reply you'd send.
