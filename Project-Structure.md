# Project Structure
This project functions as a mix of GDScript and C++. Almost all code will be written in GDScript, but the occasional performance intensive bit of code will be written as a GDExtension in C++. The [src](/aviboddu/FasterGame/tree/master/src) folder is for the C++ code, and the [game](/aviboddu/FasterGame/tree/master/game) folder is for the rest of the Godot code. This is the Godot project one opens in the engine.

# Godot Game Structure
The game folder itself is structured in a particular way as well. The [assets](aviboddu/FasterGame/tree/master/game/assets) folder contains all assets (these are tracked with Git LFS). The [levels](aviboddu/FasterGame/tree/master/game/levels) folder contains the levels of the game. The Main scene is at the root of the game folder. The [components]((aviboddu/FasterGame/tree/master/game/components) folder contains the other components of the game, which can broadly be separated into UI (Menus, etc), Player, Miscellaneous and Utils/Singletons.

# C++ Structure
There will likely be only a few classes (2-3), so no folder structure is necessary for the C++ code.