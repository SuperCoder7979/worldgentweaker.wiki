# Scripting
World Gen Tweaker uses a simple language for it's scripting. It's very easy to follow as it is interpreted line by line.

## Starting a tweak
You start a tweak by using the `tweak` keyword. the format goes like this:
`tweak <tweaktype> <id>`. Currently the only tweak type implemented is `biome`. The id you provide is the registry id of the biome. If you wanted to tweak the plains biome, you would use the line `tweak biome minecraft:plains`. You can also target modded biomes.

## Applying tweaks
Once you have started a tweak, you can apply more tweaks using the `apply` keyword. The format goes like this:
`apply <type> <data>`. Currently, the available types are `depth`, `scale`, `temperature`, `downfall`, `skycolor`, `watercolor`, `waterfogcolor`, `fogcolor`. The data you provide needs to be a decimal or a hex color, based on the type.

## Finalizing a tweak
Just make a line with the word `end`. That's it. World Gen Tweaker will execute the tweaks after it has finished reading every tweak file.