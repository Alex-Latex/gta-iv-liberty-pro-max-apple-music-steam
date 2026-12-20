# Music app behaviours that affect the radio

These are not Liberty Pro Max bugs. They are behaviours of the macOS Music app that this project had to work around, written down in case they help someone else (or Apple).

1. **A song started alone through AppleScript has no queue.** With `play` on one track of a playlist, the queue ("Up Next") stays empty. With repeat set to "all", the same song plays again and again, and the Next button stays on it.
2. **Toggling shuffle off and on refills the queue, but sometimes with only about 5 songs**, and it empties again. It stays like that until the Music app is closed and opened. AppleScript cannot read the queue, so a script cannot tell.
3. **With repeat off, when the queue ends the Music app starts its own endless list** (songs that are not in your playlist). With shuffle off and repeat all, in a test it simply stopped at the end of the song.

What the module does about it: it does not rely on the Music app's queue at all. The game picks the next song (through the placeholder files, see the README), and the module asks the Music app to play exactly that song. It does not force shuffle or repeat. If the Music app's position jumps back, or the song changes by itself, the module treats the song as finished. If the Music app stops, after 3 seconds it plays another song of the playlist.
