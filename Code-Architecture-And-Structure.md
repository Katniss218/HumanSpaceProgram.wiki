### High level structure:

`Core` - The absolute core of the game
`KSS` - a set of "vanilla" components and systems, that should be able to be replaced with modded counterparts easily.


### GameObject structure:
Root objects have the components.
Their children are for vfx / markers


### Some other concepts:

`Functionality` is kind of like KSP's PartModule, except it's not restricted to only parts, and can be placed on any object.