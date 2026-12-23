**The editor notices when a file changes underneath it.**

### Changed on disk

Until now, if something else rewrote the file you had open — a `git checkout`, a formatter, another editor — Sentinel-IDE never noticed, and the next **Ctrl+S** put your stale copy straight over the top. Nothing warned you.

Now, when you come back to the window, it checks:

- **With nothing unsaved**, the file simply reloads, and the caret stays on the line it was on. You are told in the status bar. There is no prompt, because there is nothing to decide.
- **With unsaved edits**, you get a choice: **Reload** takes the version on disk and discards your edits, or **Keep my edits** leaves your buffer alone and lets your next save overwrite the file. Keep is the default, including if you press Enter without reading — Reload is the one that destroys typing, so it never happens by accident.
- **If the file was deleted**, you are told, and nothing is thrown away. Saving writes your buffer back and recreates it.

A rewrite that changed no actual bytes raises nothing at all. That matters more than it sounds: checking out the branch you are already on moves every timestamp without changing a line, and a warning that is usually wrong is one you learn to click past without reading.

### One limit, stated

The check runs when the window becomes active again. A file that changes while Sentinel-IDE is already the window you are looking at is not noticed until you switch away and back.

### Also

Nothing else changed. This release is otherwise identical to 0.1.15.
