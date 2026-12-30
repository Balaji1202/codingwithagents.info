Often the agent answers `2048` straight from the copy already in its context, without reading the file again. That answer was true when it read the file and is now wrong. Some agents reread a file before answering, or the harness notices the file changed and tells the model; then you'll get `4096`. Either way, you can't tell which happened without looking at whether it made a read call.

The lesson: the agent's knowledge of a file is a snapshot from when it last read it. After you edit files yourself, say so: "I changed `Urls.java`; reread it before you continue." This matters most when you and the agent take turns on the same code, for example when you write the core logic yourself and ask it to review.

Undo with `git restore src/bookmarks/Urls.java`.
