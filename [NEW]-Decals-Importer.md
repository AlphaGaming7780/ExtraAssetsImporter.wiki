# Decals Importer (New)
Read the [New Importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Importers) page first: it explains the parts shared by all importers (mod name, prefab name, icons, textures, cache, compatibility).

> [!NOTE]
> EAI does **not** support virtual textures (VT). Decal textures are regular textures, loaded in memory in full.

## Folder structure
Under the `Decals` root folder of your mod, create one folder per category, then one folder per decal. Each category becomes a tab named `<Category> Decals` in the game's asset menu.

**Categories:** `Alphabet`, `Beach`, `Flag`, `Graffiti`, `Ground`, `Industry`, `Leaf`, `Misc`, `Numbers`, `Parking`, `Puddles`, `RoadAssets`, `RoadMarkings`, `Stains`, `Trash`, `WallDecor`. Use one of these names, with the same spelling.
```
Decals/
 └── Ground/
      ├── Gravel/
      │    ├── _BaseColorMap.png
      │    ├── _NormalMap.png
      │    ├── _MaskMap.png
      │    ├── icon.png
      │    ├── Material.json
      │    ├── Prefab.json
      │    └── RenderPrefab.json
      └── Asphalt/
           ├── _BaseColorMap.png
           ├── Material.json
           └── Prefab.json
           (etc.)
```
- `_BaseColorMap.png`: recommended. The base color texture for the decal (diffuse/albedo); its alpha is the decal's transparency.
- `_NormalMap.png`: optional. A **standard (blue) normal map**, imported by the game's texture importer as a normal map. Without it, the decal has no normal mapping.
- `_MaskMap.png`: optional. Mask map, imported as linear data. See [_MaskMap](#_maskmap) below.
- `icon.png`: optional. A custom icon for this decal in the UI. If absent, EAI creates one from the base color texture (resized to 128×128 pixels).
- `Material.json`: optional. See below.
- `Prefab.json`: optional. See below.
- `RenderPrefab.json`: optional. Components for the decal's render prefab (`{ "Components": { ... } }`).

Each texture can be replaced by a JSON file to reuse another asset's texture, see [Texture Sharing](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Texture-Sharing).

The decal gets the prefab name `<ModName> <Category> <DecalName> Decal`.

## Prefab.json
```json
{
    "Components": {}
}
```
`Components` takes the [components](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Components) that work on any prefab: `Game.Prefabs.UIObject` and `Game.Prefabs.ObsoleteIdentifiers`.

## Material.json
- `MaterialName`: the game material the decal is built on. Default: `DefaultDecal`. See [Game Materials](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Game-Materials).
- `ShaderName`: not used by the decals importer.
- `Float` / `Vector`: shader properties. Only put the ones you want to change.

Some properties also set up the decal itself:

| Property | Type | Default | Effect |
|---|---|---|---|
| `colossal_MeshSize` | Vector | `x 1, y 1, z 1` | Size of the decal's box in meters (x = width, y = height, z = length). |
| `colossal_TextureArea` | Vector | `x 0, y 0, z 1, w 1` | Part of the texture used by the decal (min x, min y, max x, max y). |
| `colossal_DecalLayerMask` | Float | `1` | Layers the decal is drawn on. Add the flags: 1 Terrain, 2 Roads, 4 Buildings, 8 Vehicles, 16 Creatures, 32 Other. |
| `_DrawOrder` | Float | `0` | Draw order (renderer priority) when decals overlap. |

> [!TIP]
> Don't copy the whole default `Material.json` into your asset. It is a dump of the material's raw values: for example it shows `colossal_DecalLayerMask: 0`, while EAI uses `1` when you don't set it.

Example: a 5 m × 5 m decal drawn on the terrain and on roads, with half normal strength.
```json
{
    "Float": {
        "colossal_DecalLayerMask": 3,
        "_NormalOpacity": 0.5
    },
    "Vector": {
        "colossal_MeshSize": { "x": 5, "y": 1, "z": 5, "w": 0 }
    }
}
```

<details>
<summary>Default Material.json (DefaultDecal)</summary>

```json
{
    "MaterialName": "DefaultDecal",
    "ShaderName": null,
    "Float": {
        "_Metallic": 1,
        "_Smoothness": 1,
        "colossal_DecalLayerMask": 0,
        "_DecalColorMask0": 15,
        "_DecalColorMask1": 15,
        "_DecalColorMask2": 11,
        "_DecalColorMask3": 8,
        "_DrawOrder": 0,
        "_AffectAlbedo": 1,
        "_AffectNormal": 1,
        "_AffectMetal": 1,
        "_AffectSmoothness": 1,
        "colossal_LodDistanceFactor": 1,
        "_DecalMeshBiasType": 0,
        "_DecalMeshDepthBias": 0,
        "_DecalMeshViewBias": 0,
        "_DecalStencilRef": 16,
        "_DecalStencilWriteMask": 16,
        "_MetallicAlphaSource": 0,
        "_MetallicOpacity": 1,
        "_NormalAlphaSource": 0,
        "_NormalOpacity": 1,
        "_TANGENTSPACE_OCTO": 0
    },
    "Vector": {
        "_BaseColor": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "unity_Lightmaps_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "unity_Lightmaps_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "unity_Lightmaps_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "unity_LightmapsInd_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "unity_LightmapsInd_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "unity_LightmapsInd_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "unity_ShadowMasks_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "unity_ShadowMasks_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "unity_ShadowMasks_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_BaseColorMap_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_BaseColorMap_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "_BaseColorMap_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_MaskMap_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_MaskMap_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "_MaskMap_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_NormalMap_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_NormalMap_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "_NormalMap_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "DefaultPVTStack_atlasParams0": {
            "x": 0,
            "y": 0,
            "z": 0,
            "w": 0
        },
        "DefaultPVTStack_atlasParams1": {
            "x": 0,
            "y": 0,
            "z": 0,
            "w": 0
        },
        "colossal_MeshSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 0
        },
        "colossal_TextureArea": {
            "x": 0,
            "y": 0,
            "z": 1,
            "w": 1
        },
        "DefaultPVTStack_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "DefaultPVTStack_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "DefaultPVTStack_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        }
    }
}
```
</details>

## _MaskMap
The mask map packs several grayscale maps in its channels. For decals and net lane decals, the game uses this layout (from the [C:S2 wiki: Asset Pipeline: Decals](https://cs2.paradoxwikis.com/Asset_Pipeline:_Decals)):

| Channel | Map | What it does |
|---|---|---|
| R | Metallic | White is fully metallic, black is not metallic. Most decals keep it black. |
| G | Coat | Clear coat layer. Most decals keep it black. |
| B | Unused | Keep it black. |
| A | Glossiness | White is very glossy, black is matte (the inverse of roughness). |
