1. **Rotate the password now.** Change it for the `app` role on that database (or ask whoever owns it to), and update the places that legitimately use it. Until then, assume someone else could use it.
2. **Tell the team** that owns the database, briefly and without drama: what leaked, where it went (your agent session, and therefore the model provider), and that it's been rotated.
3. **Clean up locally**: delete or redact the session transcript that contains it, if your tool stores one.
4. **Check the access logs** for the database, if they exist, for connections you don't recognize between the leak and the rotation.
5. **Fix the path.** The log printed a full connection string with the password in it: that's worth fixing in the code that logs it, so it doesn't happen to the next person. And make a habit of reading logs before pasting them.

What you *don't* do: decide it's fine because "it's only dev" or "the provider doesn't train on it". You can't verify either for every copy, and rotating takes minutes.
