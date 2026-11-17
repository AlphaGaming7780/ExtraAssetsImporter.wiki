# Surfaces Importer (New)
Read the [New Importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Importers) page first: it explains the parts shared by all importers (mod name, prefab name, icons, textures, cache, compatibility).

> [!NOTE]
> EAI does **not** support virtual textures (VT). Surface textures are regular textures, loaded in memory in full.

## Folder structure
Under the `Surfaces` root folder of your mod, create one folder per category, then one folder per surface. Each category becomes a tab named `<Category> Surfaces` in the game's asset menu.

**Categories:** `Brick`, `Concrete`, `Grass`, `Ground`, `Misc`, `Pavement`, `Rock`, `Sand`, `Tiles`, `Water`, `Wood`. Use one of these names, with the same spelling.
```
Surfaces/
 └── Ground/
      ├── Gravel/
      │    ├── _BaseColorMap.png
      │    ├── _NormalMap.png
      │    ├── _MaskMap.png
      │    ├── icon.png
            │    └── Prefab.json
      └── Asphalt/
           ├── _BaseColorMap.png
           ├── _NormalMap.png
           └── Prefab.json
           (etc.)
```
- `_BaseColorMap.png`: recommended. The base color texture of the surface (diffuse/albedo). The texture is tiled over the area.
- `_NormalMap.png`: optional. A **standard (blue) normal map**, imported by the game's texture importer as a normal map. Without it, the surface has no normal mapping.
- `_MaskMap.png`: optional. Mask map, imported as linear data. See [_MaskMap](#_maskmap) below.
- `icon.png`: optional. A custom icon for this surface in the UI. If absent, EAI creates one from the base color texture (resized to 128×128 pixels).
- `Prefab.json`: optional. See below.

Each texture can be replaced by a JSON file to reuse another asset's texture, see [Texture Sharing](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Texture-Sharing).

> [!IMPORTANT]
> Unlike the old [Custom Surfaces](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-Surfaces) importer, this importer expects a **normal, blue normal map**. Don't use the "pink" normal maps made for the old importer.

The surface gets the prefab name `<ModName> <Category> <SurfaceName> Surface`.

## How a surface is built
The importer creates a `SurfacePrefab` with a `RenderedArea` component, like the game's own surfaces. The textures are set directly on the `RenderedArea`: there is no material. You set up the look of the surface with the `RenderedArea` component in `Prefab.json`.

## Prefab.json
```json
{
    "m_Color": "RGBA(1, 1, 1, 1)",
    "m_EdgeColor": "RGBA(1, 1, 1, 1)",
    "m_SelectionColor": "RGBA(1, 1, 1, 1)",
    "m_SelectionEdgeColor": "RGBA(1, 1, 1, 1)",
    "Components": {
        "Game.Prefabs.RenderedArea": {
            "m_Roundness": 0.5,
            "m_RendererPriority": 0
        }
    }
}
```
- `m_Color`, `m_EdgeColor`, `m_SelectionColor`, `m_SelectionEdgeColor`: the colors of the area prefab (used by the area tool and overlays, not by the surface texture). If you leave `m_Color` out, EAI sets it to `(255, 255, 255, 0.05)`; the other colors default to white.
- `Components`: the [components](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Components) of the surface. Surfaces accept `Game.Prefabs.RenderedArea`, `Game.Prefabs.EnclosedArea`, `Game.Prefabs.UIObject` and `Game.Prefabs.ObsoleteIdentifiers`.

Use **Export default JSONs** in the settings to get the full template with the default value of every component.

### RenderedArea
The `Game.Prefabs.RenderedArea` component sets the look of the surface. Only put the fields you want to change.

| Field | Type | Default | What it does |
|---|---|---|---|
| `m_Roundness` | float | `0.5` | Roundness of the area's corners. |
| `m_LodBias` | float | `0` | Level of detail bias. |
| `m_RendererPriority` | int | `0` (see [Draw order](#draw-order)) | Draw order of overlapping surfaces. |
| `m_DecalLayerMask` | enum | `"Terrain"` | What the surface is drawn on. |
| `m_BaseColor` | color | `"RGBA(1, 1, 1, 1)"` | Tint multiplied with `_BaseColorMap`. |
| `m_Metallic` | float | `1` | Metallic multiplier. |
| `m_Smoothness` | float | `1` | Smoothness multiplier. |
| `m_NormalOpacity` | float | `1` | Strength of the normal map. |
| `m_MetallicOpacity` | float | `1` | Strength of metallic and smoothness. |
| `m_NormalAlphaSource` | float | `0` | Alpha source of the normal blending. |
| `m_MetallicAlphaSource` | float | `0` | Alpha source of the metallic blending. |
| `m_UVScale` | float | `0.2` | Tiling of the textures. |
| `m_EdgeNormal` | float | `0.5` | Normal strength at the area's edge. |
| `m_EdgeFadeRange` | float2 | `{ "x": 0.75, "y": 0.25 }` | Fade range at the area's edge. |
| `m_EdgeNormalRange` | float2 | `{ "x": 0.7, "y": 0.5 }` | Normal range at the area's edge. |
| `m_EdgeNoise` | float2 | `{ "x": 0.5, "y": 0.5 }` | Noise of the area's edge. |

Example:
```json
{
    "Components": {
        "Game.Prefabs.RenderedArea": {
            "m_RendererPriority": -98,
            "m_UVScale": 0.25,
            "m_EdgeNoise": { "x": 0, "y": 1 }
        }
    }
}
```

### Draw order
When two surfaces overlap, the one with the highest renderer priority is drawn on top.
- With a `Game.Prefabs.RenderedArea` component whose `m_RendererPriority` is `0` (or missing), EAI picks a priority from the category name:

| Category | Priority |
|---|---|
| `Ground` | -100 |
| `Grass` | -99 |
| `Sand` | -98 |
| `Concrete`, `Wood` | -97 |
| `Pavement` | -96 |
| `Tiles` | -95 |
| any other name | -100 |

- Without a `RenderedArea` component in `Prefab.json`, the priority stays at `0`. Add at least `"Game.Prefabs.RenderedArea": {}` to get the category default.

## Material.json (deprecated)
Surfaces don't use `Material.json` any more: **Export default JSONs** doesn't write one for surfaces. Put the values in the [`RenderedArea`](#renderedarea) component instead.

EAI still reads an existing `Material.json`, so older surfaces keep working. Its keys are the shader names of the `RenderedArea` fields (for example `_DrawOrder` → `m_RendererPriority`, `colossal_UVScale` → `m_UVScale`, `_BaseColor` → `m_BaseColor`), and they override the `RenderedArea` component. The [JSON Migrator](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/JSON-Migrator-to-EAI2-(Python-Script)) writes these values in `RenderedArea` for you.

## _MaskMap
The mask map packs several grayscale maps in its channels. Surfaces use their **own layout**, different from decals and buildings (from the [C:S2 wiki: Asset Pipeline: Surfaces](https://cs2.paradoxwikis.com/Asset_Pipeline:_Surfaces)):

| Channel | Map | What it does |
|---|---|---|
| R | Metallic | White is fully metallic, black is not metallic. Natural ground keeps it black; only metal or very wet surfaces go toward white. |
| G | Metallic mask | Where the surface's own metallic (R) and glossiness (A) are used. White uses them fully; black lets the terrain under the surface show through instead. Usually white. |
| B | Normal mask | Where the surface's normal map is used. White uses it fully; black keeps the terrain's own normals. Usually white. |
| A | Glossiness | White is very glossy, black is matte. Dry ground (grass, dirt) is near black; concrete or pavement is mid grey. |
