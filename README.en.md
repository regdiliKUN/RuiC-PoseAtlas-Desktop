[简体中文](README.md) | **English** | [日本語](README.ja.md)

# RuiC-PoseAtlas Desktop Icon Update

This repository holds the blue-purple mannequin logo for the Windows desktop edition, and the launcher with the new icon embedded.

![RuiC-PoseAtlas Desktop logo](assets/poseatlas-icon.png)

## Applying it to an existing desktop edition

1. Quit RuiC-PoseAtlas.
2. Back up your existing `RuiC-PoseAtlas.exe`, then copy the EXE and ICO from this repository's `windows/` into the original install folder.
3. To update the desktop shortcut, open its "Properties → Change Icon" and choose `RuiC-PoseAtlas.ico` in the install folder.

The launcher was made by replacing the icon resource of the existing Windows package. Running it still needs the `_internal/` and `site/` folders that come with that package. The atlas website, reference images and standalone installer are not included in this repository.

The upstream atlas is [HRuiCcc/RuiC-PoseAtlas](https://github.com/HRuiCcc/RuiC-PoseAtlas). For the upstream software's licence, see the [MIT licence text](licenses/RuiC-PoseAtlas-MIT.txt).
