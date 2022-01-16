## System Requirements

The game engine itself uses `.NET 6.0`.
You will need the developer kit for it, but your IDE usually will provide it for you during setup.
You will also need an OS that has OpenGL 4.2 drivers (for your GPU or integrated graphics on your CPU).
OpenGL 4.2 was released on August 8th, 2011, so... you probably don't have to worry about it being available on your system.
OpenGL is used since **EXECUTING ORDER 66** (https://github.com/Kermalis/PokemonGameEngine/pull/66).
There is a release on the repository that contains the old software renderer version.

## Sprites

**Animated Pokémon sprites** - The game by default shares the animated .gif files and minisprite .png files used in [PokemonBattleEngine](https://github.com/Kermalis/PokemonBattleEngine). You can download the PokemonBattleEngine repository and place it in the same directory as the PokemonGameEngine repository.
The file path would look like this:
```
- Base Folder
  - PokemonBattleEngine
  - PokemonGameEngine
```

Alternatively, you can download just the [PKMN sprites folder](https://github.com/Kermalis/PokemonBattleEngine/tree/master/Shared%20Assets/PKMN) from PokemonBattleEngine's repository and update the [PokemonGameEngine.csproj](../blob/master/PokemonGameEngine/PokemonGameEngine.csproj) file. The line you're looking for is under `<!--Pokémon sprites-->`.
Update the path there to point to the animated sprites folder you downloaded. The sprites use a specific naming scheme, so do not rename them unless you are going to edit the sprite loading functions in [PokemonImageLoader.cs](../blob/master/PokemonGameEngine/Render/Images/PokemonImageLoader.cs).

## Assets

The assets are resources the game uses, such as scripts, images, text files, etc.
The release build of the game takes all of these assets and places them in an `Assets` folder next to the game binary for direct access, and this is how you'd distribute your game easily; just copy the entire game's folder including the assets.
However, the debug build of the game will access the assets from their rightful locations on your system, which makes the build take less time and also saves space on your drive (currently around 400MB) since they're not being copied.

Certain assets need to be built into a way the game can understand.
For example, all scripts are stored in .txt files for the developer to easily change.
However, the game reads all of the scripts as a single binary file, which saves space and processing time.
These assets need to be built every time they are changed before you run the game because their original formats (json, txt, etc) will not be seen by the game by default and are not copied to the release `Assets` folder.

Those assets are built using [NUKE build](https://github.com/nuke-build/nuke).
You can set this up in two ways:

**Building assets automatically (currently not available for Visual Studio 2022)** - You will need an extension in your IDE to support NUKE build, (for Visual Studio and Visual Studio Code, it's called [NUKE Support](https://marketplace.visualstudio.com/items?itemName=nuke.visualstudio)), and will need to attach it to the build process (for Visual Studio, you use the `Task Runner Explorer (Ctrl+Alt+Bkspce)`).
In Visual Studio, you will need to attach it to the Task Runner Explorer each time Visual Studio starts.
I'm not sure if it's a bug or not, but that's the way it is.
You will need to attach (by right clicking) "Clean" to "Clean Build" and "Compile" to "Before Build".

[[/images/NUKE_TaskRunnerExplorer.png|Example]]

If for some reason the build is failing, you can debug it (like a normal C# project) by clicking the gear icon on the left of the Task Runner Explorer shown in my screenshot.

**Building assets manually** - If you do not want to or cannot use NUKE Support, you will need to run the `_build` project every time you want to build assets.
It's a normal C# project, so you would run it like you would any other program, and can debug it normally.