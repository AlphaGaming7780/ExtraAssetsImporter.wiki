# Net Lanes Decals Importer (New)
Read the [New Importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Importers) page first: it explains the parts shared by all importers (mod name, prefab name, icons, textures, cache, compatibility).

A net lane decal is a decal that follows a curve, like the game's road markings or lines. You draw it with the net lane tool.

> [!NOTE]
> EAI does **not** support virtual textures (VT). Net lane textures are regular textures, loaded in memory in full.

## Folder structure
Under the `NetLanesDecal` root folder of your mod, create one folder per category, then one folder per net lane. Each category becomes a tab named `<Category> NetLanes` in the game's asset menu.

**Categories:** `Beach`, `Fence`, `Misc`, `RoadMarking`, `Roadway`, `Water`. Use one of these names, with the same spelling.
```
NetLanesDecal/
 └── RoadMarking/
      └── DashedLine/
           ├── _BaseColorMap.png
           ├── _NormalMap.png
           ├── _MaskMap.png
           ├── icon.png
           ├── Material.json
           ├── Prefab.json
           └── RenderPrefab.json
```
The files are the same as for the [Decals Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Decals-Importer):
- `_BaseColorMap.png`: recommended. Base color; its alpha is the transparency.
- `_NormalMap.png`: optional. A **standard (blue) normal map**, imported by the game's texture importer as a normal map.
- `_MaskMap.png`: optional. Mask map, imported as linear data. See [_MaskMap](#_maskmap) below.
- `icon.png`: optional. If absent, EAI creates one from the base color texture (128×128).
- `Material.json`, `Prefab.json`, `RenderPrefab.json`: optional, see below.

The net lane gets the prefab name `<ModName> <Category> <Name> NetLaneDecal`.

## How a net lane is built
The importer creates a `NetLaneGeometryPrefab` with one mesh: a decal box built like a decal, but on the game's `CurvedDecal` material, so the texture bends along the curve.

## Prefab.json
```json
{
    "m_PathfindPrefab": null,
    "Components": {
        "Game.Prefabs.UtilityLane": {
            "UtilityType": "WaterPipe"
        }
    }
}
```
- `m_PathfindPrefab`: optional. The name of a game `PathfindPrefab` to give the lane a pathfinding behaviour. If EAI can't find it, it writes a warning in the log and leaves the lane without one.
- `Components`: the [components](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Components) of the net lane. Net lanes accept `Game.Prefabs.UtilityLane`, `Game.Prefabs.UIObject` and `Game.Prefabs.ObsoleteIdentifiers`.

Use **Export default JSONs** in the settings to get the full template with the default value of every component.

## RenderPrefab.json
Components of the net lane's render prefab (the mesh). This is where `Game.Prefabs.CurveProperties` goes: the game reads it on the mesh, not on the net lane prefab.
```json
{
    "Components": {
        "Game.Prefabs.CurveProperties": {
            "TilingCount": 0,
            "OverrideLength": 0,
            "SmoothingDistance": 0,
            "GeometryTiling": false,
            "StraightTiling": false,
            "InvertCurve": false,
            "SubFlow": false,
            "HangingSwaying": false
        }
    }
}
```
See [Game.Prefabs.CurveProperties](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Components#gameprefabscurveproperties). **Export default JSONs** also writes a `RenderPrefab.json` template for net lanes.

## Material.json
Same as for the [Decals Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Decals-Importer#materialjson), but `MaterialName` defaults to `CurvedDecal`. The decal keys work the same way:
- `colossal_MeshSize` (Vector, default `1, 1, 1`): size of the decal box.
- `colossal_TextureArea` (Vector, default `0, 0, 1, 1`): part of the texture used.
- `colossal_DecalLayerMask` (Float, default `1`): layers the decal is drawn on (1 Terrain, 2 Roads, 4 Buildings, 8 Vehicles, 16 Creatures, 32 Other; add them).
- `_DrawOrder` (Float, default `0`): draw order.

## _MaskMap
The mask map packs several grayscale maps in its channels. For decals and net lane decals, the game uses this layout (from the [C:S2 wiki: Asset Pipeline: Decals](https://cs2.paradoxwikis.com/Asset_Pipeline:_Decals)):

| Channel | Map | What it does |
|---|---|---|
| R | Metallic | White is fully metallic, black is not metallic. Most decals keep it black. |
| G | Coat | Clear coat layer. Most decals keep it black. |
| B | Unused | Keep it black. |
| A | Glossiness | White is very glossy, black is matte (the inverse of roughness). |
