# Scripting
World Gen Tweaker uses a simple language for it's scripting. It's very easy to follow as it is interpreted line by line. Tweaks use the extension `.wgt` and are in plaintext. They should be in the folder `config/worldgentweaker/tweaks/`. World Gen Tweaker will read every tweak file in the folder, and the folders in that folder.

## Starting a tweak
You start a tweak by using the `tweak` keyword. the format goes like this:
`tweak <tweaktype> <id>`. Currently the only tweak type implemented is `biome`. The id you provide is the registry id of the biome. If you wanted to tweak the plains biome, you would use the line `tweak biome minecraft:plains`. You can also target modded biomes.

## Applying tweaks
Once you have started a tweak, you can apply more tweaks using the `apply` keyword. The format goes like this:
`apply <type> <data>`. Currently, the available types are `depth`, `scale`, `temperature`, `downfall`, `skycolor`, `watercolor`, `waterfogcolor`, `fogcolor`. The data you provide needs to be a decimal or a hex color, based on the type.

## Finalizing a tweak
Just make a line with the word `end`. That's it. World Gen Tweaker will execute the tweaks after it has finished reading every tweak file.

## Misc
You can make comments by starting a line with `//`. It's not possible to have mid-line comments because ~~I am lazy~~ technical reasons.

## Example
Here's an example with every type of tweak. You can make tweaks with just a few tweak types if you want.
```
// Here is an example tweak

tweak biome minecraft:plains
apply depth -0.3
apply scale 0.6
apply temperature 1.5
apply downfall 0.4
apply skycolor #1342ee
apply watercolor #3498dd
apply waterfogcolor #3498dd
// Note: fog color only applies in the nether.
apply fogcolor #ff0032
end
```