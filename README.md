# BlockBuilder

Plan your build block by block in 3D, then export it as an mcfunction for Minecraft Bedrock.

![BlockBuilder: a small wooden house on a 3D grid](images/opengraph.png)

BlockBuilder is a building tool in the spirit of Blockbench, made for builders. Every block is 1 × 1 × 1 and sits on a whole-number grid. You place blocks from a creative-style inventory, turn the view around, and when the build is done you export the commands that make it appear in your world.

**Open it:** <https://masteraatib.github.io/BlockBuilder/>

| Version | For | Link |
| --- | --- | --- |
| PC | Mouse and keyboard | [tool_pc.html](https://masteraatib.github.io/BlockBuilder/pages/tool_pc.html) |
| Phone | Touch screens (phones and tablets) | [tool_mobile.html](https://masteraatib.github.io/BlockBuilder/pages/tool_mobile.html) |

## What you can do

- Build with more than 200 Bedrock blocks, sorted into All, Stone, Wood, Colours, Nature, Glass & light, Slabs and Stairs, with search.
- Slabs (bottom, top, double), stairs (facing, upside down) and logs (axis) keep their shape in the export.
- Draw straight lines of blocks, fill a box, copy and paste parts of a build, swap one block for another.
- Hide the layers above a height to build the inside of a house.
- Switch between 3D, top, front and side views. Grid sizes: 16, 32, 64 and 128.
- Undo and redo.
- Your work is kept in the browser as you go.
- Save to a `.json` file and open it again later.
- Export an `.mcfunction` file.
- Use your own `.webp` textures (see [Your own textures](#your-own-textures)).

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
| Place / Break | Toggle at the bottom left |
| Straight line | Turn Shift on, then drag. A tap continues from the last block |
| Move the view with one finger | Turn Pan on |
| Choose a block | Blocks button at the bottom right |
| Load, Save, Save as, Export | Top bar |
| New, Textures, views, grid size, layers, help, home page | The three dots at the top right |

## Saving and exporting

**Save** writes a `.json` file. It lists every block with its Bedrock ID and position, and it explains its own format, so you can also give the file to an AI. Positions are `[x, y, z]`: x goes east, y goes up, z goes south, and 1 unit is 1 block.

```json
{
  "format": "blockbuilder",
  "version": 1,
  "name": "My build",
  "guide": "Minecraft Bedrock block IDs. pos is [x, y, z]: x goes east, y goes up, z goes south, ...",
  "grid": 32,
  "blocks": [
    {"id":"stone_bricks","pos":[10,0,10]},
    {"id":"oak_stairs","pos":[10,1,10],"half":"bottom","facing":"north"}
  ]
}
```

**Export mcfunction** turns the build into commands:

1. Press **Export**, choose where the build starts relative to you, and download the file (or copy the commands).
2. Put the file in your behaviour pack's `functions` folder and reload the world.
3. Stand where the build should begin and run `/function <name>`. The build goes east and south from where you stand.

Options in the export window:

- **Join rows with /fill** merges neighbouring blocks into fewer `/fill` commands (each covers at most 32,768 blocks).
- **Clear the area first** empties the space before building.
- Builds with more than 10,000 commands are split into parts (`name_1`, `name_2`, ...). Run the parts in order without moving.

On Chrome and Edge for desktop, and Chrome 132 or newer on Android, **Save as** opens a real file picker and later **Save** writes to the same file. Other browsers, including Safari on iPhone, download a copy and ask for a file name.

## Your own textures

Use **Textures** to load your own images in place of the built-in ones.

- Files must be `.webp` and square, at 4, 8, 16, 32 or 64 pixels.
- To load many at once, name each file like its texture, for example `oak_planks.webp`.
- **Show all at 8×8** previews how every block looks at a low resolution.
- Changes show only in your own browser. To show them to everyone who opens your site, press **Download textures.js** and upload that file into the `pages` folder, next to the two tool files.

Bedrock resource packs use PNG or TGA, so these textures change how the tool looks. They are not exported into a pack.

## Works offline

Each tool is a single HTML file with everything inside it, including the 3D library. It does not load anything from other sites, so once a tool is open it keeps working with no internet: placing, saving and exporting all happen in your browser. You can also save a tool file to your device and open it from there.

Opening the site again later with no connection needs a service worker, which this project does not have yet.

## Files in this repo

```
index.html            Home page
pages/
  tool_pc.html        The tool for PC
  tool_mobile.html    The tool for phones and tablets
images/
  hero.mp4            Looping video on the home page
  opengraph.png       Preview picture shown when the link is shared
  blockbuilder_*.webp Logo and favicon
```

## Credits

3D drawing uses [three.js](https://threejs.org) (MIT licence), included in each tool file.
