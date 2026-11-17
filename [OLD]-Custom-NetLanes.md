# Custom NetLanes (Old Importer)
> [!TIP]
> For new net lanes, use the [new Net Lanes Decals Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Net-Lanes-Decals-Importer). To move a pack to it without breaking saves, see [Upgrade from the old importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Upgrade-from-the-old-importers). This old importer is kept so existing packs keep working.

> [!NOTE]
> EAI does **not** support virtual textures (VT). The textures of custom net lanes are regular textures, loaded in memory in full.

A net lane decal is a decal that follows a curve, like the game's road markings. For now, EAI only supports decal net lanes.

To create a net lane, use the `CustomNetLanes` folder in `ModsData/ExtraAssetsImporter` (EAI creates it when the old net lanes importer is on). An [asset mod](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Asset-Mod) can also have a `CustomNetLanes` folder in its root.

In this folder, create a folder for the **category** of your net lane. Use one of the categories listed on the [Net Lanes Decals Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Net-Lanes-Decals-Importer) page. It becomes a tab named `<Category> NetLanes` in the game's asset menu.

Next, create a folder in the category folder, named after your asset. Put the decal files in it (all the PNG files and the `decal.json`, see [Custom Decals](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-Decals)), and a `netLane.json`.
```
CustomNetLanes/
 └── RoadMarking/
      └── DashedLine/
           ├── _BaseColorMap.png     (required)
           ├── _NormalMap.png        (optional, standard blue normal map)
           ├── _MaskMap.png          (optional)
           ├── icon.png              (optional)
           ├── decal.json            (optional, material properties)
           └── netLane.json          (optional, net lane settings)
```
- The decal uses the game's `CurvedDecal` material, so it bends along the curve. `decal.json` works as for [Custom Decals](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-Decals) (`Float`, `Vector`).
- The normal map is imported like for Custom Decals: use a **standard (blue)** normal map.
- The mask map uses the decal channel layout (R metallic, G coat, B unused, A glossiness): see [Custom Decals → _MaskMap](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-Decals#_maskmap).
- A category or asset folder whose name starts with a `.` is skipped.
- The net lane gets the prefab name `<ModName> <Category> <Name> NetLane`.
- The textures, mesh and render prefab are cached in [EAI's database](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Settings-and-Database).

## netLane.json

### Default content
```json
{
    "UiPriority": 0,
    "PathfindPrefab": null,
    "curveProperties": null,
    "utilityLane": null,
    "prefabIdentifierInfos": []
}
```

### UiPriority
The order of the net lane in its menu tab.

### PathfindPrefab
Optional. The name of a game `PathfindPrefab`, to give the lane a pathfinding behaviour. If EAI can't find it, it writes a warning in the log and leaves the lane without one.

### curveProperties
Optional. How the decal follows the curve (the game's `CurveProperties` component).
```json
"curveProperties": {
    "TilingCount": 0,
    "OverrideLength": 0,
    "SmoothingDistance": 0,
    "GeometryTiling": false,
    "StraightTiling": false,
    "InvertCurve": false,
    "SubFlow": false,
    "HangingSwaying": false
},
```
> [!NOTE]
> `HangingSwaying` is not applied by the old importer. Use the new importer's `Game.Prefabs.CurveProperties` component if you need it.

### utilityLane
Optional. Makes the net lane a utility lane (the game's `UtilityLane` component).
```json
"utilityLane": {
    "UtilityType": "WaterPipe",
    "Width": 0,
    "VisualCapacity": 0,
    "Hanging": 0,
    "Underground": false
},
```
`UtilityType` is a value of the game's `UtilityTypes`: `WaterPipe`, `SewagePipe`, `StormwaterPipe`, `LowVoltageLine`, `HighVoltageLine`, `Fence`, `Catenary`, `Resource`.

### prefabIdentifierInfos
Old names this net lane replaces (`m_Name`, `m_Type`), to keep old saves working.

## Compatibility Fix
The **Compatibility Fix** setting of the old importers (LocalAsset, ELT3, PreEditor; see [Settings and Database](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Settings-and-Database)) only applies to net lanes that have a `netLane.json`.

## Moving to the new importer
See [Upgrade from the old importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Upgrade-from-the-old-importers).
