## Change the pace of a game

From the main menu, choose **Mods → Iron Age Brewing → Config**. On a dedicated server, edit `config/ironagebrewing.cfg` while the server is stopped. Restart after changing settings. For multiplayer, keep the server and players' settings in step, particularly for wood variants.

Under **Brewing and drink values**, change **Processing time (tenths)**. Lower numbers make brewing, ageing and distilling faster.

| Setting | Time for a new batch of Ale | Speed |
| ---: | ---: | --- |
| 1 | 2 minutes | Ten times faster |
| 5 | 10 minutes | Twice as fast |
| 10 | 20 minutes | Default |
| 20 | 40 minutes | Half speed |

A batch already underway keeps its saved timer. If you want an unfinished brew to use the new speed, open the foudre and reseal it. This starts its brewing progress over. Leave a finished drink sealed if you're partway to its next age.

| Setting in the file | Default | What it changes |
| --- | --- | --- |
| `drinkTimeMultiplier` | 10 | Processing time in tenths, from 1 to 1,000 |
| `drinkValuePercent` | 100 | Scales drink values and the amount innkeepers offer for a sale |
| `enableDrinkEffects` | true | Whether drinking causes [player effects](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Bottles-and-drinkware) |
| `recoveryTicks` | 1,200 | Time to recover one serving, in ticks. At 20 ticks per second the default is one minute. |

**Optional wood variants** covers Biomes O' Plenty, Natura, Forestry and Immersive Engineering. The switches are on by default and apply when the corresponding mod is installed. Back up an existing world before disabling woods used in your builds. These switches leave [brewing ingredients from Biomes O' Plenty and Natura](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Biomes-O-Plenty-and-Natura-recipes) available.

## Inns

Open **Inns** in the mod configuration or find the `inns` section in `config/ironagebrewing.cfg`. The [Hanging Inn Sign](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Inn-signs-and-innkeepers) marks the centre of each inn.

| Setting | Default | What it changes |
| --- | --- | --- |
| `enableInnkeepers` | true | Turn this off to keep signs as decorations and end existing appointments. |
| `minecraftComesAlive` | true | Allow adult Minecraft Comes Alive villagers to work as innkeepers. Turn this off to use only vanilla villagers. |
| `horizontalRadius` | 16 | Trading distance east, west, north and south of the sign, from 4 to 64 blocks. |
| `verticalRadius` | 8 | Trading distance above and below the sign, from 2 to 32 blocks. |
| `dailyPurse` | 32 | Emeralds each inn can spend per Minecraft day, from 1 to 256. |

Raise `dailyPurse` if an inn runs out of emeralds too early. Raise `drinkValuePercent` under **Brewing and drink values** if you want each delivery to earn more. The first changes the budget and the second changes the price.

## Custom recipes for modpacks

With **CraftTweaker** installed, put a file such as `brewery.zs` in your instance's `scripts` folder. Use the same scripts on the server and clients. The following example makes mead possible with vanilla ingredients in a pack without HarvestCraft. It also changes the first distillation of mead from Honey Spirit to Rum.

```zenscript
import mods.ironagebrewing.Foudre;
import mods.ironagebrewing.PotStill;

Foudre.addRecipe("pack_apple_mead", <liquid:water>, <liquid:ironagefurniture_mead>,
    24000, [<minecraft:sugar> * 32, <minecraft:apple> * 16]);

PotStill.removeRecipe(<liquid:ironagefurniture_mead>);
PotStill.addRecipe(<liquid:ironagefurniture_mead>, <liquid:ironagefurniture_rum>);
```

Leave out the two `PotStill` calls if you want to keep Honey Spirit. The `ironagefurniture_` prefix in liquid names is intentional. The scripting classes use `mods.ironagebrewing`.

### How recipes are matched

- **Foudre** recipes take a unique lowercase ID, input fluid, output fluid, time in ticks and one to four ingredients. The example uses 24,000 ticks, or 20 minutes at normal speed. The processing time setting applies.
- Water requires a full foudre. Other inputs make infusions and keep the loaded volume. Choose a different registered brewing fluid for the output. Use plain liquid names without amounts or tags.
- An ingredient can be an item or an ore dictionary entry such as `<ore:cropWheat> * 3`. Each requirement must fit in one stack. The foudre can collect the amount across slots.
- **Pot still** recipes map one input fluid to a registered spirit. Remove an existing first-pass recipe before replacing it. The still handles the yield and repeated passes.
- Use ordinary CraftTweaker `recipes` methods for workbench recipes such as the foudre block itself.

### Check your changes

1. Put `Foudre.listRecipes();` after the imports in a script and look in `minetweaker.log` for the installed IDs, including add-on recipes.
2. To replace a foudre recipe, remove its ID first. For example, use `Foudre.removeRecipe("ale");` before registering a new `ale` recipe.
3. With the vessels idle, run `/mt reload` and check the recipes in JEI. To undo the example, take its script out of the scripts folder and reload again.
