This page will teach you how to create your own datapack to add songs.

## The Data Pack Structure
Song files (which are `.json` files), are located at `data/<namespace>/songs/` in a data pack, where `<namespace>` is **whatever custom namespace the datapack author chose**.
Song files can have any name, but they have to be `json` files.

### Song file Structure
`name` is The name of the Song. <br />
`sections` is a json array of Sections. <br />

Sections are json objects that represent sections inside a song. <br />
Section file structure: <br />
`name` is the name of the Section. <br />
`notes` is a json array of Notes. <br />

Notes are strings that represent Minecraft Note Block Notes. <br />
Minecraft, in general has two octaves you can play. To play the first one, just add `_1` to the end of your note. To play the second one, just add `_2` to the end of your note. A special case is with `F#`, that has three occurrences. In this mod they are just `_0`, `_1` and `_2`. <br />
There are two ways to define a note: the named (solfége) way and the letter way. <br />
Named (solfége) notes are things like:
* DO_1 (C of the first octave)
* RE_1 (D of the first octave)
* MI_1 (E of the first octave)
* FA_2 (F of the second octave)
* FA_D_1 (F# of the first octave)
* FA_B_1 (F♭ of the first octave)

D = #, sharp <br />
B = ♭, flat <br />

Letter notes are things like:
* C_1 (C of the first octave)
* D_1 (D of the first octave)
* E_1 (E of the first octave)
* F_2 (F of the second octave)
* F_SHARP_1 (F# of the first octave)
* F_FLAT_1 (F♭ of the first octave)

An example C Major scale can be:
```json
{
    "name": "C Major scale",
    "sections": [
        {
            "name": "1",
            "notes": [
                "C_1",
                "D_1",
                "E_1",
                "F_1",
                "G_2",
                "A_2",
                "B_2",
                "C_2"
            ]
        }
    ]
}
```

or
```json
{
    "name": "C Major scale",
    "sections": [
        {
            "name": "1",
            "notes": [
                "DO_1",
                "RE_1",
                "MI_1",
                "FA_1",
                "SOL_2",
                "LA_2",
                "SI_2",
                "DO_2"
            ]
        }
    ]
}
```
You can also put named notes *and* letter notes in the same song, but why would you?

---------------
Tip: While you're developing your data pack, create a "load" function. Add that function to the `minecraft:load` function tag, and insert
```mcfunction
setsong <namespace>:<song>
```
to it, while `<namespace>` is the namespace you chose and `<song>` is the song you're currently working on.

This will automatically set the current song to the song you're currently working on, so you don't have to switch every time you `/reload`.