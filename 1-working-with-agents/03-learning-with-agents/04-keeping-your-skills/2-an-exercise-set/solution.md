Your exercises will differ. A typical set, with answers:

1. The five newest bookmarks:
   ```sql
   SELECT id, title FROM bookmarks ORDER BY created_at DESC, id DESC LIMIT 5;
   ```
2. How many bookmarks were saved in the last seven days:
   ```sql
   SELECT count(*) FROM bookmarks WHERE created_at > now() - interval '7 days';
   ```
3. Bookmarks per host:
   ```sql
   SELECT substring(normalized_url from '://([^/:]+)') AS host, count(*)
   FROM bookmarks GROUP BY host ORDER BY count(*) DESC;
   ```
4. Bookmarks per day, including the date:
   ```sql
   SELECT date_trunc('day', created_at) AS day, count(*)
   FROM bookmarks GROUP BY day ORDER BY day;
   ```
5. Hosts with more than two bookmarks:
   ```sql
   SELECT substring(normalized_url from '://([^/:]+)') AS host, count(*)
   FROM bookmarks GROUP BY host HAVING count(*) > 2;
   ```

The usual mistakes: filtering an aggregate with `WHERE` instead of `HAVING` (exercise 5), and forgetting that `date_trunc` works in the session's time zone, so a bookmark saved late at night can land on a different "day" than you expect. If you made one of these, that's the topic to practice next, and a good one to ask the agent to quiz you on.
