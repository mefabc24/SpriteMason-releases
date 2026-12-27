# SpriteMason

A local pixel-art compiler and Windows studio for JSON-defined sprites. Model a scene in 3D, edit the same JSON as code and see the finished pixels beside it. No account and no telemetry. Studio goes online only to look for updates, which you can turn off.

![The foundry in the Visual workspace, with the 3D model on the left and the rendered sprite on the right](docs/studio.png)

- **Two workspaces, one document.** Visual and Code share tabs, preview and undo.
- **3D modeling.** Extrude, inset, bevel and cut meshes, with materials per face.
- **Pixel-aware rendering.** Exact 2:1 stairs, seeded textures, shadows and outlines.
- **One model, many views.** Isometric, top-down, front, side and tilted sprites from the same definition.
- **Sets of assets.** Facings, variants, animation frames, terrain tiles, sheets and atlases.
- **Made for LLMs.** One guide contains everything a model needs to write a sprite, and coding agents can use SpriteMason as [tools over MCP](#connect-an-ai-agent).

![Four buildings rendered at 3×](docs/houses.png)

## Start here

Download `SpriteMason_VERSION_x64-setup.exe` from the latest [release](https://github.com/mefabc24/SpriteMason-releases/releases/latest), install it and open SpriteMason. The installer contains Studio and the command line tool. Pick an example from the library, or copy this definition and press **Ctrl+Shift+V**:

```json
{"version":1,"name":"Paving","canvas":[64,40],"anchor":[32,24],
 "materials":{"paver":{"texture":"stone","color":"#b3a38f"}},
 "nodes":[{"kind":"plane","material":"paver"}]}
```

**Ctrl+S** saves the JSON and **Ctrl+E** exports a PNG. The **Authoring guide** in Studio explains the format, with search and examples to open.

## A tour of Studio

### Code

Edit JSON with completion, diagnostics and a live preview. Seven color themes are included, each with a dark and a light mode.

![The temple in the Code workspace with several open documents, in light mode](docs/studio-light.png)

### Visual

Work in 2D, 3D or both side by side. Select a shape and press **G**, **R** or **S** to move, rotate or scale it. Press **Tab** for Edit Mode, where you shape vertices, edges and faces.

![Extruding a roof face in Edit Mode, with the material and mapping of the face in the inspector](docs/studio-edit.png)

### Pixels

Press **P** to draw on the finished sprite with pencil, eraser, fill, line and shapes. Work on several layers and hide them when needed. Corrections are stored beside the model, for each view on its own, and never change its shapes. New sprite also opens blank pixel canvases.

![Render, pixel corrections and result of five examples](docs/pixel-overlays.png)

### Animation and terrain

Add keyframed clips in JSON, play them in Studio and export all frames with one size and anchor. Terrain tiles join without seams, also between two materials.

![All frames of the two pinwheel clips](docs/animation-frames.png)

![Two terrain mosaics built from separately rendered corner variants of grass and dirt](docs/terrain-mosaic.png)

## Request a sprite from an external LLM

1. Save the guide with `cmd /c "spritemason guide --full > LLM_GUIDE.md"` and attach it. No other file is needed.
2. Describe the asset, its style, footprint and size. For a revision, include the current JSON.
3. Copy the returned object and press **Ctrl+Shift+V** in Studio.
4. To correct it, send the current JSON back with any error message and one specific visual goal.

> Use the attached SpriteMason v1 guide. Return one standalone JSON object for a windswept juniper growing from pale split rock. Use a 1 × 1 footprint, a 64 × 32 diamond and room for a rightward shadow. Use cool green shadows, warm tips and no imported images. Check the budget and omit Markdown.

SpriteMason never sends files to a model.

## Command line

`spritemason` uses the same renderer, runs from any folder and writes where you tell it, for example into the assets of a game. The installer contains it since 0.3.0 and adds it to PATH. Open a new terminal after the installation. For build machines, `spritemason-cli_VERSION_x64-windows.zip` in each [release](https://github.com/mefabc24/SpriteMason-releases/releases/latest) contains the tool alone.

```powershell
spritemason render art/bakery.json -o assets/buildings/bakery.png --crop --metadata
spritemason batch art/townhouse.json --facings 0,1,2,3 -o assets/buildings
spritemason batch art/pinwheel.json --clip spin --crop -o assets/pinwheel
spritemason atlas art/tree.json art/townhouse.json --crop -o assets/scene.png
spritemason batch art --recursive --metadata --force -o assets/sprites
```

The last command builds a whole folder tree and leaves unchanged files alone. Put shared materials, light and components into `art/spritemason.json`, which every command finds by itself. `spritemason guide build` has a build script and instructions for coding agents.

The executable explains itself offline, so a coding agent needs no other documentation. Tell it to start with `spritemason guide`.

```powershell
spritemason guide                              # start page with a list of topics
spritemason guide art-direction                # how sprites come to look good
spritemason guide terrain                      # any other topic
spritemason guide engine                       # fit sprites to how a game places images
spritemason examples                           # examples, and `examples NAME` for the JSON
spritemason render example:well -o well.png    # see one without saving its JSON
spritemason validate art/bakery.json --json    # result and errors for programs
```

## Connect an AI agent

`spritemason mcp` is a local MCP server for coding agents. They can read the guide, look at examples, validate and compare sprites, see each preview as an image and export PNG files into your game. Run this once in the folder of the game to connect Claude Code:

```text
claude mcp add spritemason "--" spritemason mcp --root "C:/Games/My Game"
```

Then ask for an asset, such as "Create a stone well with the SpriteMason tools and export it to `assets/sprites/well.png`". The server is part of the command line tool since 0.3.0 and has no account, port or network access. It reads and writes only in the folders you name, and nothing connects until you set it up. `spritemason guide mcp-setup` covers Codex, teams, permissions and problems, and `spritemason guide mcp` describes the tools.

## Examples

The library holds 73 sprites, from buildings and props to plants, terrain, icons and native 32 × 16 miniatures. Browse them in Studio or with `spritemason examples`.

![Compiled architecture and props](docs/cities.png)

![Trees, shrubs, flowers, fungi and rocks at 2×](docs/organic-gallery.png)

## Limitations

- Only Windows has been tested.
- Shadows and occlusion are stylized approximations.
- There is no keyframe editor and no GIF export.
- No license has been selected. Redistribution remains the owner's decision.
