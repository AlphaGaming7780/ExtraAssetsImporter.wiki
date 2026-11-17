# New Importers
> [!NOTE]
> EAI does **not** support virtual textures (VT). The game streams most of its own textures with VT, but the textures imported by EAI are regular textures, loaded in memory in full. Keep your textures to a reasonable size.

## Overview
The new importers are turned on with the **Use new EAI importers** setting (on by default). They run in two passes:

1. **Pre-importers**, one after the other, before any asset is built:
   - [Localization Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Localization-Importer): translated text for your assets.
   - [Asset Pack Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Asset-Pack-Importer): groups all the assets of your mod in an asset pack.
2. **Importers**, which run in parallel:
   - [Decals Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Decals-Importer): decals (graffiti, stains, markings…).
   - [Net Lanes Decals Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Net-Lanes-Decals-Importer): decals that follow a curve (road markings, lines…).
   - [Surfaces Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer): area surfaces (grass, pavement…).

The new importers build their assets in EAI's own asset database and keep them in a cache: textures, meshes and render prefabs, and also the prefabs themselves when **Save prefabs** is on. An unchanged asset loads much faster the next time. The old importers cache less: the old decals and net lanes importers cache only their textures, mesh and render prefab, and the old surfaces importer caches nothing. See [Settings and Database](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Settings-and-Database).

## Where EAI looks for your assets
- **In a mod:** an asset mod calls `ExtraAssetsImporter.EAI.LoadCustomAssets(pathToModFolder)` (see [Asset Mod](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Asset-Mod)). EAI then looks for the importer folders in the root of that mod folder.
- **Locally:** the [ModsData folder of EAI](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Locate-the-local-game-folder) (`ModsData/ExtraAssetsImporter`) is treated like a mod too. You can create `Decals`, `Surfaces`, `NetLanesDecal` or `Localization` folders, or an `AssetPack.json`, there to test your assets without making a mod.

## General folder structure
Each importer looks for a specific folder (or file) in the root of the mod:

| Importer | Root folder / file | Prefab name suffix |
|---|---|---|
| Localization | `Localization/` | – |
| Asset Pack | `AssetPack.json` | `AssetPack` |
| Decals | `Decals/` | `Decal` |
| Net Lanes Decals | `NetLanesDecal/` | `NetLaneDecal` |
| Surfaces | `Surfaces/` | `Surface` |

The asset importers (Decals, Net Lanes Decals, Surfaces) all use the same layout:
```
<YourMod>/
 ├── AssetPack.json            (optional)
 ├── <ModName>.svg             (optional, asset pack icon)
 ├── Localization/             (optional)
 │    ├── en-US.json
 │    └── fr-FR.json
 └── Decals/                   (or Surfaces/, NetLanesDecal/)
      └── <Category>/
           └── <AssetName>/
                ├── _BaseColorMap.png
                ├── _NormalMap.png
                ├── _MaskMap.png
                ├── icon.png
                ├── Prefab.json
                ├── Material.json       (Decals, NetLanesDecal)
                └── RenderPrefab.json
```

- **Categories.** Each importer has its own list of categories: use one of them as the category folder name. Each category becomes a tab in the game's asset menu, named `<Category> <Importer>` (for example `Ground Surfaces` or `Graffiti Decals`). Net lane decals go in the `NetLanes` group. See the list of categories on each importer's page ([Decals](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Decals-Importer), [Net Lanes Decals](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Net-Lanes-Decals-Importer), [Surfaces](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer)).
- **Skipping folders.** A category or asset folder whose name starts with a `.` (for example `.WIP`) is skipped.
- **Empty asset folders are deleted** by the importer.
- **Mod name.** EAI takes the name of the first `.dll` file in the mod root and keeps the part before the first `_`. If there is no `.dll`, it uses the name of the mod folder (again, before the first `_`). In the local ModsData folder, the mod name is `ExtraAssetsImporter`.
- **Prefab name.** Each asset gets the name `<ModName> <Category> <AssetName> <Suffix>`, for example `MyMod Ground Gravel Surface`. Saves use this name, so **don't rename your mod, categories or asset folders once your assets are released**. If you do, the assets will be missing in existing saves.
- **Default UI name.** By default, the asset is named after its folder in the UI. Use the [Localization Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Localization-Importer) to give it a better name and a description.
- **Editor category.** In the editor, the assets are listed under `EAI/<Importer>/<ModName>/<Category>`.

## Textures
| File | Imported as |
|---|---|
| `_BaseColorMap.png` | Color (sRGB); alpha is transparency. |
| `_NormalMap.png` | A **standard (blue) tangent-space normal map**, imported by the game's own texture importer as a normal map (linear, BC7). |
| `_MaskMap.png` | Linear data (not sRGB). The channel layout depends on the asset type: see the [Decals](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Decals-Importer#_maskmap), [Surfaces](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer#_maskmap) and [Net Lanes Decals](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Net-Lanes-Decals-Importer#_maskmap) pages. |
| `icon.png` | The asset's icon in the menu. |

All three maps go through the game's texture importer, the same one used for the game's own assets.

> [!IMPORTANT]
> Use a **normal (blue) normal map** with the new importers. The "pink" normal maps made for the old [Custom Surfaces](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-Surfaces) importer will not shade correctly here.

- If a texture file is missing, EAI looks for a JSON file with the same name (for example `_BaseColorMap.json`) to reuse a texture from another asset. See [Texture Sharing](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Texture-Sharing).
- **Icons.** If there is no `icon.png`, EAI creates one from `_BaseColorMap.png`. An image bigger than 128×128 is resized to 128×128. EAI writes the result as `icon.png` in your asset folder. Without any icon, a placeholder is used.
- The **Simultaneous texture imports** setting limits how many textures are imported at the same time (see [Settings and Database](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Settings-and-Database)).

## JSON files
- `Prefab.json`: settings of the asset's prefab, and its [components](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Components). Each importer adds its own fields.
- `Material.json`: Decals and Net Lanes Decals only. Material properties (`Float` and `Vector`). See each importer's page. Surfaces set these values in the `RenderedArea` component instead.
- `RenderPrefab.json`: Decals and Net Lanes Decals only. Same format as `Prefab.json` (`{ "Components": { ... } }`), but its components are added to the render prefab (the mesh) instead of the asset prefab. Only components that fit a render prefab are applied (today: `UIObject`, `ObsoleteIdentifiers` and `CurveProperties`).

All JSON files are optional. Only put in them the values you want to change; EAI fills in the rest with its defaults.

### Get the templates
In the mod settings, click **Export default JSONs**. EAI writes these into `ModsData/ExtraAssetsImporter/_DefaultJson`:
- the template of every importer (`Prefab.json`, `Material.json`, `RenderPrefab.json` for net lanes, `AssetPack.json`, `Localization/…`), with the default JSON of every component;
- the [Texture Sharing](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Texture-Sharing) template.

## Load order
- Pre-importers (Localization, then Asset Pack) run first.
- Then the asset importers run in parallel.
- Assets that use the `UtilityLane` or `EnclosedArea` components are imported last. This way, the prefabs they point to can come from the same import.

## Moving from the old importers
To move a pack made for the old importers without breaking saves, see [Upgrade from the old importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Upgrade-from-the-old-importers). It covers the folders, the JSON files, the normal maps and the old names (net lanes use the suffix `NetLaneDecal` instead of `NetLane`).

More about the new importers:
- [Texture Sharing](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Texture-Sharing)
- [Components](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Components)
