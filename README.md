# God of War III Model Viewer - by Gamer JP

View and export the characters and bosses of **God of War III Remastered** on your PC.

[YouTube](https://www.youtube.com/@jpthehero) | [Discord](https://discord.gg/uBTutBA8VX)

## [![God of War 3 Model Viewer & Exporter | How to Use (Tutorial)](images/ModelViewer.jpg)](https://youtu.be/XMgS4Pv2khI)


![The Model Viewer with numbers on every area](images/overview.jpg)

- Kratos and all his outfits, the bosses, and the other characters: 166 models
- Real game textures, with a separate view for every texture map
- Switch every part of a model on or off
- Export to GLB (with skeleton), OBJ or PNG, or straight into Blender
- View mods before you install them (view only, mods cannot be exported)
- One EXE, nothing to install. Your game files are only read, never changed.

## Contents

1. [What you need](#1-what-you-need)
2. [First start](#2-first-start)
3. [The window](#3-the-window)
4. [Mouse and keyboard](#4-mouse-and-keyboard)
5. [Finding a character](#5-finding-a-character)
6. [Game folder](#6-game-folder)
7. [Model](#7-model)
8. [Look](#8-look)
9. [Display](#9-display)
10. [Light](#10-light)
11. [Parts](#11-parts)
12. [Export](#12-export)
13. [Blender](#13-blender)
14. [Viewing mods](#14-viewing-mods)
15. [Problems and solutions](#15-problems-and-solutions)
16. [Good to know](#16-good-to-know)

## 1. What you need

- Windows 10 or 11, 64-bit
- Microsoft Edge (already part of Windows). The viewer uses it to show its window.
- Your own copy of God of War III Remastered, already extracted to a folder. The folder must have `EXEC\WAD\PS4_LE` inside, for example `CUSA01715`.
- Only if you want to use the Blender buttons: Blender 3 or newer

**No game files are included in this download.**

## 2. First start

1. Put **God of War III Model Viewer.exe** in any folder you like. Your exports will be saved next to it.
2. Double-click it. Windows may say *"Windows protected your PC"*, because the program is not signed. Press **More info**, then **Run anyway**.
3. The viewer opens and asks for your game folder:

![First start: the viewer asks for the game folder](images/first-start.jpg)

4. At the top right, press **Browse...** and choose your game folder.
5. Kratos appears. The small pictures on the left are made from your own game files, so they fill in one by one. This takes about a minute and only happens the first time. You can already use the viewer meanwhile.

The viewer remembers the folder for the next start.

## 3. The window

The numbers are the yellow circles in the big picture at the top.

| No. | Area | What it is for |
|---|---|---|
| 1 | Source list | Choose the original game or one of your mods |
| 2 | Search | Find a character or file by name |
| 3 | Characters | Click a card to open that character |
| 4 | Versions | Other outfits and versions of the open character |
| 5 | Title | Character, type, version and the name of its game file |
| 6 | 3D view | The model. Drag it to turn it. |
| 7 | Game folder | Where your game files are |
| 8 | Model | Number of vertices, triangles and bones |
| 9 | Look | Finished look, clay, or a single texture map |
| 10 | Display | Rotate, wireframe, skeleton, floor, fit view, screenshot, light |
| 11 | Parts | Switch parts of the model on and off |
| 12 | Export | Save the model, or send it to Blender. Scroll the right side down to see everything. |

## 4. Mouse and keyboard

| Input | What it does |
|---|---|
| Drag with the left button | Turn the model |
| Drag with the right button | Move the view |
| Mouse wheel | Zoom in and out |
| **F** | Fit view: put the whole model back in the middle |
| **H** | Hide all menus. Press **H** again to bring them back. |
| **F5** | Load again, for example after you changed a mod |

F and H do nothing while you are typing in a text box. Click on the model first.

With **H** you get a clean picture for videos and screenshots:

![All menus hidden](images/hidden-menus.jpg)

## 5. Finding a character

![Searching for zeus](images/search-and-versions.jpg)

**Source list.** *Original game* shows the untouched characters. Your mods are in the same list, see [Viewing mods](#14-viewing-mods).

**Search.** Type part of a character name, a version name or a game file name. The list gets shorter while you type. In the picture, *zeus* also finds Gaia, because one of Gaia's versions has that word in its name. Clear the box to see everyone again.

**Characters.** Kratos comes first, then the bosses, then everyone else from A to Z.

**Versions.** Many characters are in the game more than once: other outfits, damaged versions, or versions for one scene. They are all in the strip at the bottom. If there are more than fit, scroll the strip sideways.

**Title.** The colored tag shows **Main**, **Boss** or **Mod**. The small text at the end is the name of the game file, for example `R_HERO00.WAD`. This is the file you need if you want to mod that character.

## 6. Game folder

![Wrong folder and right folder](images/game-folder.jpg)

There are two ways to set it:

- **Browse...** opens a normal Windows folder window.
- **Text box:** paste the path and press **Enter**.

You do not have to hit the exact folder. The folder above it or a folder inside it also works. If the viewer finds no game files, it tells you below the button and keeps the old folder.

Tip: if you put the EXE inside your game folder, it finds the game by itself.

## 7. Model

| Number | Meaning |
|---|---|
| **Vertices** | Points of the parts that are switched on |
| **Triangles** | Triangles of the parts that are switched on |
| **Bones** | Bones in the skeleton of this model |

Vertices and triangles change when you switch parts on or off. This is useful if you make mods and want to compare your model with the original.

## 8. Look

Choose how the surface is drawn. Only one can be active.

![All nine looks](images/look-modes.jpg)

| Button | What you see |
|---|---|
| **Lit** | The finished look, with all textures and light. This is the normal view. |
| **Clay** | Plain grey, without colors. Good for looking at the shape and the small details. |
| **Diffuse** | Only the color texture, without light. Metal is black here, because its color is in the specular texture. |
| **Normal** | The normal map. It makes small bumps and scratches without extra triangles. |
| **Specular** | The color and strength of reflections. Metal gets its gold or bronze color here. |
| **Gloss** | How smooth the surface is. White is shiny, black is dull. |
| **AO** | Ambient occlusion: soft dark areas in corners and folds. White means no shadow. |
| **Glow** | Parts that shine by themselves. Most characters have none, so the model is completely black. The picture shows Poseidon, who has one. |
| **UV** | A checker pattern that shows how textures lie on the model. Even squares are good, stretched squares mean a stretched texture. |

If a part has no texture of one kind, the viewer uses a plain value for it.

## 9. Display

Buttons with a red border are on. **Rotate**, **Wireframe**, **Skeleton** and **Floor** can be combined with each other and with every look.

![Normal, wireframe, skeleton and floor off](images/display-options.jpg)

| Button | What it does |
|---|---|
| **Rotate** | Turns the model slowly by itself. Switch it off to look at one spot. |
| **Wireframe** | Draws the triangles on top of the model. |
| **Skeleton** | Shows the bones as red lines and the joints as light points, also through the body. Some lines run straight to the floor: those bones hang directly on the root bone. |
| **Floor** | Shows or hides the grid, the circle and the shadow under the model. |
| **Fit view** | Puts the whole model back in the middle. Same as **F**. |
| **Screenshot** | Saves a PNG of the view, **twice as large as the window** and with a **see-through background**. The menus are not in the picture. The file goes to your browser's download folder. |

Tip: switch **Floor** off before you take a screenshot, and you get only the character. This is good for thumbnails.

## 10. Light

Drag the slider to move the main light around the model.

![Light from the front, the side and the back](images/light.jpg)

The light stays with the camera, so the model is lit the same way while it turns. The slider works in **Lit** and **Clay**. The other looks show the texture itself and do not use light.

## 11. Parts

Every model is made of several meshes. Each one has its own check box, and the number on the right is its triangle count.

![Kratos with and without the Golden Fleece](images/parts.jpg)

- Remove the check mark to hide a part. In the picture, all *fleece* parts are off.
- The bold line at the top is a group. Its check box switches the whole group on or off.
- A group with a **-** sign means that only some of its parts are on.

Some parts are off from the start, such as smoke, light effects, shadow helpers and the clear layer in front of the eyes. You can switch them on.

**Only visible parts are exported.** To export just the fleece, switch off everything else.

## 12. Export

![The export area](images/export.jpg)

Export and Blender are only for the original game. They are hidden while you view a mod.

Tick one or more formats, then press **Export visible parts**.

| Format | What you get | Use it for |
|---|---|---|
| **GLB** | One file with the model, **skeleton, weights** and textures | Blender and most 3D programs. The best choice in most cases. |
| **OBJ** | The mesh with color and normal textures. **No skeleton.** | Programs that cannot open GLB, 3D printing, simple edits |
| **PNG** | The game's own textures, channels not changed | Editing textures for a mod |

When it is ready, you see the number of files and the size. **Open folder** then shows them in Windows Explorer.

Every version gets its own folder next to the EXE:

```
God of War III Model Viewer.exe
Exports\
  POS250_Titan_03\
    POS250_Titan_03.glb        <- GLB
    POS250_Titan_03.obj        <- OBJ
    POS250_Titan_03.mtl        <- OBJ materials
    textures\                  <- textures for the OBJ
    textures_game\             <- PNG: the game's own textures
```

In `textures_game`, the end of the file name tells you what the texture is: `_base` (color), `_normal`, `_spec`, `_gloss`, `_ao`, `_opacity` or `_glow`.

Exporting the same version again **replaces** the old files. Rename the folder first if you want to keep them.

## 13. Blender

**Export to Blender** (blue button) saves the visible parts as GLB and opens them in a new Blender window, with skeleton and textures. Blender windows that are already open are not touched.

**Blender list.** Choose which Blender to use. The viewer finds the normal installations by itself, Blender 3 or newer, and remembers the last one you used.

**Open Blender** only starts the chosen Blender, without a model.

**Is your Blender not in the list?** This happens with the portable and Steam versions:

1. Make a text file named `blenders.txt` next to the EXE.
2. Write the full path of your `blender.exe` in it, one path per line. For example:
   ```
   D:\Programs\Blender\blender.exe
   ```
3. Press **F5** in the viewer.

## 14. Viewing mods

You can look at a mod without installing it.

![A mod in the viewer: Jack Skellington by Gamer JP](images/mods.jpg)

1. Make a folder named `mods` **next to** your game folder.
2. Put every mod in its own folder there. The mod must have a `.WAD` file with the same name as in the game.
   ```
   Games\
     CUSA01715\            <- your game folder
     mods\
       My Kratos mod\
         R_HERO00.WAD
   ```
3. Press **F5**. The mod is now in the source list at the top left.

When you choose a mod, only the characters in it are shown, and the tag in the title says **Mod**. The small card pictures still show the original character. Look, Display, Light and Parts work the same.

**Mods are view only.** The **Export** and **Blender** areas are hidden while a mod is shown, to protect the work of the mod makers. Choose *Original game* to get them back.

**"Mod: Installed in the game folder"** appears if you keep the untouched game file next to the modded one and add `_org` to its name, for example `R_HERO00.WAD` (modded) and `R_HERO00_org.WAD` (untouched). Then *Original game* shows the untouched file, and this entry shows the modded one.

## 15. Problems and solutions

| Problem | Solution |
|---|---|
| "Windows protected your PC" | Press **More info**, then **Run anyway**. |
| The antivirus program blocks the EXE | This can happen with small programs that are not signed. Download it only from this page. If you are not sure, do not run it and ask on Discord. |
| "No God of War III files here" | Choose the folder that has `EXEC\WAD\PS4_LE` inside. The game must be extracted, a `.pkg` file does not work. |
| "This folder does not exist" | Check the path, or use **Browse...** |
| "Hmmm... can't reach this page" | The viewer is not running any more. Close the window and start the EXE again. |
| "This viewer needs WebGL 2" | Turn on hardware acceleration in the Edge settings and update your graphics driver. |
| Some small pictures are missing | They are still being made. Leave the viewer open for a minute. |
| The model is completely black | **Glow** is probably active. Press **Lit**. |
| The model is gone, or too far away | Press **F**. Also check that its parts are switched on. |
| The menus are gone | Press **H**. |
| "No Blender 3 or newer found" | See `blenders.txt` in [Blender](#13-blender). |
| Export and Blender are missing | A mod is chosen. Choose *Original game* at the top left. |
| "Tick at least one format" | Tick GLB, OBJ or PNG before you export. |

## 16. Good to know

- **Your game files are safe.** The viewer only reads them. It works on your own PC and uploads nothing.
- **Other browsers.** While the viewer is running, you can also open `http://127.0.0.1:8917` in another browser. The viewer closes by itself a few seconds after you close its last window.
- **Saved data.** Your settings and the small pictures are in `%LOCALAPPDATA%\GoW3 Model Viewer`.
- **Remove it.** Close the viewer, then delete that folder and the EXE. Keep your `Exports` folder if you still need it.
- **No animations.** Models stand with their arms out (bind pose).
- **Not exactly like in the game.** Reflections on metal and on the souls are simplified, and the blood layers are not shown.
- **Some models are not complete.** Some versions of Gaia are only partly modelled in the game, and Persephone is only there in her coffin. Three small parts in the whole game cannot be read.

---

Made by **Gamer JP**. Questions or ideas? Join the [Discord](https://discord.gg/uBTutBA8VX).

This is a free fan-made tool. It is not connected to Sony Interactive Entertainment or Santa Monica Studio. God of War and its characters belong to their owners. Please use your own copy of the game.
