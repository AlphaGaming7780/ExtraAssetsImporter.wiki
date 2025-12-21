# Usage Guide
> [!IMPORTANT]
Note: These importers are currently in alpha. Their behaviour and file formats may change significantly in future updates. Custom assets are not officially supported by the base game yet, so use these tools with caution. I strive to maintain compatibility, but breaking changes are possible as development continues.
## Overview
The Extra Assets Importer mod (EAI) introduces several custom asset importers that let you add new content to the game. The new importers (all in alpha) include:
- Surfaces Importer – Import custom surfaces (e.g. grass, pavement).
- Decals Importer – Import custom decals (e.g. graffiti, stains).
- Net Lanes Decals Importer – Import decals that can curve (curved decals, road markings).
- Localization Importer – Import localized text (translations) for your custom assets.
- Asset Pack Importer – Define a custom asset pack as a group in the UI.

Each importer expects a specific folder structure and configuration files (in JSON format). This guide details the structure and JSON file formats for each importer, with examples. All importers are in alpha; their JSON schemas and functionality may expand or change in future versions.

## General Folder & File Structure
When preparing a custom asset pack, organize files into subfolders by importer type. Each importer looks for a specific root folder name:
- **Surfaces**: Place surface assets under a root folder called `Surfaces`. Within it, organize by category (e.g. `Grass`, `Concrete`) and then by surface name folder.  
Example: `Surfaces/Grass/Lawn/...` for a “Lawn” surface in the “Grass” category.
- **Decals**: Use a root folder called `Decals`. Inside, create category subfolders (e.g. `Graffiti`, `RoadMarkings`), then each decal in its own folder.  
Example: `Decals/Graffiti/StreetArt1/...` for a decal “StreetArt1” in category “Graffiti”.
- **Net Lanes Decals**: Use a root folder called `NetLanesDecal`. Within, make category subfolders (e.g. `RoadMarking`, `Roadway`), then a folder for each net lane decal asset.  
Example: `NetLanesDecal/RoadMarking/Crosswalk/...` for a “Crosswalk” decal in category “RoadMarking”.
- **Localization**: Use a folder named `Localization` containing JSON files for each locale (language) you support (e.g. `en-US.json`, `fr-FR.json`). See Localization Importer section.
- **Asset Pack**: Your mod’s root folder contains an `AssetPack.json` defining the pack. An optional PNG or SVG icon file (named after your mod) can be provided for the pack’s icon.

Each asset folder (for a specific surface, decal, etc.) should include certain image files and JSON configs as described below. Generally, the importers look for a base color texture (required or optional), optional normal/mask textures, an optional icon image, and a JSON configuration file. The game will load all supported assets from these folders when the mod’s importers run.

More about each importer : 
- [Surfaces Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer)
- [Decals Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Decals-Importer)
- [Net Lanes Decals Importer]()
- [Localization Importer]()
- [Asset Pack Importer]()

More about the new importers features :
- [Texture Sharing](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Texture-Sharing)
- [Components Support]()