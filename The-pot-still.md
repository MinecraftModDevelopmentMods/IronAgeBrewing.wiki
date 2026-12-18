A **pot still** turns a fermented drink, wash or mash into a spirit. You can distil Fresh Ale straight into whisky, so there's no need to wait for the ale to mature first.

Combine an **empty foudre** and a **furnace** anywhere in the crafting grid. Make a spare foudre for this so you can keep your original one for brewing. The still needs a solid 2 × 2 base and two blocks of height.

## Make apple brandy without pipes

Brew 64 apples in a full [foudre](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Brewing-in-a-foudre). Once the cider is ready, open the foudre. Set the two machines facing each other with a single block of space between them.

```text
Top view

[Foudre] [Foudre]
[ Front] [ Front]
    ↓
[Barrel] [ You  ]
    ↓
[ Front] [ Front]
[ Still] [ Still]
```

1. Place an empty, unsealed [barrel](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Ageing-and-storage) at floor level in the gap. It should touch the front of both machines.
2. At the foudre, select **Fill** in the barrel panel. Watch the barrel gauge rise.
3. At the still, select **Drain** in the barrel panel. The cider moves into the still. Repeat if you'd like a bigger batch.
4. Put furnace fuel in the fuel slot. The still needs enough for the **entire run** before **Start** lights up. A single full barrel of cider takes four pieces of coal at the default speed.
5. Press **Start**. Once distillation finishes, fill bottles or use **Fill** to put the brandy into an empty barrel. For another pass, leave the brandy in the still.

## Yield and strength

One bucket is 1,000 mB. The input tank holds 128,000 mB and the output tank holds 24,000 mB. The still processes the whole charge, rounding the result down to the nearest whole mB.

| Pass | Minimum input | Yield | Example starting with 12 buckets of cider |
| --- | ---: | ---: | --- |
| First | 6,000 mB | One sixth | 12,000 mB → 2,000 mB of apple brandy |
| Second | 1,000 mB | One quarter | 2,000 mB → 500 mB of double-distilled brandy |
| Third | 500 mB | One half | 500 mB → 250 mB of triple-distilled brandy |

To run the same spirit again, leave the input tank empty, add fuel and press **Start**. Three passes is the limit. A minimum-sized first run gives you enough for a second pass but too little for a third.

At the default speed, a run takes **5 minutes** for up to 32 buckets and **20 minutes** for a full still. Fuel is taken when the run starts. Empty the output before loading a different batch.

**Try next** · [Barrel-age your brandy](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Ageing-and-storage) · [Infuse a spirit](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Infusions-and-liqueurs) · [Connect pipes](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Pipes-and-automation)
