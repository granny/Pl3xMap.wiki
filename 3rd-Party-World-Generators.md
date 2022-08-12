Pl3xMap does support 3rd party world generators, like Terra, with a bit of manual setup.

This guide will go over how to manually setup Pl3xMap to work with Terra.

### Biomes

Terra comes with a large amount of custom biomes that the map will not understand or render. You can see this as a fully blank/black map on the biomes renderer. To fix this, you will need to add all the custom biomes and their colors to the `advanced.yml` file in the `settings.colors.biomes` section.

You can get most (if not all) of the data from inside the pack's zip file in the [biomes/colors.yml](https://github.com/PolyhedralDev/TerraOverworldConfig/blob/master/biomes/colors.yml) file. Just be sure you put the data in the correct format that Pl3xMap will understand (see the overworld list below for an example). If the pack does not come with a list of colors of its own, you will have to make up your own colors.

Here is a compilation of lists already made for you for certain Terra Packs. If you make a list, feel free to add it to the table.

| Terra Pack | Pl3xMap List | Creator |
| --- | --- | --- |
| [Overworld Pack](https://terra.polydev.org/config/community-packs.html#overworld-pack) | https://pastebin.com/isXjFkG7 | [BillyGalbreath](https://github.com/BillyGalbreath) |