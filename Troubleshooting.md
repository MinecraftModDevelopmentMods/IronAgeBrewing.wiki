## I can't place the foudre or still

Both need a **2 × 2 × 2** space and a solid floor under all four lower blocks. Place on the top face of a floor block. Leave room at the front for barrels and at the back for pipes.

## The foudre recognises the recipe but nothing is brewing

For water recipes, check the exact level. **128,000 mB** is a full foudre. A recipe name can appear before there's enough water to start. Add the remaining water and select **Seal**. Leave the area loaded.

For an [infusion](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Infusions-and-liqueurs), check that the correct drink is in the tank and there's at least 250 mB of it. If the screen says **Infusion complete**, open the foudre before starting the next step.

## I can't make mead

Start with **128,000 mB of water**. In Brewing 0.1.2.110021 you can use **32 Filled Honeycombs** from [Biomes O' Plenty](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Biomes-O-Plenty-and-Natura-recipes#mead-and-spiced-mead) or **32 honey or honeycombs** from [Pam's HarvestCraft with the furniture add-on](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/HarvestCraft-recipes). Vanilla Minecraft 1.10.2 and Natura alone have no honey for this recipe. Check JEI if your pack supplies a [custom recipe](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Configuration-and-CraftTweaker).

## I can't find or edit the inn sign

Search Creative for **inn sign**. The item is called **Hanging Inn Sign** and first appears in Iron Age Brewing 0.1.2.110021. You can also [craft it from a sign, iron and planks](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Inn-signs-and-innkeepers#craft-and-hang-the-sign).

Only the player who placed the sign can manage it. Use the same player account and **sneak-right-click with an empty hand** to edit it. A normal right-click on a staffed sign dismisses the innkeeper.

## The sign can't find a villager

Bring an available adult close to the sign. Children, villagers already trading and villagers working at another inn won't take the job. For Minecraft Comes Alive, choose an awake adult and check the [Inns settings](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Configuration-and-CraftTweaker#inns). If the sign always opens the text editor, check that innkeepers are enabled and that you're standing upright.

## My innkeeper won't trade

Right-click the **villager** while they're awake. Stand within eight blocks of them and make sure you're both inside the inn's boundaries. By default that means within 16 blocks of the sign in each horizontal direction and eight vertically.

If **Sell lot** is greyed out, compare the offer with the emeralds left today. Add more drinks to reach one whole emerald, or split a large delivery to fit the budget. The [innkeeper guide](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Inn-signs-and-innkeepers#sell-your-drinks) shows the trade window.

## Fill does nothing

**Fill fills the barrel.** Select it when the machine has liquid to give. **Drain empties the barrel** into the machine. To put water from a barrel into a foudre, use **Drain**.

- Place an ordinary, unsealed barrel directly in front of the bottom row of the machine. Look for its name and gauge in the barrel panel.
- Open the foudre or let the still finish. Check that the source has liquid and the destination has room. Try an empty barrel if the liquids differ.
- Use the **Valve** control for [pipes at the back](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Pipes-and-automation). The barrel panel works at the front.

## The pot still won't start

- A first run needs at least **6,000 mB** of a compatible drink, wash or mash. Water won't distil.
- Add enough fuel to finish the whole run. Four coal will cover a 16,000 mB charge at the default speed.
- Empty the output before starting a new input batch. To distil the output again, leave the input empty.
- A second run needs at least 1,000 mB and a third needs 500 mB. See [the yield table](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/The-pot-still).

## My drink won't age any further

Check the [ageing table](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Ageing-and-storage). Mature is the final stage for ale, while wine and spirits can reach Vintage. If another stage is available, keep the vessel sealed. Opening it resets progress within the current stage.

## My pipes won't move liquid

1. Check the rear ports. The high one takes liquid in. The low one sends it out.
2. Open the foudre and make sure the still is idle. Set the destination to **Flood**, then the source to **Drain**.
3. Check redstone control, power, direction and filters on the connecting blocks. For a water supply, make sure something actually collects the water from the pool.
4. If the destination is full, liquid may be waiting in a duct or network. Let it empty before changing drinks.

See [instructions for each pipe mod](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Pipes-and-automation). If a problem persists, [open an issue](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/issues) with your mod versions, the liquid and amounts at both ends, and a view of the connections and valve settings.
