importance: 2

---

# Break the checksum

In a copy of your bookmarks repo (`cp -r ~/bookmarks /tmp/bookmarks-copy`), delete the `lib` folder and change one character of the `SHA256` value in `build.sh`. Run `./build.sh`.

What happens, and what's left in `lib/`? Why does `build.sh` download to a `.part` file first instead of straight to the final name?
