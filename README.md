
# Blender Animation Files

A small collection of Blender scene files and backups included in this repository. Use this README as a quick index and guide for opening, inspecting, and contributing to the files.

## Repository contents
Below are the files currently in the repository (names and approximate sizes):

- `Basket ball.blend` — 2.17 MB  
- `Road.blend` — 0.53 MB  
- `attahsword .blend1` — 0.80 MB (backup)  
- `car .blend` — 5.66 MB  
- `drone .blend1` — 1.61 MB (backup)  
- `earbug .blend1` — 1.34 MB (backup)  
- `perfume .blend1` — 1.96 MB (backup)  
- `pistil.blend1` — 9.19 MB (backup)  
- `skate .blend1` — 1.07 MB (backup)

Note: `.blend1` files are Blender's previous-save/backup files (Blender renames the prior save to `.blend1`). They can usually be opened directly with Blender.

## What these files are
File names indicate their likely contents (models/scenes/animation assets). If you maintain this repository, consider adding short per-file descriptions or preview thumbnails to this README to make it easier for collaborators and users to know what's inside each file.

Examples of things you might find:
- Single-object models (car, skateboard, perfume bottle, etc.)
- Simple environments or props (road, basketball)
- Rigged or animated objects
- Backup versions of saves (`.blend1`)

If you need exact details (which objects, materials, animations are included), open each file in Blender and inspect the Outliner.

## How to open
1. Install Blender (recommended: Blender 3.x or newer; if you experience compatibility issues try the latest stable release).
2. Download the repository or the individual `.blend` / `.blend1` file you want.
3. Rename a `.blend1` to `.blend` if you prefer (not required — Blender can open `.blend1`).
4. Open Blender and choose File → Open, then select the file.

If a file uses addons or custom Python scripts, Blender may warn about missing addons. Open the file in a version of Blender that has the required addons enabled, or enable them manually if available.

## Best practices
- Keep frequent iterative changes in separate branches and avoid committing auto-saved or temporary files unless intentionally kept as backups.
- Add a short human-readable description (and a preview image) for each `.blend` file to help other users quickly understand what each file contains.
- For large assets consider adding compressed versions or exporting preview formats (glTF, FBX) for quick sharing.

## Contributing
If you want to add files, descriptions, thumbnails, or reorganize files:
- Fork the repository.
- Add or update files and README descriptions.
- Submit a pull request with a clear summary of additions/changes.

When committing new `.blend` files, include:
- A short description in the README of what the file contains.
- The Blender version used to create the file.
- Any required addons or external resources.
