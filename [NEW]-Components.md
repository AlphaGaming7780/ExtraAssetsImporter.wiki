# Components (New Importers)
With the new importers, you can add game components to your assets in `Prefab.json` (or in `RenderPrefab.json` for the render prefab of decals and net lanes):
```json
{
    "Components": {
        "Game.Prefabs.UIObject": {
            "m_Priority": 10
        }
    }
}
```
- The key is the **full type name** of the game component (`Game.Prefabs.<Name>`).
- Only put the fields you want to change. A field you leave out takes the default value shown below, not the value the importer would set otherwise.
- A component that doesn't fit the prefab (for example `Game.Prefabs.UtilityLane` on a surface) is skipped, with a warning in the log.
- Unknown component names are ignored.
- **Export default JSONs** in the settings writes the full template, with every component, for each importer.

| Component | Decals | Net Lanes Decals | Surfaces |
|---|---|---|---|
| [`Game.Prefabs.UIObject`](#gameprefabsuiobject) | ✅ | ✅ | ✅ |
| [`Game.Prefabs.ObsoleteIdentifiers`](#gameprefabsobsoleteidentifiers) | ✅ | ✅ | ✅ |
| [`Game.Prefabs.CurveProperties`](#gameprefabscurveproperties) | | ✅ (in `RenderPrefab.json`) | |
| [`Game.Prefabs.UtilityLane`](#gameprefabsutilitylane) | | ✅ | |
| [`Game.Prefabs.RenderedArea`](#gameprefabsrenderedarea) | | | ✅ |
| [`Game.Prefabs.EnclosedArea`](#gameprefabsenclosedarea) | | | ✅ |

### Pointing to another prefab
Some fields point to another prefab. They take a prefab ID:
```json
{ "m_Type": "NetLaneGeometryPrefab", "m_Name": "Prefab Name" }
```
`m_Type` is the prefab's class name and `m_Name` its name. The prefab can be a game prefab or an asset made by EAI. Assets that use `UtilityLane` or `EnclosedArea` are imported after the others, so they can point to an EAI asset from the same import.

`m_Hash` is optional: leave it out (or `null`) and EAI uses the first prefab with this type and name. Only set it to pick one prefab among several with the same type and name.

---

## Game.Prefabs.UIObject
How the asset appears in the menu.
```json
"Game.Prefabs.UIObject": {
    "m_Group": { "m_Type": "Prefab Type", "m_Name": "Prefab Name" },
    "m_Priority": -1,
    "m_Icon": null,
    "m_IsDebugObject": false
}
```
- `m_Priority`: the order of the asset in its menu tab.
- `m_Group`: the menu tab of the asset, a `UIGroupPrefab` (for example a game tab, `UIAssetChildCategoryPrefab`). Leave it out to use the tab of the category folder (`<Category> <Importer>`). If EAI can't find the prefab, it writes a warning in the log and uses the category's tab.
- `m_Icon`: the path of the icon in the UI. Leave it out to use the asset's `icon.png` (or a placeholder).
- `m_IsDebugObject`: `true` hides the asset from the menu (it only shows in debug builds of the game). Defaults to `false`.

EAI only sets the tab, the icon and the debug flag when you leave them out of this component.

## Game.Prefabs.ObsoleteIdentifiers
Old names that this asset replaces. A save that uses one of these names loads this asset instead. Use it to keep saves working after you rename an asset, or when moving assets from another mod or from the old importers.
```json
"Game.Prefabs.ObsoleteIdentifiers": {
    "PrefabIdentifiers": [
        { "m_Name": "Prefab Name", "m_Type": "Prefab Type" }
    ]
}
```
- `m_Name`: the old prefab name.
- `m_Type`: the old prefab's class name (for example `StaticObjectPrefab` for decals, `SurfacePrefab` for surfaces, `NetLaneGeometryPrefab` for net lanes).

The **Compatibility Fix** setting adds its own entries to this list; they don't replace yours.

## Game.Prefabs.CurveProperties
How a net lane decal follows its curve. Put it in **`RenderPrefab.json`**, not in `Prefab.json`: the game reads it on the render prefab (the mesh). In `Prefab.json`, it is skipped with a warning in the log.
```json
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
```
The fields map to the game's `CurveProperties` component (`TilingCount` → `m_TilingCount`, and so on).

## Game.Prefabs.UtilityLane
Makes the net lane a utility lane (pipe, cable…).
```json
"Game.Prefabs.UtilityLane": {
    "UtilityType": "WaterPipe",
    "LocalConnectionLane": { "m_Type": "Prefab Type", "m_Name": "Prefab Name" },
    "LocalConnectionLane2": { "m_Type": "Prefab Type", "m_Name": "Prefab Name" },
    "NodeObject": { "m_Type": "Prefab Type", "m_Name": "Prefab Name" },
    "Width": 0,
    "VisualCapacity": 0,
    "Hanging": 0,
    "Underground": false
}
```
- `UtilityType`: a value of the game's `UtilityTypes` (`WaterPipe`, `SewagePipe`, `StormwaterPipe`, `LowVoltageLine`, `HighVoltageLine`, `Fence`, `Catenary`, `Resource`…).
- `LocalConnectionLane`, `LocalConnectionLane2`: net lane prefabs. `NodeObject`: an object prefab. EAI writes a warning in the log when it can't find one (or when it is left out) and leaves that field empty.
- `Width`, `VisualCapacity`, `Hanging`, `Underground`: same as the game's `UtilityLane` component.

## Game.Prefabs.RenderedArea
How a surface is drawn. See the [Surfaces Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer).
```json
"Game.Prefabs.RenderedArea": {
    "m_Roundness": 0.5,
    "m_LodBias": 0,
    "m_RendererPriority": 0,
    "m_DecalLayerMask": "Terrain",
    "m_BaseColor": "RGBA(1, 1, 1, 1)",
    "m_Metallic": 1,
    "m_Smoothness": 1,
    "m_NormalOpacity": 1,
    "m_MetallicOpacity": 1,
    "m_NormalAlphaSource": 0,
    "m_MetallicAlphaSource": 0,
    "m_UVScale": 0.2,
    "m_EdgeNormal": 0.5,
    "m_EdgeFadeRange": { "x": 0.75, "y": 0.25 },
    "m_EdgeNormalRange": { "x": 0.7, "y": 0.5 },
    "m_EdgeNoise": { "x": 0.5, "y": 0.5 }
}
```
- `m_RendererPriority`: `0` means "pick from the category name" (see the [draw order table](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer#draw-order)).
- Surfaces set their look here. Their `Material.json` is deprecated (see [Surfaces Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer#materialjson-deprecated)).
- The textures come from the asset folder; there is no field for them.

## Game.Prefabs.EnclosedArea
Draws a net lane along the border of the surface (for example a fence or a curb).
```json
"Game.Prefabs.EnclosedArea": {
    "m_BorderLaneType": { "m_Type": "NetLaneGeometryPrefab", "m_Name": "Border Lane Name" },
    "m_CounterClockWise": false
}
```
- `m_BorderLaneType`: the net lane prefab drawn on the border. It can be a game lane or a net lane decal made by EAI.
- `m_CounterClockWise`: flips the direction of the border lane (useful when the lane has an inside and an outside, like a curb).
