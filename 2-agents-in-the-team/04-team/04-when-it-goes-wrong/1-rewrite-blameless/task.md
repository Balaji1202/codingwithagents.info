importance: 4

---

# Make it blameless

Here's a first draft of an incident review written in a hurry:

> **Root cause:** Priya used an agent to "clean up" the URL normalization code and didn't check its work. The agent removed the lowercase step for hosts, so `Example.com` and `example.com` were saved as different bookmarks for a week. Priya should have read the diff properly. The reviewer, Tom, also missed it. Action: be more careful with AI code.

Rewrite it as a blameless review: summary, contributing factors (at least four), and action items that would actually prevent or detect this next time.
