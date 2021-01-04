A song extension pack is a datapack, wrapped around by a Fabric mod, that adds songs.

Official Extension Packs:
* The [Meme Songs](https://github.com/YTG1234/meme-song-extension-pack/) Extension Pack.

## I want to make my own extension pack and get it onto the official list!
You can use [the template](https://github.com/YTG123-Mods/ext-pack-template) for an easy start.

Great! Here are the requirements:
* The maven group shall always be `io.github.ytg1234.songsounds.extpacks`
* The Mod ID (defined in `fabric.mod.json`) *and the archivesBaseName* has to follow the following standard: `<subject>-ext-pack`. `<subject>` is the subject of the pack, e. g. `meme`, `classical` and so on.
* All songs have to be under the `ext` namespace, and in the folder `data/ext/songs/<subject>/`, while `<subject>` is the same thing as above, but can be plural, e. g. `memes`.
* The mod must *NOT* have **any** Java code at all. You can customize `fabric.mod.json`. That means the you may remove the default main entrypoint.
* The mod must depend on `songsounds` version `~4.0`. The mod does not have to depend on `fabric`, as `songsounds` already depends on it.
* If you want to test your songs while developing, add the following to your `build.gradle`, after the `plugins` section:
```gradle
repositories {
    maven {
        url = "https://ytg1234.github.io/maven"
    }
}
```
* And add the following inside the `dependencies` block:
```gradle
modRuntime("io.github.ytg1234:songsounds:4.0.1")
```
* You can also use `modImplementation` if you want access to the classes while developing.
* You may also add a welcome message to the pack, but it must only activate the first time a player joins the specific world. Take a look at the Meme Songs extension pack for an example.