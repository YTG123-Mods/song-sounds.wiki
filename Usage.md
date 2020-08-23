There aren't a lot of built-in songs in this mod, but there are some.

### How to play a song
* Just play any note on a noteblock, it works even with redstone!
* When you play a note, the mod forces the noteblock to play the next note in the current song!
* Once the song is over, it will just start again.

Note: The mod will completely ignore unknown notes (aside from a little warning in the game console). Useful for when you want to mark where specific lines are in songs. Look at [songsounds:rickroll](https://github.com/YTG1234/song-sounds/blob/master/src/main/resources/data/songsounds/songs/rickroll.json) for an example.

### How to switch songs
This mod adds a command, `/setsong <song>`, which allows you to switch to another song!
You need to have at least permission level 2 (The same permission level as command blocks).

When a custom datapack adds it's own song, you can switch to it with the `<namespace>:<name>` Identifier, where <namespace> what the datapack author chose. But you don't have to remember that, since Auto-Completion is a thing.

Note: You can't switch to the `songsounds:empty` song, it is used internally. <br />
Note 2: Each time you `/reload`, the song is changed to `songsounds:rickroll` and the note and section are turned into `0`.

### How to switch to a specific note
This mod adds a command, `/note <section> <note>`, which allows you to switch to a note (specified by `<note>`), in a section speficied by `<section>`.

That means, the first note of the song will be: `/note 0 0`. This will start the song.
Useful when you're making a data pack and want to continue from where you left off.

### The built-in songs aren't enough for me, I want more!
You can do two things.
1. [Make a custom Data Pack](Datapacks)
1. Download the Song Extension Packs (WIP). Install them like any other mod.