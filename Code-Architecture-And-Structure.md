### High level structure:

* `KSS.Core` - The absolute core of the game. Things that are fundamental to the game, if removed, the game will not run.
* `KSS` - A set of "vanilla" components and systems, that should be able to be replaced with modded counterparts easily. These define the specific implementations. The game should run with any of the systems from this assembly removed.
* `KSS.UI` A set of vanilla UI components for displaying objects from the `KSS` assembly.


### GameObject structure:
Root objects have the components.
Their children are for vfx / markers


### Some other concepts:

`Functionality` is kind of like KSP's `PartModule`, except it's not restricted to only parts, and can be placed on any object.