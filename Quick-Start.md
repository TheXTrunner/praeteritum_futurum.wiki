# Quick Start: Your First Machine

This guide walks you through setting up a basic smelting machine in survival. By the end, you'll have an automated setup that smelts ores using the Machine Framework.

## What You'll Build

A simple smelting setup with three modules:
- **Inventory Module** - stores raw ores
- **Smelting Module** - smelts the ores with fuel
- **Inventory Module** - collects the smelted output

## Step 1: Get the Machine Framework

Craft a Machine Framework block. This is the core block of the mod - a 3x3 grid where you place modules to build custom machines.

## Step 2: Place the Machine Framework

Place the Machine Framework block on the ground. Right-click to open the interface. You'll see a 27-slot grid (3x3x3).

## Step 3: Craft the Modules You Need

For this setup, you'll need:
- **2x Inventory Modules** - for storing items
- **1x Smelting Module** - for smelting

Craft these using the mod's recipes.

## Step 4: Arrange the Modules

Place the modules in the 3x3 grid. Here's a simple layout:

```
[Empty] [Inventory] [Empty]
[Empty] [Smelting]  [Inventory]
[Empty] [Empty]     [Empty]
```

- Top center: Inventory Module (holds raw ores)
- Center: Smelting Module (does the smelting)
- Right center: Inventory Module (collects smelted items)

The Smelting Module needs to be adjacent to the Inventory modules for them to work together.

## Step 5: Configure Direction Buttons

Click on the Smelting Module to open its overlay. You'll see direction buttons (U/D/L/R) around it.

- Click the **Up (U)** button until it shows **INPUT** - this tells the smelting module to pull ores from the Inventory Module above it
- Click the **Right (R)** button until it shows **OUTPUT** - this tells the smelting module to send smelted items to the Inventory Module on the right

The buttons cycle through modes: DISABLED -> INPUT -> FUEL -> OUTPUT. Keep clicking until you see the mode you want.

## Step 6: Add Fuel

The Smelting Module needs fuel. You have two options:

**Option A:** Use the FUEL mode. Click a direction button (if you have a third Inventory Module adjacent) and set it to FUEL. Place coal or other fuel in that inventory.

**Option B:** If your setup has a fuel slot built in, just place fuel directly.

## Step 7: Load Items and Run

- Open the top Inventory Module and place raw ores (like iron ore) in it
- Make sure you have fuel loaded
- The Smelting Module will automatically start processing

You should see a progress bar on the Smelting Module showing the smelting progress. When complete, smelted items will appear in the output Inventory Module.

## Understanding the Basics

### How Modules Communicate

Modules don't work alone - they need to know which adjacent slots to use. The direction buttons (U/D/L/R) tell each module:
- **INPUT** - pull items from this direction
- **OUTPUT** - send items to this direction
- **FUEL** - pull fuel from this direction
- **DISABLED** - ignore this direction

### The 27-Slot Grid

The Machine Framework has 27 slots arranged in a 3D grid. Modules can only communicate with adjacent slots (up, down, left, right). Plan your layout so processing modules are surrounded by the inventory or IO modules they need.

### IO Modules for External Connection

To connect your machine to external chests or hoppers, use **IO Modules**. They transfer items between the machine's internal inventory and the outside world.

Place an IO Module adjacent to an Inventory Module, then configure its face direction to point at the external chest.

## Next Steps

Once you're comfortable with this basic setup, try:

- **Add a Filter Module** - control which items pass through by setting whitelists or blacklists
- **Chain multiple processing modules** - connect a Smelting Module to a Stonecutter Module for multi-step processing
- **Use blueprints** - copy your working configuration to other machines
- **Try other module combinations** - see [[Modules]] for all available options

## Tips

- Start simple. A single processing module with two inventory modules is enough to learn the basics.
- Use the blueprint system to save configurations you like.
- The Public/Private toggle prevents other players from modifying your machine on multiplayer.
- If something isn't working, check that your direction buttons are set correctly and modules are adjacent.
