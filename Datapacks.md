This page will teach you how to create your own datapack to add songs.

## The Data Pack Structure
Song files (which are `.json` files), are located at `data/<namespace>/songs/` in a data pack, where `<namespace>` is **whatever custom namespace the datapack author chose**.
Song files can have any name, but they have to be `json` files.

### Song file Structure

**Tip: If you want IDE suggestions while editing/creating Song Sounds songs, set the `$schema` field of the Json file to `https://github.com/YTG1234/schemas/raw/main/schemas/songsounds/song.json`**.

`name` is The name of the Song. <br />
`sections` is a json array of Sections. <br />

Sections are json objects that represent sections inside a song. <br />
Section file structure: <br />
`name` is the name of the Section. <br />
`notes` is a json array of Notes. <br />

Notes are strings that represent Minecraft Note Block Notes. <br />
Vanilla Minecraft has a limit to how many notes you can play, but Song Sounds [removes this limit](https://github.com/YTG123-Mods/song-sounds/blob/master/src/main/java/io/github/ytg1234/songsounds/mixin/SoundSystemMixin.java). So, in Song Sounds, there are four octaves. To play the first one, just add `_0` to the end of your note. To play the second one, just add `_1` to the end of your note. It's the same with `_2` and `_3`.<br />
There are two ways to define a note: the named (Solfége) way and the letter way. <br />
Named (Solfége) notes are things like:
* DO_1 (C of the second octave)
* RE_1 (D of the second octave)
* MI_1 (E of the second octave)
* FA_2 (F of the third octave)
* FA_D_1 (F# of the second octave)
* FA_B_1 (F♭ of the second octave)

D = #, sharp <br />
B = ♭, flat <br />

Letter notes are things like:
* C_1 (C of the second octave)
* D_1 (D of the second octave)
* E_1 (E of the second octave)
* F_2 (F of the third octave)
* F_S_1 (F# of the second octave)
* F_F_1 (F♭ of the second octave)

An example C Major scale can be:
```json
{
  "name": "C Major scale",
  "sections": [
    {
      "name": "1",
      "notes": [
        "C_0",
        "D_0",
        "E_0",
        "F_0",
        "G_1",
        "A_1",
        "B_1",
        "C_1",
        "D_1",
        "E_1",
        "F_1",
        "G_2",
        "A_2",
        "B_2",
        "C_2",
        "D_2",
        "E_2",
        "F_2",
        "G_3",
        "A_3",
        "B_3",
        "C_3"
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
                "DO_0",
                "RE_0",
                "MI_0",
                "FA_0",
                "SOL_1",
                "LA_1",
                "SI_1",
                "DO_1",
                "..."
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