importance: 5

---

# Green, then red

Get `./test.sh` to print `All tests passed.` in your bookmarks repo.

Then see what a failure looks like. Without an agent, change one rule in `Urls.normalize` (for example, stop removing the fragment), run `./test.sh` again, and read the output. What does it print, and what is the script's exit status (`echo $?`)? Undo the change with `git restore src/`.
