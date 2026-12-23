# Changelog

## v2.0 – December 2026
The extractor is now the **God of War III Model Viewer**, a new program with a 3D view.

**New**
- See the characters in 3D before you export: Kratos with all outfits, the bosses and the other characters, 166 models.
- Models have their textures on them, in the viewer and in the exported file. In v1.0 you had to add them yourself.
- 9 looks: Lit, Clay, Diffuse, Normal, Specular, Gloss, AO, Glow and UV.
- Rotate, wireframe, skeleton, floor and a movable light.
- Screenshot at twice the window size, with a see-through background.
- Switch every part of a model on or off. Only visible parts are exported.
- Export to GLB (with skeleton), OBJ or PNG textures.
- Export to Blender with one click.
- Search by character or file name.
- Look at mods before you install them. Mods are view only and cannot be exported.
- Choose your game folder once, the viewer remembers it.

**Changed**
- One EXE, no zip to unpack.
- The skeletons of the giants now have the right size.

**Not included any more**
- Weapons, props and levels, game text, DDS files, skeletons as JSON, raw entries, whole-folder extraction and the command line.

## v1.0 – October 2026
First public release.
- Open a single WAD or a whole folder; browse the entries by category, search them, and extract selected entries or everything.
- Textures → PNG (and original DDS): DXT1, DXT5, cube maps, 8-bit, 32-bit.
- Models → `.glb` with the real game skeleton and skin weights. Rigid parts (armour, helmets, beards, eyes) are placed on their joints automatically. Tested on all 9 Kratos outfits and the bosses.
- Skeletons → JSON, game text → TXT, raw entries → BIN.
- Command-line mode: `--cli <WAD or folder> <output>`.
- Dark UI with YouTube / Patreon / Discord links.
