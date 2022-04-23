This launcher aims to make modding the game easier. Before this existed, most "mods" were complete rewrites/forks of the base game, meaning you couldn't run multiple at once.

There are 3 launch options:

## Vanilla / No Mods
This is the same as double-clicking the version normally.

## ASM
This is a built-in wrapper made similarly to Mojang's [LegacyLauncher](https://github.com/Mojang/LegacyLauncher), allowing low-level tweaks to be made to the game. Also analogous to a "coremod" in [Minecraft Forge](https://forums.minecraftforge.net/): Allowing direct edits to base bytecode. Intended for version-specific bug fixes or low-level debugging tools.

## Fabric
Using a variation of the [Fabric](https://github.com/FabricMC) API, full mods or small tweaks can be made that are compatible between versions of the game. The coder does not need to mess with any bytecode. Intended for adding things like new items, entities, dimensions/floors, etc.