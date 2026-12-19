# BlockBuilder

Plan your build block by block in 3D, then export it as an mcfunction for Minecraft Bedrock.

![BlockBuilder: a small wooden house on a 3D grid](images/opengraph.png)

BlockBuilder is a building tool in the spirit of Blockbench, made for Minecraft builders. Every block is 1 × 1 × 1 and sits on a whole-number grid, just like in the game. Place blocks from a creative-style inventory, turn the view around, and when the build is done, export the commands that make it appear in your world.

It runs in your browser on PC, phone and tablet. There is nothing to install and no account to make.

**Open it:** <https://masteraatib.github.io/BlockBuilder/>

| Version | Best for | Link |
| --- | --- | --- |
| Desktop | PC or laptop with a mouse and keyboard | [Open desktop version](https://masteraatib.github.io/BlockBuilder/pages/tool_pc.html) |
| Mobile | Phones and tablets | [Open mobile version](https://masteraatib.github.io/BlockBuilder/pages/tool_mobile.html) |

## What you can do

- Build with over 200 Bedrock blocks, sorted into Stone, Wood, Colours, Nature, Glass & light, Slabs and Stairs, with search.
- Slabs (bottom, top, double), stairs (facing, upside down) and logs (axis) keep their shape in the export.
- Draw straight lines of blocks, fill a box, move, copy and paste parts of a build, and swap one block for another.
- Hide the layers above a height to build the inside of a house.
- Switch between 3D, top, front and side views, with grid sizes of 16, 32, 64 and 128.
- Undo and redo. Your work is kept in the browser as you go.
- Save to a `.json` file and open it again later.
- Export an `.mcfunction` file that Minecraft can run.
- Use your own `.webp` textures.

## Build it in Minecraft

1. Press **Export mcfunction**, choose where the build starts relative to you, then download the file or copy the commands.
2. Put the file in the `functions` folder of a behaviour pack. Turn the pack on for your world and allow cheats.
3. Stand where the build should begin and run `/function <name>`. The build grows east and south from where you stand. Stay close during large builds so the area is loaded.

Options in the export window:

- **Join rows with /fill** merges neighbouring blocks into far fewer commands.
- **Clear the area first** empties the space before building.
- Very large builds are split into parts (`name_1`, `name_2` and so on). Run the parts in order without moving.

## Controls on PC

| Action | Control |
| --- | --- |
| Use the current tool | Left-click |
| Remove a block | Right-click |
| Hold the block you clicked | Middle-click |
| Turn the view / slide the view | Drag / right-drag |
| Zoom | Scroll |
| Fly around, down and up | W A S D, Q E |
| Choose a hotbar slot | 1 to 9 (click a block in the list to put it in that slot) |
| Tools: place, erase, move, box, swap, pick | B, X, V, F, G, I |
| Straight line | Hold Shift and drag (right button removes). Shift + click continues from the last block |
| Turn stairs or the selection / switch slab half | R / T |
| Move the selection by 1 block | Arrow keys, Page Up, Page Down |
| Copy, paste, duplicate the selection | Ctrl + C, V, D |
| Undo, redo | Ctrl + Z, Ctrl + Y |
| Save, save as | Ctrl + S, Ctrl + Shift + S |

## Controls on phone

| Action | Control |
| --- | --- |
| Place a block (or break one in Break mode) | Tap |
| Turn the view | Drag with one finger |
| Move the view and zoom | Two fingers: drag to move, pinch to zoom |
| Switch between placing and breaking | Place / Break toggle in the bottom bar |
| Straight line | Turn Shift on, then drag. A tap continues from the last block |
| Move the view with one finger | Turn Pan on |
| Choose a block | Blocks button in the bottom bar |
| Load, Save, Save as, Export | Top bar |
| New, Textures, views, grid size, layers, help | The More menu |

## Save, share and change builds with AI

**Save** writes a `.json` file that lists every block with its Bedrock ID and position. Positions are `[x, y, z]`: x goes east, y goes up and z goes south, and 1 unit is 1 block. The file explains its own format, so you can also hand it to an AI. A shortened example:

```json
{
  "format": "blockbuilder",
  "version": 1,
  "name": "My build",
  "grid": 32,
  "blocks": [
    {"id": "stone_bricks", "pos": [10, 0, 10]},
    {"id": "oak_stairs", "pos": [10, 1, 10], "half": "bottom", "facing": "north"}
  ]
}
```

To change a build with AI, save it, send the `.json` to an AI and ask for a change, such as "add a chimney". Save its answer as a `.json` file and open it in BlockBuilder to check it before you export.

On desktop Chrome and Edge, and recent Chrome on Android, **Save as** opens a real file picker and later **Save** writes to the same file. Other browsers, including Safari on iPhone, download a copy and ask for a file name.

## Your own textures

Want to see your builds with your own look? Open **Textures** and load square `.webp` images at 4, 8, 16, 32 or 64 pixels. Name each file like its texture, such as `oak_planks.webp`, to load many at once. **Show all at 8×8** previews how every block looks at a low resolution.

Textures change how the tool looks in your browser. They are not exported into a resource pack.

## Works offline

Each tool is a single file with everything inside it, including the 3D engine. Once it is open it keeps working without internet: placing, saving and exporting all happen in your browser. Your builds never leave your device.

## Credits and legal

3D drawing uses [three.js](https://threejs.org) (MIT licence), included in each tool.

BlockBuilder is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.
