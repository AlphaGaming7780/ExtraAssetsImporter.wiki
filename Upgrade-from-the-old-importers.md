# Upgrade from the old importers
This page explains how to move a pack made for the old importers ([Custom Decals](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-Decals), [Custom Surfaces](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-Surfaces), [Custom NetLanes](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-NetLanes)) to the [new importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Importers), without breaking existing saves.

> [!TIP]
> The [JSON Migrator](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/JSON-Migrator-to-EAI2-(Python-Script)) Python script does most of the work for you. Click **Export default JSONs** in EAI's settings first (the script needs these templates), run the script, then check the points in [What the migrator does](#what-the-migrator-does).

## 1. Move the folders
| Old folder | New folder |
|---|---|
| `CustomDecals/<Category>/<Name>` | `Decals/<Category>/<Name>` |
| `CustomSurfaces/<Category>/<Name>` | `Surfaces/<Category>/<Name>` |
| `CustomNetLanes/<Category>/<Name>` | `NetLanesDecal/<Category>/<Name>` |

**Keep the same mod, category and asset folder names.** Saves find assets by their prefab name, which is built from these names (see below).

When you are done, **remove the old `Custom…` folders** from your mod, so the old and the new asset are not loaded together.

## 2. Move the JSON values
The old importers use one JSON file per asset (`decal.json`, `surface.json`, `netLane.json`). The new importers split it into `Material.json` and `Prefab.json`. Surfaces only use `Prefab.json`.

| Old key | New place |
|---|---|
| `Float`, `Vector` (decals, net lanes) | `Material.json`, under `Float` and `Vector`. The keys keep the same names. |
| `Float`, `Vector` (surfaces) | `Prefab.json`: the fields of the `Game.Prefabs.RenderedArea` component (`_DrawOrder` → `m_RendererPriority`, `colossal_UVScale` → `m_UVScale`, `_BaseColor` → `m_BaseColor`…). See the [Surfaces Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer#renderedarea). |
| `UiPriority` (top level or in `Float`) | `Prefab.json`: `m_Priority` of the `Game.Prefabs.UIObject` component. |
| `prefabIdentifierInfos` | `Prefab.json`: the `Game.Prefabs.ObsoleteIdentifiers` component (`PrefabIdentifiers`, same `m_Name` / `m_Type`). |
| `m_Roundness` (surfaces) | `Prefab.json`: `m_Roundness` of the `Game.Prefabs.RenderedArea` component. |
| `PathfindPrefab` (net lanes) | `Prefab.json`: `m_PathfindPrefab`. |
| `curveProperties` (net lanes) | `RenderPrefab.json`: the `Game.Prefabs.CurveProperties` component. |
| `utilityLane` (net lanes) | `Prefab.json`: the `Game.Prefabs.UtilityLane` component. |

See [Components](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Components) for the format of each component, and use **Export default JSONs** in the settings to get the templates.

**Surfaces draw order.** Both importers pick the draw order from the category name (`Ground` -100, `Grass` -99, `Sand` -98…). The new importer only does it when the surface has a `Game.Prefabs.RenderedArea` component (even empty) whose `m_RendererPriority` is `0`. Without that component, the priority stays at `0`. See the [Surfaces Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer#draw-order).

## 3. Fix the textures
- **Surfaces: replace the "pink" normal maps.** The old surfaces importer needs pink normal maps (red channel inverted). The new importer expects **standard blue** normal maps. To convert one, linearly invert its red channel again. The JSON Migrator does this for you.
- **Decals and net lanes:** the old importers already used standard blue normal maps. Nothing to change.
- **Surfaces mask map:** the old surfaces importer loads `_MaskMap.png` as sRGB, the new one as linear data. The result can look a little different. The JSON Migrator can convert the mask map for you with `--surface-maskmap-linear`.

## 4. Keep saves working
Each asset's prefab name is `<ModName> <Category> <Name> <Suffix>`.

- **Decals and surfaces** keep the same suffix (`Decal`, `Surface`) and the same prefab type. If you kept the folder names, existing saves load the new asset without anything else to do.
- **Net lanes** change suffix: the old importer used `NetLane`, the new one uses `NetLaneDecal`. Add the old name to the `ObsoleteIdentifiers` component of each net lane's `Prefab.json`:
    ```json
    "Game.Prefabs.ObsoleteIdentifiers": {
        "PrefabIdentifiers": [
            { "m_Name": "<ModName> <Category> <Name> NetLane", "m_Type": "NetLaneGeometryPrefab" }
        ]
    }
    ```
- **Names added by the old Compatibility Fix.** The old importers' **Compatibility Fix** setting could add ELT2, ELT3, PreEditor or LocalAsset names. The new importers' **Compatibility Fix** only has **LocalAsset** and **PreEditor** (see [Settings and Database](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Settings-and-Database)). If your users still have saves with ELT names, add these names with `ObsoleteIdentifiers`.

## What the migrator does
The [JSON Migrator](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/JSON-Migrator-to-EAI2-(Python-Script)) does steps 1 to 4 for each asset:
- copies the folders and the textures to the new importer folders;
- writes `Prefab.json` (`UIObject` priority, `ObsoleteIdentifiers` from `prefabIdentifierInfos`, and for net lanes the old `NetLane` name, `PathfindPrefab` and `UtilityLane`);
- writes `RenderPrefab.json` for net lanes with `CurveProperties`;
- writes `Material.json` for decals and net lanes, and the `RenderedArea` component for surfaces (`m_Roundness` and the `Float` / `Vector` values);
- turns the surfaces' pink normal maps into blue ones, and with `--surface-maskmap-linear`, converts their mask maps to linear.

Check these by hand:
- **Remove the old `Custom…` folders.** The migrator leaves them in place. Only remove them once the migrator ran without errors.
- **The mod name.** The old `NetLane` names use the mod name. The migrator finds it like EAI does (first `.dll`, else the folder name). If it is wrong, run it again with `--mod-name`.
- **Names added by the old Compatibility Fix** (ELT2, ELT3…): the migrator doesn't add them. See [Keep saves working](#4-keep-saves-working).
- **Skipped values.** The migrator lists in its output the values it couldn't move, for example surface `Float` / `Vector` keys that `RenderedArea` doesn't have, or a surface `_DrawOrder` of `0`.
