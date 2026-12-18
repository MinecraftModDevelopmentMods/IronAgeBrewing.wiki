You can brew and distil with [a barrel between the two machines](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/The-pot-still). Pipes become useful when you want to draw 128 buckets of water from a pool or send a whole batch to the still in one go.

## Find the ports

Place both vessels before attaching pipes. Walk round to the back, opposite the tap or firebox. The two connections sit diagonally across from each other.

```text
Looking at the BACK of either vessel

┌───────────┬───────────┐
│ INLET     │           │  upper row
├───────────┼───────────┤
│           │ OUTLET    │  lower row
└───────────┴───────────┘
```

Sneak-right-click to fit a connector if the vessel keeps opening. For a straight horizontal connection, face the two backs towards each other and build the still **one block lower** than the foudre.

| Valve | What it does |
| --- | --- |
| **Flood** | Opens the upper inlet and closes the outlet |
| **Drain** | Opens the lower outlet and closes the inlet |
| **Lock** | Closes both ports |

To send a batch to the still, open the foudre, connect the outlet to the idle still's inlet, then select **Flood on the still first** and **Drain on the foudre second**. Use **Lock** when you've moved enough. Sealing the foudre or starting a distillation locks its valve.

The **Fill** and **Drain** buttons in the *Barrel* panel only move liquid to or from a barrel at the front. Use the **Valve** control for pipes at the back.

## Choose a water supply

The foudre accepts water through its inlet. You'll need something to collect or pump the water. Set the open foudre to **Flood** after connecting the line.

| Mod | How to supply water |
| --- | --- |
| basePower with baseSteam, or Power Advantage with Steam Advantage | Supply steam to a Steam Pump. Connect its fluid output to the inlet using the matching family's fluid pipes. Keep water beside the foot of the intake. |
| Mekanism | Power an Electric Pump directly above a water source. Run Mechanical Pipes from the top of the pump to the inlet. Leave the pipes on **Normal**. |
| Thermal Dynamics | Run Fluiducts from an open water barrel. Put a Servo on the barrel end and set redstone control to **Ignored**. Refill the barrel as needed. |
| Extra Utilities 2 | Face a Transfer Node (Fluids) down over one corner of a 2 × 2 pool of water sources. Give it **Upgrade Mining** and Grid Power. Fit the first Transfer Pipe into the node itself. |
| Actually Additions | Point a Fluid Collector into a corner of a 2 × 2 pool. Link Fluid Laser Relays on its back and the inlet using a Laser Wrench. Leave both on **Both Directions**. |
| Pressure Pipes | Point a High Pressure Pump into the inlet. Put an Infinite Water Source against the intake and power the pump with redstone. |

## Moving drinks

The open outlet can push up to **1,000 mB every eight ticks**. The receiving pipe may accept less. Networks that extract liquid themselves can also pull from the open outlet.

### basePower and Power Advantage

Use basePower fluid pipes with baseSteam, or the original Power Advantage pipes with Steam Advantage. Pick one family for your pack. For a drink line, connect the two ports directly. The foudre can supply the pipes without another steam pump.

### Immersive Engineering

Run **Fluid Pipes** directly between the vessels. An unpressurised connection can take just 50 mB per offer, so watch the gauges before assuming the line has stalled.

**Keep Fluid Pumps on water lines.** The pump in 0.10-61 can lose the age and distillation details of a drink. Brewing blocks a tagged drink at a directly attached pump. It can't protect a batch from a pump farther down the line.

### Ender IO

Use **Ender Fluid Conduits**. Set the foudre connection to **Extract** and **Always active**. Set the still connection to **Insert**. Check that the two connections use the same channel.

### Mekanism and Thermal Dynamics

Plain **Mechanical Pipes** on Normal or plain **Fluiducts** can carry a drink straight to the still. A Servo is useful for pulling from an ordinary barrel. You can leave it off a line fed by the foudre itself.

Empty the line before changing batches. Mekanism 9.2.4.103 can combine different grades of the same drink in a pipe and keep the first batch's details.

### Extra Utilities 2

Put a **Transfer Node (Fluids)** against the outlet. Fit the first **Transfer Pipe** inside the node's block, then continue to the still. Keep the node away from redstone power.

### Translocators

Leave one block of air between the backs and put the still one block lower. Fit a **Liquid Translocator** on each port in the same gap. With an empty hand, right-click the middle of the still's plate to recess it. Leave the foudre's plate raised. Glowstone dust on the raised plate speeds up transfers.

### Actually Additions

Link a **separate pair** of Fluid Laser Relays on the outlet and inlet with a Laser Wrench. Both Directions works between the two machines. For extraction from an ordinary barrel, use a Compass to set its relay to **Only out of adjacent Blocks** and the destination relay to **Only into adjacent Blocks**.

### XNet

Attach a Connector to each port and join them with matching Network Cable. Connect a powered Controller. Create and enable a **Fluid** channel. Set the foudre to **EXT** and the still to **INS**. Check for an orange **E** and blue **I** on the channel and make sure both connector faces are enabled.

### Refined Storage

Attach an **Importer** to the outlet and an **Exporter** to the inlet. Connect both to a powered network with fluid storage. Switch both devices from **Items** to **Fluids**. Leave the Importer unfiltered and set the Exporter filter with a bottle from the batch. Use **Compare NBT** to match exact age and distillation details.

### Pressure Pipes

Leave three blocks between the backs and put the still one block lower. Line up **High Pressure Input → High Pressure Pipe → High Pressure Output** from the foudre to the still. Point both connectors towards the still. The foudre supplies this line without a powered pump.

## Changing batches

Lock the source first. Leave the receiving inlet open while the line empties. Ducts, nodes and storage networks can still deliver fluid they've already taken. Empty the still's input before changing grades of the same drink, as compatible inputs can combine and keep the first age.

[Still no flow? Check the valves and connections.](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Troubleshooting)
